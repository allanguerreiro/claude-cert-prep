# CCAR-F: Claude Certified Architect, Foundations

**Source:** Anthropic's [official exam guide](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf), version 1.2, effective December 2026; read on 2026-12-26. The guide can change without notice. Summaries below are ours.

## Format
- 60 scenario-based multiple-choice items in 120 minutes; 4 scenarios drawn from 6.
- Scaled score from 100 to 1000; 720 passes. The report shows percent correct per domain, but only the total decides.
- Proctored; fee US$125; valid for 12 months.
- Retakes wait 14, 30, then 90 days; at most four attempts in twelve months.

## Scenarios
Customer support agent; code generation with Claude Code; multi-agent research; developer productivity tools; Claude Code in CI; structured data extraction.

## Domains and objectives
A 20-question diagnostic takes 5, 4, 4, 4 and 3 questions, in the order below.

### Agentic Architecture & Orchestration (27%)
- 1.1 Agent loop driven by the stop reason, with tool results kept in history.
- 1.2 Coordinator and subagents: selecting, partitioning, refining, routing through the coordinator.
- 1.3 Spawning subagents (the guide calls the tool `Task`), passing context explicitly, running in parallel.
- 1.4 Prerequisites enforced in code, multi-concern requests, handoff summaries.
- 1.5 Hooks that transform tool results or block tool calls.
- 1.6 Fixed chains versus adaptive decomposition.
- 1.7 Resuming, forking and restarting sessions.

### Tool Design & MCP Integration (18%)
- 2.1 Descriptions, names and boundaries that separate tools; splitting generic tools.
- 2.2 Categorised, structured errors; retryable or not; empty result versus failure.
- 2.3 Few tools per role, scoped cross-role tools, tool choice settings.
- 2.4 MCP server scope, secrets in environment variables, resources as catalogs.
- 2.5 Read, Write, Edit, Bash, Grep and Glob; incremental exploration.

### Claude Code Configuration & Workflows (20%)
- 3.1 CLAUDE.md levels and imports, rules folder, `/memory`, permission rules and hooks.
- 3.2 Commands and skills: scope, forked context, allowed tools, argument hint.
- 3.3 Rules that load by file path.
- 3.4 Plan mode versus direct execution; the Explore subagent.
- 3.5 Examples, tests, the interview pattern; batching or sequencing fixes.
- 3.6 CI: print mode, JSON output and schema, turn and budget limits, system prompt flags, `REVIEW.md`.

### Prompt Engineering & Structured Output (20%)
- 4.1 Explicit criteria and severity levels to cut false positives.
- 4.2 Few-shot examples.
- 4.3 Tool use with JSON schemas, tool choice, optional fields, enums, normalisation.
- 4.4 Validation and retry with feedback; when retrying cannot work.
- 4.5 Message Batches: when to use, limits, `custom_id`, timing.
- 4.6 Independent reviewers and multi-pass review.

### Context Management & Reliability (15%)
- 5.1 Exact facts, position effects, trimming results, history, sliding windows, tool definition size.
- 5.2 Escalation triggers and ambiguity.
- 5.3 Error context between agents and coverage notes.
- 5.4 Scratchpads, subagents, saved state and compaction in large codebases.
- 5.5 Sampling, calibrated confidence and human review.
- 5.6 Keeping sources, dates and conflicting values.

## Not on the exam
Fine-tuning and model internals, API authentication and billing, hosting MCP servers, computer use, vision, streaming, rate limits and cost arithmetic, cloud-provider setup, embeddings and vector databases, tokenisation.
