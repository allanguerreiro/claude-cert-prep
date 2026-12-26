# CCAR-F: Claude Certified Architect, Foundations

**Source:** a third-party study guide from claude-guides.com that says it is based on the official exam guide. No version or date on it; read on 2026-12-26. Confirm against Anthropic's own guide.

## Format
- Multiple choice, one correct answer out of four.
- Score from 100 to 1000; 720 passes. Wrong answers are not penalised.
- 4 scenarios drawn from 6: customer support agent, code generation with Claude Code, multi-agent research, developer productivity tools, Claude Code in CI, structured data extraction.
- Number of questions and duration: not stated in the source.

## Domains

### Agent architecture and orchestration (27%)
Agent loops driven by the stop reason; coordinator and subagents with isolated context; what to pass to a subagent and when to run them in parallel; prerequisites enforced in code, hooks and handoff to people; fixed versus adaptive decomposition; resuming and forking sessions.

### Tool design and MCP integration (18%)
Tool descriptions that separate similar tools; structured, categorised errors; giving each agent only its tools; forcing or allowing tool calls; MCP server scope, secrets and resources; choosing among the built-in file, search and shell tools.

### Claude Code configuration and workflows (20%)
CLAUDE.md levels and imports; rules scoped by path; commands and skills; permission rules and hooks; plan mode versus direct execution; refining with examples and tests; non-interactive use in CI.

### Prompt engineering and structured output (20%)
Explicit review criteria; few-shot examples; JSON schemas through tools; validation and retry with feedback; batch processing; review by separate instances and in several passes.

### Context management and reliability (15%)
Keeping exact facts in long conversations; escalation criteria; error propagation between agents; context in large codebases; sampling and confidence for human review; keeping sources and conflicting values.

## Not on the exam, per the source
Model training and internals, API authentication and billing, hosting MCP servers, computer use, vision, streaming, rate limits and cost arithmetic, cloud-provider setup, embeddings and vector databases, tokenisation.
