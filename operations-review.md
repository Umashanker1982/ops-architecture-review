# Production Operations Architecture Review: Refund Support Agent

**System:** a Claude-based refund support agent (triage → memory → model → policy decision → `issue_refund` / escalate). It processes about 3,000 customer refund requests a day for an e-commerce business.
**Author:** Umashanker · **Audience:** platform, SRE and support-ops leads · **Status:** proposed.

## Architecture (operations view)

![Operations architecture](docs/architecture-diagram.png)

```mermaid
flowchart TB
    User["Customer refund request"] --> Host["Agent host (triage agent)"]
    subgraph AgentLoop["Agent execution"]
      Host --> Memory["Memory retrieval"]
      Host --> Model["Model call (Claude)"]
      Model --> Policy["Policy decision (eligibility)"]
      Policy -->|eligible| Tool["issue_refund"]
      Policy -->|ineligible| Escalate["Escalate to human"]
    end
    Tool --> Payments["Payments API"]
    subgraph Obs["Observability plane"]
      OTel["OTel SDK: spans on every step"] --> Collector["OTel Collector<br/>(spanmetrics connector, tail sampling)"]
      Collector --> Traces["Traces: Tempo / X-Ray"]
      Collector --> Metrics["Metrics: Prometheus / CloudWatch"] --> Dash["Dashboards + SLO alerts"]
    end
    subgraph Control["Control plane"]
      Gate["CI/CD evaluation gate"] -->|pass| Canary["Canary deployment"] --> Host
      Cedar["Policy engine (Cedar / IAM)"] -->|authorizes| Tool
      Flags["Feature flags / kill switches"] --> Host
    end
    AgentLoop -. spans .-> OTel
    Dash -->|SLO burn| OnCall["On-call (PagerDuty)"]
```

---

## 1. ADR-012: operations strategy (one page)

**Observability strategy.** The service uses OpenTelemetry end to end.
- **One trace per request**, with child spans for memory retrieval, each model call (GenAI semantic conventions: model, input and output tokens, cost), each tool call, and each policy decision.
- **RED metrics are derived from spans** by the Collector's *spanmetrics* connector, so metrics and traces never disagree.
- **Tail-based sampling:** keep 100% of errors, slow requests (> 8 s) and every trace with `issue_refund`; keep 10% of the rest.
- Logs are structured JSON with `trace_id`.

*Rejected:* vendor-specific agent SDK tracing only, because it can't be correlated with the payments service traces.

**SLIs and SLOs** (28-day windows, burn-rate alerting):

| SLI | Definition | SLO | Alert |
|---|---|---|---|
| Availability | Share of requests ending in a reply or escalation, not an error | **99.5%** | Fast burn 14.4× over 1 h (page); slow burn 6× over 6 h (ticket) |
| Latency | p95 end-to-end time to reply | **≤ 8 s** | p95 > 10 s for 10 min (page) |
| Decision correctness | Share of sampled refund decisions matching policy (online deterministic check) | **≥ 99.9%** | Any confirmed false approval (page, SEV-2) |
| Quality | LLM-judge score on 5% sampled conversations | **≥ 0.85** | 3-day moving average < 0.80 (ticket) |
| Cost efficiency | Model cost per resolved request | **≤ $0.002** | > $0.003 for 1 h (ticket), > 2× forecast per day (page) |

**Cost controls:**
- Haiku is the default model, with Sonnet only for escalated reasoning.
- Prompt caching on the system prompt and tool schemas.
- A max of 5 model calls and 6k output tokens per request, enforced in code.
- A per-tenant daily token quota.
- Budget alerts at 50/80/100% of the monthly budget.
- A cost dashboard per agent version, so a new release that costs more is visible on day one.

**On-call responsibilities:**

| Role | Responsibility |
|---|---|
| **Primary (platform SRE, weekly rotation)** | Acknowledge pages within 5 minutes; contain with flags or rollback; own the incident until handover |
| **Secondary (agent owner / ML engineer)** | Diagnose model, prompt and eval issues; approve rollbacks of agent versions; own the postmortem |
| **Support-ops lead** | Customer communications; manual refund queue while the agent is degraded |
| **Finance (SEV-2 involving money)** | Review and reverse wrong refunds |

Handover happens at the weekly ops review: open action items and SLO error-budget status.

---

## 2. Tracing and metrics plan

| Signal | Emitted where | Key attributes | Lands in | Queried with |
|---|---|---|---|---|
| `agent.request` span (root) | Agent host | `agent.version`, `customer.tier`, `agent.outcome`, `tenant` | Tempo / X-Ray | TraceQL `{name="agent.request" && status=error}` |
| `gen_ai.chat {model}` spans | Model wrapper | `gen_ai.request.model`, `gen_ai.usage.input_tokens`/`output_tokens`, `cost_usd`, `finish_reason` | Tempo + spanmetrics | Prometheus `sum(rate(gen_ai_cost_usd_total[1h])) by (agent_version)` |
| `tool.*` spans | Tool layer | `tool.name`, `tool.args` (redacted), `error.type` | Tempo + spanmetrics | `rate(traces_spanmetrics_calls_total{span_name=~"tool.*",status_code="STATUS_CODE_ERROR"}[5m])` |
| `policy.decision` spans | Policy engine client | `policy.name`, `policy.decision`, `policy.failed_rules` | Tempo + metrics | Denial rate: `sum(rate(policy_decisions_total{decision="deny"}[30m])) / sum(rate(policy_decisions_total[30m]))` |
| `memory.retrieve` spans | Memory client | `memory.hits`, `memory.latency_ms` | Tempo | p95 retrieval latency panel |
| RED metrics | Collector spanmetrics | `service`, `span_name`, `status_code` | Prometheus / CloudWatch | SLO burn-rate rules |
| Online eval scores | Async evaluator (5% sample) | `eval.judge_score`, `eval.policy_check` | Metrics store | Quality SLO panel; drift detection (PSI vs. 14-day baseline) |
| Business metrics | Refund service | refunds/hour, refund $/hour, escalation rate | Warehouse + Grafana | Canary analysis; anomaly alerts |

