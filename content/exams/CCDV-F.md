# CCDV-F: Claude Certified Developer, Foundations

**Source:** Anthropic's [official exam guide](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161303/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), version 1.1, effective December 7, 2026; read on 2026-12-26. The guide can change without notice. Summaries below are ours.

## Format
- 70 items, 60 scored and 10 unscored, in 120 minutes. Scenario-based multiple choice; each item says how many answers to select.
- Scaled score from 100 to 1000; 720 passes. The report shows percent correct per domain, but only the total decides.
- Proctored; fee US$125; valid for 12 months.
- Retakes wait 14, 30, then 90 days; at most four attempts in twelve months.
- Prerequisites: none.

## Domains and objectives
A 20-question diagnostic takes 3, 4, 2, 2, 2, 3, 2 and 2 questions, in the order below.

### Agents and Workflows (17%)
- 1.1 Choosing workflow or agent, the subagent split and the runtime.
- 1.2 Building Agent SDK agents, loops and hooks so required actions are deterministic.
- 1.3 Finding the missing or misapplied pattern in a misbehaving agent.

### Applications and Integration (20%)
- 2.1 Messages API: messages, tools, streaming, vision, thinking, caching, structured output, stop reasons, realtime or batch.
- 2.2 Application boundary: how instructions behave per surface, what crosses it, schema and session choices.
- 2.3 Configuration across environments: CLAUDE.md, settings, version pinning, plugins and CI.
- 2.4 Fixing integration failures: streaming events, retries by error type, file ingestion.

### Claude Code (8%)
- 3.1 Operating Claude Code across surfaces: sessions, CLAUDE.md precedence, permissions, headless mode.
- 3.2 Choosing and packaging Skills, plugins, rules, hooks, subagents and commands.

### Eval, Testing, and Debugging (10%)
- 4.1 Building evaluations: golden sets, regression tests, calibrated judges and metrics.
- 4.2 Diagnosing failure modes and whether the cause is integration or model output.

### Model Selection and Optimization (12%)
- 5.1 Tokens, context windows, non-determinism, adaptive thinking and effort.
- 5.2 Choosing model tiers and planning for behaviour change across releases.
- 5.3 Finding the main cost driver and fixing it with caching, batches or budgets.

### Prompt and Context Engineering (15%)
- 6.1 Restoring behaviour in long sessions: compaction, pruning, subagents, fresh sessions.
- 6.2 Revising prompts to close gaps found by regression evaluations.
- 6.3 Structured output with schema validation and defensive parsing.
- 6.4 Grounding answers with citations and a 'not found' path; full context or retrieval.

### Security and Safety (8%)
- 7.1 Layered defence against prompt injection and jailbreaks.
- 7.2 Guardrails, least privilege and hooks that block destructive actions.
- 7.3 Handling API keys: server side, scoped, separated, rotated and monitored.

### Tools and MCP (10%)
- 8.1 Designing tools: schema, description, response shape, errors, execution side and approval.
- 8.2 Building MCP servers: resources, tools, prompts, transport and authentication.
- 8.3 Choosing among built-in tools, custom tools, Skills and MCP servers.
