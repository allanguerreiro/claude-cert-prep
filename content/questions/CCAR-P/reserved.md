# CCAR-P reserved bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCARP-R-001
Domain: Solution Design and Architecture
Objective: 1.1
Select: 1
Q: Claude drafts hiring rejections from applications. Which design is acceptable for this high-stakes use?
A. A qualified person reviews each one with power to change it
B. Claude sends them, with a notice that AI wrote them and may err
C. Claude sends them, and a manager audits a sample every month
D. A person approves each day's batch without opening the letters
Answer: A
Why: Decisions on livelihoods need meaningful human review.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-002
Domain: Solution Design and Architecture
Objective: 1.1
Select: 1
Q: Where should the checkpoint sit in an automated account-closure flow?
A. After closure, with an option to reopen on complaint
B. Before the account is closed
C. When the request is first received, before any checks
D. On a monthly sample of accounts already closed
Answer: B
Why: Checkpoints precede irreversible actions.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-003
Domain: Solution Design and Architecture
Objective: 1.2
Select: 1
Q: Two departments must use one assistant but may not see each other's data. What must the design include?
A. A system prompt rule saying which department sees which data
B. Separate system prompts over one shared retrieval index
C. Access control enforced on the data each user can retrieve
D. One shared index, with a filter applied to the model's answers
Answer: C
Why: Access is enforced in the data layer, not requested in a prompt.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-004
Domain: Solution Design and Architecture
Objective: 1.2
Select: 1
Q: A design relies on a prompt that only its author understands. Which requirement does it fail?
A. Encryption of the data while in transit
B. Sustained throughput at the expected daily volume
C. Residency of the stored customer records
D. Maintainability by the people who will own it
Answer: D
Why: Maintenance is part of the design.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-005
Domain: Solution Design and Architecture
Objective: 1.3
Select: 1
Q: A team needs long asynchronous agent work and does not want to build a loop or sandbox. Which fits?
A. Scheduled jobs on the Message Batches API
B. Claude Managed Agents
C. The Agent SDK hosted on their own servers
D. A custom loop built on the Messages API
Answer: B
Why: A managed runtime removes the need to build the harness.
Source: https://platform.claude.com/docs/en/managed-agents/overview
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-006
Domain: Solution Design and Architecture
Objective: 1.3
Select: 1
Q: Steps are known and each has a check before the next. Which pattern is it?
A. Parallelization
B. Orchestrator-workers
C. Routing
D. Prompt chaining
Answer: D
Why: Sequential steps with gates are a chain.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Prompt chaining"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-007
Domain: Solution Design and Architecture
Objective: 1.4
Select: 1
Q: A design assumes a subagent knows what the user told the orchestrator earlier. Why will it fail?
A. A subagent can read the history only if its tools allow it
B. The history is dropped once the orchestrator calls a tool
C. A new subagent starts without the parent's conversation
D. A new subagent sees only a summary of the last turn
Answer: C
Why: Context must be passed explicitly.
Source: https://code.claude.com/docs/en/agent-sdk/subagents, section "What subagents inherit"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-008
Domain: Solution Design and Architecture
Objective: 1.4
Select: 1
Q: An orchestrator design has no plan for a subagent error late in a long run. What is the risk?
A. Errors compound and the run has to start over
B. The lead agent retries the failed step without losing state
C. Errors stay isolated, so the final answer is silently complete
D. The other subagents are cancelled and their tokens refunded
Answer: A
Why: Long stateful runs need recovery.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-009
Domain: Solution Design and Architecture
Objective: 1.5
Select: 1
Q: Two designs cost the same. One automates a rare task, the other a daily task with clear savings. Which is preferred?
A. Whichever can be built with the most capable model
B. The rare task, since errors there are seen less often
C. Both at once, so that the measurements can be compared
D. The daily task, for its greater measurable value
Answer: D
Why: Choose by business value within constraints.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-010
Domain: Solution Design and Architecture
Objective: 1.6
Select: 1
Q: A regulated team wants managed orchestration but must run tool execution on its own infrastructure. What applies?
A. A custom agent loop, since managed agents cannot do this
B. A self-hosted sandbox for the managed agent
C. A managed agent with its tools removed altogether
D. A cloud sandbox restricted to the team's workspace
Answer: B
Why: Managed Agents supports self-hosted sandboxes.
Source: https://platform.claude.com/docs/en/managed-agents/overview, section "Core concepts"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-011
Domain: Solution Design and Architecture
Objective: 1.6
Select: 1
Q: A nightly repository task must run from CI with no interactive user. Which surface fits?
A. Claude Code in print mode
B. The Claude desktop app with a scheduled reminder
C. The Claude in Chrome extension driving the CI page
D. An interactive Claude Code session on a shared server
Answer: A
Why: Non-interactive runs use print mode.
Source: https://code.claude.com/docs/en/headless, section "Run Claude Code programmatically"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-012
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.1
Select: 1
Q: A task needs deep reasoning and long autonomous work, with cost secondary. Which tier fits?
A. Several small models that vote on each decision
B. A fast, low-cost model run with a longer system prompt
C. A frontier model built for demanding agentic work
D. A mid tier model at low effort, to keep the run short
Answer: C
Why: Capability is the binding constraint here.
Source: https://platform.claude.com/docs/en/about-claude/models/choosing-a-model, section "Model selection matrix"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-013
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.2
Select: 1
Q: A rule in the system prompt is applied too rigidly to cases it was not meant for. What revision helps?
A. Add more examples that apply the rule strictly
B. Explain the reason behind the rule so it can generalise
C. Repeat the rule at the end of the prompt, in capitals
D. Remove the rule and rely on the model's judgement
Answer: B
Why: Reasons let the model apply rules sensibly.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Add context to improve performance"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-014
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.3
Select: 1
Q: A parser needs strictly valid JSON, and prompt wording still fails sometimes. What is the targeted fix?
A. Retry until a reply parses successfully
B. Raise the effort level for every request
C. State more firmly that only JSON is allowed
D. Use structured outputs with a schema
Answer: D
Why: A schema constrains output.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "Basic usage"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-015
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.3
Select: 1
Q: Claude mixes up instructions and a pasted contract. Which technique fixes it cheaply?
A. Wrap each in its own XML tags
B. Move the contract into the system prompt, unmarked
C. Send the instructions again after the contract
D. Use a larger model that can infer the boundary
Answer: A
Why: Tags separate content types.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Structure prompts with XML tags"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-016
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.4
Select: 1
Q: What is the guiding aim when trimming context?
A. Everything that might be relevant, up to the window limit
B. The shortest prompt that still names every task
C. The smallest set of high-signal tokens that gets the outcome
D. A fixed share of the window for each source
Answer: C
Why: Keep what matters and no more.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "The anatomy of effective context"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-017
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.4
Select: 1
Q: Before trimming a large prompt, how can its token size be measured?
A. By dividing the character count by four
B. With the token counting endpoint
C. With the usage field of an earlier, similar request
D. With a tokenizer built for a different model
Answer: B
Why: Measure before optimising.
Source: https://platform.claude.com/docs/en/build-with-claude/token-counting
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-018
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.5
Select: 1
Q: Tools rarely change, documents change daily and the chat grows each turn. How should breakpoints be used?
A. A breakpoint on the newest user message and nowhere else
B. One breakpoint after the tools, leaving the rest uncached
C. One breakpoint on the last block, which changes every turn
D. Separate breakpoints for sections that change at different rates
Answer: D
Why: Multiple breakpoints isolate change.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Explicit cache breakpoints"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-019
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.6
Select: 1
Q: A long session accumulates large old search results. Which lifecycle control helps?
A. Clearing old tool results as context grows
B. Raising max_tokens as the history grows
C. Caching the old results so they take no space
D. Sending a summary request after every call
Answer: A
Why: Tool result clearing manages long sessions.
Source: https://platform.claude.com/docs/en/build-with-claude/context-editing, section "Tool result clearing"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-020
Domain: Integration
Objective: 3.1
Select: 1
Q: An SDK agent should be unable to use the shell at all. Which setting removes it?
A. A system prompt that forbids shell commands
B. An allow list that names only the other tools
C. A disallowed tools rule for Bash
D. A permission mode that accepts edits automatically
Answer: C
Why: An allow list only auto-approves; a deny removes the tool.
Source: https://code.claude.com/docs/en/agent-sdk/permissions, section "How permissions are evaluated"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-021
Domain: Integration
Objective: 3.1
Select: 1
Q: Claude Code must never read the secrets folder with file tools. What enforces it?
A. An allow rule
B. A Read deny rule
C. A PostToolUse hook
D. A CLAUDE.md line
Answer: B
Why: Deny rules are enforced.
Source: https://code.claude.com/docs/en/permissions, section "Read and Edit"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-022
Domain: Integration
Objective: 3.2
Select: 1
Q: Which mechanism protects the MCP authorization code flow from interception?
A. TLS
B. CORS
C. HMAC
D. PKCE
Answer: D
Why: PKCE binds the code to the client.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization, section "Authorization Flow Steps"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-023
Domain: Integration
Objective: 3.3
Select: 1
Q: The model is accurate on what it sees, but the needed document is often not retrieved. Where should effort go?
A. Model capability, by moving to a larger tier
B. Effort level, so that it reasons about the gap
C. Retrieval quality, since it is what limits accuracy
D. Prompt wording, by asking it to be more careful
Answer: C
Why: Find the binding constraint before optimising.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-024
Domain: Integration
Objective: 3.4
Select: 1
Q: A wrong tool result passes through unnoticed because only latency is monitored. What should be added?
A. Quality checks on tool results and final outputs
B. Token usage monitoring for each request
C. An alert on tool calls that return errors
D. Latency monitoring for each individual tool
Answer: A
Why: Monitor what can fail.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-025
Domain: Integration
Objective: 3.4
Select: 1
Q: A monitor counts only HTTP errors, so refused requests go unseen. What should it also count?
A. Responses slower than the latency objective
B. Responses whose stop reason is refusal
C. Responses whose stop reason is tool_use
D. Requests that the SDK retried automatically
Answer: B
Why: Refusals arrive as successful responses.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "refusal"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-026
Domain: Integration
Objective: 3.5
Select: 1
Q: A small, stable handbook fits easily in context and every question may touch any part. What is simplest?
A. Several subagents that each read one part
B. An agent that searches the handbook with tools
C. Put the whole handbook in the prompt and cache it
D. A vector index with a reranking step
Answer: C
Why: A full corpus is fine when small and stable.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-027
Domain: Integration
Objective: 3.6
Select: 1
Q: One service calls one fixed endpoint in a predictable way, with no model choice involved. What fits?
A. A second agent that owns the endpoint
B. A Skill that tells the model how to call it
C. An MCP server wrapping that one endpoint
D. A direct API call from code
Answer: D
Why: Use the simplest integration.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-028
Domain: Integration
Objective: 3.6
Select: 1
Q: A conversation must move to another agent that has its own instructions and tools and takes over the task. What is this?
A. An agent handoff
B. A subagent call that returns
C. A parallel fan-out
D. A prompt chain step
Answer: A
Why: A handoff transfers control of the task.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-029
Domain: Integration
Objective: 3.7
Select: 1
Q: An agent has five tools and uses all of them in most requests. What is reasonable?
A. Add a tool search step before each use
B. Load them all up front
C. Put each tool behind its own subagent
D. Load them one at a time as requests arrive
Answer: B
Why: Discovery pays off only with large catalogues.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-030
Domain: Integration
Objective: 3.7
Select: 1
Q: A very large tool catalogue is degrading tool choice. Which approach is indicated?
A. Prompt caching of all the definitions together
B. Longer descriptions for every tool in the catalogue
C. A single tool that takes the action name as text
D. Discover tools on demand instead of loading all
Answer: D
Why: Selection degrades with large catalogues; discovery helps.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-031
Domain: Integration
Objective: 3.8
Select: 1
Q: The API is overloaded for some minutes. Which behaviour is robust?
A. Retry in a tight loop until a call succeeds
B. Rotate to a new API key on every failed call
C. Back off with retries, then fall back or queue
D. Return an empty answer to the user as success
Answer: C
Why: Backoff and fallback degrade gracefully.
Source: https://platform.claude.com/docs/en/api/errors, section "HTTP errors"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-032
Domain: Integration
Objective: 3.8
Select: 1
Q: A service hits a spend limit and keeps retrying. What should its reliability design do instead?
A. Stop retrying, alert an owner and degrade gracefully
B. Queue the calls and retry each after a minute
C. Rotate to another API key in the same organisation
D. Back off exponentially and keep retrying until it works
Answer: A
Why: Not every 429 is transient.
Source: https://platform.claude.com/docs/en/api/rate-limits, section "Reaching your spend cap"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-033
Domain: Evaluation, Testing, and Optimization
Objective: 4.1
Select: 1
Q: A suite checks only correctness, yet the product fails because it is too slow. What should be added?
A. More correctness cases drawn from the slow requests
B. A judge score for how efficient the answer reads
C. A stricter pass threshold for correctness
D. A latency criterion with a measurable threshold
Answer: D
Why: Criteria are multidimensional.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Define your success criteria"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-034
Domain: Evaluation, Testing, and Optimization
Objective: 4.1
Select: 1
Q: An assistant passes accuracy tests but cites sources that do not support its claims. What metric was lacking?
A. Whether the answer's accuracy matches the reference
B. Whether each claim is supported by its cited source
C. Whether each cited source exists and can be opened
D. Whether the number of citations fits the length
Answer: B
Why: Faithfulness to sources must be measured.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-035
Domain: Evaluation, Testing, and Optimization
Objective: 4.2
Select: 1
Q: A stakeholder's goal is "customers should be happier". What is needed before testing?
A. Specific and measurable criteria tied to that goal
B. A pilot, after which the goal is defined from what was seen
C. A more capable model, so that results can be compared
D. A judge that scores how happy each reply would make a user
Answer: A
Why: Turn vague goals into measures.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Define your success criteria"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-036
Domain: Evaluation, Testing, and Optimization
Objective: 4.2
Select: 1
Q: A support process escalates anything involving safety. What must the success criteria include?
A. That the escalation rate stays below a fixed ceiling
B. That overall routing accuracy exceeds a set threshold
C. That safety cases are always escalated
D. That safety cases are closed as fast as other cases
Answer: C
Why: Process rules become criteria.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-037
Domain: Evaluation, Testing, and Optimization
Objective: 4.3
Select: 1
Q: A judge's scores rise over months while human ratings stay flat. What should be done?
A. Trust the judge, since it is more consistent than people
B. Recalibrate the judge on a fresh human-labelled set
C. Switch judges and compare the new scores with old ones
D. Raise the pass threshold to offset the higher scores
Answer: B
Why: Judge drift is detected against humans.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-038
Domain: Evaluation, Testing, and Optimization
Objective: 4.3
Select: 1
Q: What gives an LLM judge a stable basis for grading?
A. A detailed rubric with clear pass conditions
B. A single score from one to ten with no definitions
C. A judge free to use its own sense of quality
D. A rubric the judge writes afresh for each answer
Answer: A
Why: Clear rubrics reduce variance.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Tips for LLM-based grading"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-039
Domain: Evaluation, Testing, and Optimization
Objective: 4.4
Select: 1
Q: Which makes a comparison of two configurations fair?
A. Each configuration tested on the tasks it was tuned for
B. One run each, on the same day and the same hardware
C. A separate judge tuned to each configuration's style
D. The same tasks and grader, with repeated trials
Answer: D
Why: Hold everything but the change constant.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-040
Domain: Evaluation, Testing, and Optimization
Objective: 4.5
Select: 1
Q: Traces show correct retrieval but the answer ignores the retrieved passage. Where should the fix be sought?
A. In the retriever, by returning more passages
B. In the embedding model, by upgrading it
C. In the prompt and context assembly around it
D. In the index, by changing the chunk size
Answer: C
Why: The failing stage is after retrieval.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-041
Domain: Evaluation, Testing, and Optimization
Objective: 4.6
Select: 1
Q: A cheaper model is proposed to cut latency. What must be true before adopting it?
A. Its public benchmark scores are close to the current
B. Its price per token is lower than the current one
C. Its latency is lower on a single sample request
D. It meets the quality floor on the evaluation set
Answer: D
Why: Cost changes are bounded by quality.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-042
Domain: Evaluation, Testing, and Optimization
Objective: 4.7
Select: 1
Q: Where does an architect look for how to move to a newer model?
A. The rate limit page
B. The migration guides
C. The pricing page
D. The status page
Answer: B
Why: Guides list behaviour changes.
Source: https://platform.claude.com/docs/en/about-claude/models/overview, section "All models"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-043
Domain: Governance, Safety, and Risk Management
Objective: 5.1
Select: 1
Q: A support agent could be talked into issuing large refunds. Which guardrail addresses the path directly?
A. A screen on user messages for manipulation attempts
B. A system prompt stating the largest refund allowed
C. A limit enforced in the refund tool itself
D. A daily report of refunds above the usual amount
Answer: C
Why: Enforce at the action.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-044
Domain: Governance, Safety, and Risk Management
Objective: 5.1
Select: 1
Q: A consumer-facing agent is designed to present itself as a human. Which requirement does this break?
A. Disclosure that users are interacting with AI
B. A ban on collecting personal data without consent
C. Meaningful control over physical actions
D. Human review of every high-risk recommendation
Answer: A
Why: AI disclosure is required.
Source: https://www.anthropic.com/legal/aup, section "Additional Use Case Guidelines"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-045
Domain: Governance, Safety, and Risk Management
Objective: 5.2
Select: 1
Q: Before adopting a third-party MCP server, what should be done?
A. Accept it because it follows the protocol correctly
B. Test it against production data in a short trial
C. Grant it broad access first and narrow it after use
D. Verify that the source can be trusted
Answer: D
Why: Third-party tools are a supply-chain risk.
Source: https://code.claude.com/docs/en/security, section "Security foundation"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-046
Domain: Governance, Safety, and Risk Management
Objective: 5.2
Select: 2
Q: Which TWO steps reduce the effect of injection through tool results? (Choose two.)
A. Monitor outputs for signs of successful attacks
B. Summarise tool results and drop the originals from logs
C. Place tool results in the system prompt for review
D. Give the agent broader permissions so it can respond
E. Separate untrusted content from instructions
Answer: A, E
Why: Separation and monitoring are both recommended.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Continuous monitoring"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-047
Domain: Governance, Safety, and Risk Management
Objective: 5.3
Select: 1
Q: Two assistants take untrusted input: one only drafts text, one can send money. How do their exposures compare?
A. The one that sends money is far more exposed
B. Equal, if both use the same injection screen
C. Equal, since both read the same untrusted input
D. The drafting one, since it produces more text
Answer: A
Why: Capability determines exposure.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-048
Domain: Governance, Safety, and Risk Management
Objective: 5.4
Select: 1
Q: How can an approval requirement be enforced on a specific tool in Claude Code?
A. An allow rule that names the tool
B. A PreToolUse hook that asks or denies
C. A PostToolUse hook that asks or denies
D. A CLAUDE.md rule requiring approval
Answer: B
Why: The hook acts before the tool.
Source: https://code.claude.com/docs/en/hooks-guide, section "Structured JSON output"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-049
Domain: Governance, Safety, and Risk Management
Objective: 5.5
Select: 1
Q: A regulation requires that personal data not be retained. Which control demonstrates it?
A. A privacy notice stating that data is not retained
B. A request that users delete their chats after use
C. A configured retention setting with verification records
D. A system prompt telling the model not to remember data
Answer: C
Why: Controls must be verifiable.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-050
Domain: Governance, Safety, and Risk Management
Objective: 5.5
Select: 1
Q: Compliance requires that only approved tools be used. What shows it reliably?
A. Centrally enforced settings plus tool usage logs
B. A yearly attestation signed by each developer
C. A project CLAUDE.md naming the allowed tools
D. A published list of approved tools
Answer: A
Why: Enforce and record.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-051
Domain: Governance, Safety, and Risk Management
Objective: 5.6
Select: 1
Q: Bias is traced to the examples in the prompt, which all favour one background. What mitigation fits?
A. Remove all examples and do not measure again
B. Adjust the affected group's scores after the model
C. Use balanced, diverse examples and re-measure
D. Keep the examples and add an instruction to be fair
Answer: C
Why: Fix the source and verify.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-052
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.1
Select: 1
Q: A contract demands answers within one second, but the design chains five model calls. What should be raised?
A. Sign it, then measure and optimise after launch
B. Meet it by asking for shorter answers at each step
C. Meet it by quoting the latency of the first call
D. The design cannot meet it; change the design or terms
Answer: D
Why: Surface conflicts early.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-053
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.2
Select: 1
Q: A design accepts that rare wrong answers will reach users. How should the record treat this?
A. Omit it, since testing showed that it is rare
B. State it as residual risk, with its mitigation and owner
C. Record it as fixed once the guardrails are added
D. Transfer it to users with a general disclaimer
Answer: B
Why: Residual risk is stated openly.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-054
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.2
Select: 1
Q: Why record the constraints that drove an architecture decision?
A. So the evaluation can be skipped for later changes
B. So it can be revisited when they change
C. So the trade-offs need not be listed separately
D. So the decision cannot be reopened after approval
Answer: B
Why: Context makes decisions reviewable.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-055
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.3
Select: 1
Q: A runbook omits who to call when the guardrails fire. What is missing?
A. An escalation path with named owners
B. The evaluation results from before launch
C. A description of how the guardrails were built
D. The list of prompts the guardrails replaced
Answer: A
Why: Operations need escalation.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-056
Domain: Developer Productivity and Operational Enablement
Objective: 7.1
Select: 1
Q: A shared plugin depends on another and must avoid breaking updates. What is declared?
A. A dependency name with no version constraint
B. An exact copy of the other plugin in its folder
C. A version range for the dependency
D. A note in the README asking users not to update
Answer: C
Why: Ranges control upgrades.
Source: https://code.claude.com/docs/en/plugins/dependencies, section "Plugin dependencies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-057
Domain: Developer Productivity and Operational Enablement
Objective: 7.2
Select: 1
Q: An SDK application must record every tool execution for audit. Which hook fits?
A. Stop
B. PreCompact
C. UserPromptSubmit
D. PostToolUse
Answer: D
Why: It fires after tools run.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "How hooks work"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-058
Domain: Developer Productivity and Operational Enablement
Objective: 7.2
Select: 1
Q: A hook returns allow for a command that a deny rule matches. What happens?
A. The deny rule still applies
B. The more recently added one wins
C. The hook's allow overrides the rule
D. The user is asked to decide
Answer: A
Why: Deny rules are not bypassed by hooks.
Source: https://code.claude.com/docs/en/permissions, section "Precedence among rules, hooks, and mods"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-059
Domain: Developer Productivity and Operational Enablement
Objective: 7.3
Select: 1
Q: A team stops reading AI-generated diffs because tests pass. What should be required?
A. A higher test coverage target before merging
B. A label marking which changes were AI written
C. A second AI review that can approve on its own
D. Human review and ownership of what is merged
Answer: D
Why: Tests do not replace accountability.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 7.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-R-060
Domain: Developer Productivity and Operational Enablement
Objective: 7.3
Select: 1
Q: How should responsibility for an AI-assisted module be assigned?
A. To the developer who ran the agent, whether or not they read it
B. To a named person or team who understands it
C. To the reviewer agent that approved the change
D. To the whole team collectively, with no named owner
Answer: B
Why: Named ownership.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 7.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked
