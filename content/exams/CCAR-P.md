# CCAR-P: Claude Certified Architect, Professional

**Source:** Anthropic's [official exam guide](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf), version 1.1, effective December 7, 2026; read on 2026-12-26. The guide can change without notice. Summaries below are ours.

## Format
- 70 items, 60 scored and 10 unscored, in 120 minutes. Scenario-based multiple choice; each item says how many answers to select.
- Scaled score from 100 to 1000; 720 passes. The report shows percent correct per domain, but only the total decides.
- Proctored; fee US$175; valid for 12 months.
- Retakes wait 14, 30, then 90 days; at most four attempts in twelve months.
- Prerequisites: none. CCAR-F is recommended.

## Domains and objectives
A 20-question diagnostic takes 4, 3, 4, 3, 3, 1 and 2 questions, in the order below.

### Solution Design and Architecture (18%)
- 1.1 Splitting a process between Claude and people by reversibility, stakes and accountability.
- 1.2 Testing an end-to-end design against scale, maintenance and access requirements.
- 1.3 Choosing workflow, agent, augmented model or Skills.
- 1.4 Finding where an orchestrator and subagent split will fail.
- 1.5 Picking the option with most business value within cost and SLA.
- 1.6 Choosing deployment surface and agent runtime under residency and operations limits.

### Claude Models, Prompting, and Context Engineering (13%)
- 2.1 Choosing a model tier that meets all constraints.
- 2.2 Diagnosing and revising an underspecified system prompt.
- 2.3 Choosing the prompting technique that fixes a failure without waste.
- 2.4 Reducing tokens without losing needed information.
- 2.5 Ordering stable and changing content to maximise cache reuse.
- 2.6 Setting effort and context lifecycle for long sessions.

### Integration (21%)
- 3.1 Least-privilege tool configuration.
- 3.2 Authentication and authorisation risks and mitigations.
- 3.3 Relieving the binding accuracy or latency constraint.
- 3.4 Closing monitoring gaps that let a failure pass.
- 3.5 Choosing retrieval: pipeline, agentic search or full corpus.
- 3.6 Choosing MCP, direct API or agent handoff.
- 3.7 Progressive discovery or loading everything up front.
- 3.8 Reliability controls: rate limits, retries, idempotency and fallback.

### Evaluation, Testing, and Optimization (17%)
- 4.1 Finding the metric an evaluation suite lacked.
- 4.2 Deriving success criteria from the business process.
- 4.3 Correcting judge bias and drift.
- 4.4 Designing comparisons with enough trials to beat variance.
- 4.5 Finding root causes in logs and traces.
- 4.6 Cutting cost and latency within a quality floor.
- 4.7 Migrating model versions before deprecation.

### Governance, Safety, and Risk Management (16%)
- 5.1 Placing guardrails against a misuse path.
- 5.2 Controlling injection from documents, tools, MCP and Skills.
- 5.3 Ranking deployment risks by exposure.
- 5.4 Placing human checkpoints for irreversible actions.
- 5.5 Choosing controls that evidence compliance.
- 5.6 Finding the source of biased results and mitigating it.

### Stakeholder Communication and Lifecycle Management (7%)
- 6.1 Catching commitments the architecture cannot meet.
- 6.2 Writing decision records that state trade-offs and residual risk.
- 6.3 Completing operational handoff documentation.

### Developer Productivity and Operational Enablement (8%)
- 7.1 Packaging and distributing Claude Code workflows with central controls.
- 7.2 Configuring Agent SDK or Claude Code permissions, hooks and CI within guardrails.
- 7.3 Keeping human ownership of AI-generated code.
