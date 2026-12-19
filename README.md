# Production Operations Architecture Review: Refund Support Agent

Module 10 assessment, AI Agentic Engineering & FDE course. **Author: Umashanker.**

📄 **Review: [operations-review.md](operations-review.md)**

This resubmission adds the written review that goes with the diagram.

| Brief deliverable | Section |
|---|---|
| ADR: observability strategy, SLIs/SLOs, cost controls, on-call responsibilities | §1 |
| Tracing and metrics plan (signals, where they land, how they're queried) | §2 |
| Incident-response runbooks for 3 scenarios: latency regression, cost spike, model drift | §3 |
| Rollback and canary plan tied to evaluation scores and business metrics | §4 |
| Postmortem template for agentic failures | §5 |
| Diagram | Top of the review (image + Mermaid) |

The same instrumentation, dashboards, alerts and pre-deploy check are implemented in the Module 10 lab repo, *Observability & Incident Response System*.