**PII:** customer names, emails and payment data are never span attributes. Tool args are redacted by an allow-list processor in the Collector.

---

## 3. Incident response runbooks

### 3.1 Latency regression (p95 > 10 s)
1. **Detect:** the latency alert pages. The dashboard shows when it started and whether it lines up with a deploy annotation.
2. **Triage:** in Tempo, compare the duration of `gen_ai.chat` spans with the provider's own request span.
   - **Provider slow:** check the status page and switch to the fallback model or region with the `model_fallback` flag.
   - **Our code slow:** count model calls per trace. A rise means a loop or a prompt change causing more tool rounds.
3. **Mitigate:** if a new agent version correlates with the spike, roll back to the previous version (§4). Otherwise enable the fallback and reduce the max model calls to 3.
4. **Verify:** p95 is back under 8 s for 30 minutes. Close with a postmortem if the error budget burn was over 10%.

### 3.2 Cost spike (cost per request > 2× forecast)
1. **Detect:** the cost alert fires from the `gen_ai_cost_usd_total` rate by `agent_version`.
2. **Triage:** find the top 20 traces by `cost_usd` and look for long contexts (input tokens), loops (many model calls), or a model routed to a pricier tier. Check cache hit rate: a drop means the cached prefix changed (prompt edit).
3. **Mitigate:** tighten the per-request token cap with a flag. Roll back the prompt or config change. If traffic is abusive, apply the tenant quota.
4. **Verify:** cost per request is back to baseline. Estimate the overspend for Finance.

### 3.3 Model drift / regressed behaviour (quality or decision correctness drop)
1. **Detect:**
   - The quality SLO burns (judge score down), or
   - the policy-denial rate leaves its normal band (e.g. denial rate falls from about 35% to under 5%), or
   - a drift alert fires on the score or tool-mix distribution.
2. **Triage:** pull sampled traces where `policy.decision` disagrees with the online deterministic check. Find what changed: model version (provider-side update?), prompt, retrieval corpus or policy rules.
3. **Contain:** turn on `refunds_require_human`, so refunds queue for approval and money stops moving automatically.
4. **Mitigate:** pin the previous model version, or roll back the agent version. Re-run the pre-deploy eval suite against both versions to confirm the root cause.
5. **Recover:** Finance reviews refunds approved in the affected window, using trace IDs to get the list. The failing cases are added to the regression suite.

---

## 4. Rollback and canary plan

**Rollout of a new agent version** (prompt, model, tools or policy integration):

| Stage | Traffic | Duration | Must hold to continue (else automatic rollback) |
|---|---|---|---|
| 0. Pre-deploy gate | 0% | CI | Eval suite: task success ≥ 95%, **0** policy violations, regression suite 100%, judge ≥ 0.85, p95 ≤ 8 s on the eval set |
| 1. Shadow | 100% mirrored, responses discarded | 24 h | Shadow decisions agree with production on ≥ 98% of refund decisions; no policy violations |
| 2. Canary | 5% | 2 h | Error rate ≤ baseline + 0.5 pp; p95 ≤ 8 s; online judge ≥ 0.85; refund approval rate within ±3 pp of control; cost/request ≤ 110% of control |
| 3. Canary | 25% | 24 h | Same, plus escalation rate within ±2 pp and no SEV incidents |
| 4. Full | 100% | n/a | Keep the previous version warm for 7 days for instant rollback |

**Rollback mechanics:**
- Versions are immutable artifacts (container + prompt + config + model ID).
- Rollback is a traffic switch to the previous version, under 5 minutes, without a rebuild.
- Automatic rollback is triggered by the canary analysis job.
- Manual rollback can be done by primary on-call without approval.
- Rolling forward requires the agent owner.

---

## 5. Postmortem template (agentic failures)

```markdown
# Postmortem: <title>            Severity: SEV-<n>    Date: <yyyy-mm-dd>    Author: <name>
## Summary
What happened, customer/business impact (requests affected, wrong refunds $/count, SLO budget burned).
## Timeline (UTC)
Detection → acknowledgement → containment (flag/rollback) → resolution. Include alert names and trace links.
## Agent-specific facts
- Agent version / prompt hash / model ID / tool versions at the time:
- Decision path in example traces (model reasoning → tool calls → policy decision):
- Was the failure in: [ ] model behaviour [ ] prompt/instructions [ ] retrieval/memory [ ] tool/API [ ] policy engine [ ] guardrail [ ] evaluation gap
- Did guardrails/policy engine block anything? Did any unsafe action complete?
- Was this behaviour covered by the eval suite? If not, why not?
## Root cause and contributing factors
## What went well / what went badly (detection, alert quality, runbook usefulness)
## Action items
| Action | Type (prevent/detect/mitigate) | Owner | Due |
| Add failing cases to regression suite | prevent | | |
| Alert/threshold change | detect | | |
## Customer and financial remediation
Refunds reviewed/reversed, customers contacted.
```
