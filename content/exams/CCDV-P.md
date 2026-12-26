# CCDV-P: Claude Certified Developer, Professional

**Source:** Anthropic's [official exam guide](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf), version 1.0, effective November 2026; read on 2026-12-26. The guide can change without notice. Summaries below are ours.

## Format
- 70 items, 60 scored and 10 unscored, in 120 minutes. Scenario-based multiple choice and multiple response; each item says how many answers to select.
- Scaled score from 100 to 1000; 720 passes. The report shows percent correct per domain, but only the total decides.
- Proctored; fee US$175; valid for 12 months.
- Retakes wait 14, 30, then 90 days; at most four attempts in twelve months.
- Prerequisites: none. CCDV-F is recommended.

## Domains and objectives
A 20-question diagnostic takes 3, 4, 2, 2, 3, 2, 2 and 2 questions, in the order below.

### Advanced Agent Architecture and Orchestration (17%)
- 1.1 Multi-agent orchestration: supervisors, parallel subagents, isolation and approvals.
- 1.2 Persistence, checkpoints, resumption and memory for long-running agents.
- 1.3 Moving between workflow and agent, and choosing team standards, from production data.
- 1.4 Context policy at limits: compaction, editing, memory, cache-safe changes, large tool catalogs.

### Production Integration, Reliability, and Knowledge Grounding (20%)
- 2.1 Retries, circuit breakers and fallbacks that tell rate limits, refusals and context stops apart.
- 2.2 Throughput: rate limits, queues, batches, tenant quotas and capacity.
- 2.3 Operating MCP servers and rolling out model and prompt changes with rollback.
- 2.4 Retrieval at scale: agentic search or RAG, chunking, reranking, citations and diagnosis.

### Observability and Production Monitoring (12%)
- 3.1 Traces, token and cost metrics and structured logs under privacy limits.
- 3.2 SLIs, SLOs, alerts and drift detection.
- 3.3 Sampling and failure-cohort analysis over many traces.

### Advanced Debugging and Incident Response (10%)
- 4.1 Isolating complex failures among model, harness, tools and data.
- 4.2 Triage, mitigation and rollback, turning incidents into evaluations and monitoring.

### Evaluation Engineering and Quality Assurance (12%)
- 5.1 Offline evaluation systems, CI gates, release criteria and suite validity.
- 5.2 LLM-as-judge calibration, bias, agreement and drift.
- 5.3 Online quality: live sampling, A/B tests, feedback and metric choice.

### Cost and Latency Optimization at Scale (8%)
- 6.1 Cost modelling, model routing, caching, batches and tenant budgets.
- 6.2 Latency: first token versus total, streaming, parallel tools, caching and effort.

### Runtime Guardrails and Production Security (11%)
- 7.1 Layered runtime guardrails, sandboxing, approval gates and error tuning.
- 7.2 Injection, poisoning and exfiltration defence, red teaming and secure MCP.
- 7.3 Agent identity, secrets, least privilege and audit logging.

### Agent Fleet Operations for Software Delivery (10%)
- 8.1 Parallel agents on large engineering tasks: worktrees, merges and fleet failures.
- 8.2 AI code review calibrated in shadow mode before it gates merges.
- 8.3 Unattended and event-driven agents with checkpoints and escalation.
- 8.4 Organisation-wide coding-agent settings, allowlists, telemetry and governance.
