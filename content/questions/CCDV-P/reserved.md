# CCDV-P reserved bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCDVP-R-001
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.1
Select: 1
Q: A team considers a multi-agent design for a low-value, high-volume task. What is the main caution?
A. Coordination overhead makes it less accurate than one call on any task
B. Each subagent needs its own rate limit, which the organisation must buy
C. Subagents cannot use tools in parallel, so latency rises with each one
D. It uses far more tokens than a single chat interaction
Answer: D
Why: Token cost must be justified by the task's value.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Benefits of a multi-agent system"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-002
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.1
Select: 2
Q: Which TWO are reasons subagents help with a broad research question? (Choose two.)
A. Their independent answers make evaluating the final result unnecessary
B. They share a live memory, so findings do not need to be returned
C. They explore different aspects at the same time
D. Each works in its own context window
E. They reuse the lead agent's cached context, so they add little token cost
Answer: C, D
Why: Separate contexts and parallel work compress large material. They still cost tokens and need evaluation.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Benefits of a multi-agent system"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-003
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.1
Select: 1
Q: Unattended orchestration must run approved tools without prompts and refuse anything else. Which combination fits?
A. An allow list together with a mode that denies the rest
B. Accept edits, with a system prompt that names the permitted tools
C. Bypass permissions, with a deny rule for each tool known to be risky
D. Default mode, with an approval callback that accepts every request
Answer: A
Why: The deny-by-default mode plus allow rules gives a locked-down headless agent.
Source: https://code.claude.com/docs/en/agent-sdk/permissions, section "How permissions are evaluated"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-004
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.2
Select: 1
Q: A multi-step agent fails late in a long run. Which design avoids repeating all the work?
A. Compact the history and restart the task from its first step
B. Resume from a checkpoint taken before the failure
C. Retry the failed step with a higher effort level and no saved state
D. Restart from the beginning with the error added to the first prompt
Answer: B
Why: Restarting long runs is costly, so state is checkpointed and resumed.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-005
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.2
Select: 1
Q: A user wants to try a risky alternative from an agent's current state while keeping that state. What should be used?
A. A resume of the same session
B. A compaction of the session
C. A fork of the session
D. A new session with a summary
Answer: C
Why: Forking branches the history and leaves the original.
Source: https://code.claude.com/docs/en/agent-sdk/sessions, section "Work with sessions"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-006
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.3
Select: 1
Q: Which signal most favours an agent over a fixed workflow?
A. The inputs fall into several categories with separate prompts
B. The number of steps cannot be known in advance
C. The output must be checked against clear criteria and revised
D. The task has many steps, all of which are known in advance
Answer: B
Why: Open-ended work needs model-driven control.
Source: https://www.anthropic.com/research/building-effective-agents, section "Agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-007
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.3
Select: 1
Q: A framework hides the underlying prompts and responses, making failures hard to debug. What is advised?
A. Switch to a second framework that offers a visual debugger
B. Raise the effort level so that fewer failures need debugging
C. Add more logging around the framework's public functions only
D. Understand the underlying code, or call the API directly
Answer: D
Why: Hidden layers make debugging harder.
Source: https://www.anthropic.com/research/building-effective-agents, section "When and how to use frameworks"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-008
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.4
Select: 1
Q: Tool result clearing keeps breaking the prompt cache for little gain. What should be configured?
A. A minimum number of tokens to clear each time
B. A lower token threshold, so that clearing starts earlier
C. Thinking block clearing alongside the tool result clearing
D. A shorter cache lifetime, so stale prefixes expire sooner
Answer: A
Why: Clearing invalidates the cached prefix, so each clear should be worth it.
Source: https://platform.claude.com/docs/en/build-with-claude/context-editing, section "Context editing and prompt caching"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-009
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.4
Select: 1
Q: A long session must get new instructions without losing the cached prefix. What should be done on a supported model?
A. Add the new instruction to the description of one of the tools
B. Insert it into the first user turn, ahead of the cached history
C. Append a system message later instead of editing the start
D. Edit the top-level system prompt and keep the same cache breakpoint
Answer: C
Why: Changing the prefix invalidates the cache; appending does not.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Change instructions or tools and keep the cache"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-010
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.4
Select: 1
Q: Compaction drops a subtle design decision that mattered later. What is the lesson?
A. Tune what compaction keeps, since aggressive summaries lose detail
B. Compact earlier and more often so each summary covers less
C. Keep the most recent turns only and discard the older ones
D. Disable compaction and rely on the model's full context window
Answer: A
Why: The summary must be tuned to retain what matters.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Compaction"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-011
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.1
Select: 1
Q: A pipeline treats a refusal like a server error and retries the same request in a loop. What is wrong?
A. A refusal is a truncation that needs a larger max_tokens
B. A refusal is a successful response that needs its own handling
C. A refusal is an HTTP 403 that needs different credentials
D. A refusal is a rate limit that needs a longer backoff
Answer: B
Why: Refusals are not errors; handle or fall back deliberately.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "refusal"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-012
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.1
Select: 1
Q: Which failures are reasonable to retry with backoff?
A. Request too large errors, during periods of low traffic
B. Authentication errors, since keys may propagate slowly
C. Invalid request errors, after waiting longer each time
D. Overloaded and server errors, plus timeouts
Answer: D
Why: Only transient failures can succeed unchanged.
Source: https://platform.claude.com/docs/en/api/errors, section "Retries"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-013
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: Traffic jumps sharply at launch and requests get 429 although usage is under the per-minute limits. What explains it?
A. The token bucket resets once a minute, so bursts are rejected
B. Output tokens are estimated from max_tokens and counted upfront
C. Ramp limits on sudden increases, so traffic should grow gradually
D. Cold caches make the first requests count double for a while
Answer: C
Why: Ramp up gradually.
Source: https://platform.claude.com/docs/en/api/rate-limits, section "Rate limits"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-014
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: A million classifications are needed by tomorrow and must not compete with live traffic. What fits?
A. Parallel Messages requests throttled to half the rate limit
B. One Messages request per thousand items, at low effort
C. The Message Batches API
D. Streaming requests scheduled during the night hours
Answer: C
Why: Batches handle bulk asynchronous work.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-015
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: A call that may run for more than ten minutes drops on idle connections. What is advised?
A. Use streaming or the Message Batches API
B. Keep the blocking call and add automatic retries
C. Split the work across several blocking calls in parallel
D. Raise max_tokens and keep the request non-streaming
Answer: A
Why: Long requests should stream or batch.
Source: https://platform.claude.com/docs/en/api/errors, section "Long requests"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-016
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: A queue in front of the API keeps growing during peaks. What should the system do?
A. Retry rejected calls immediately until capacity frees
B. Apply backpressure and prioritise interactive work
C. Drop the oldest queued requests without telling callers
D. Accept all work and let the callers' timeouts shed it
Answer: B
Why: Backpressure and priority protect users.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 2.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-017
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.3
Select: 1
Q: A prompt change is ready for production. Which rollout limits the damage of a regression?
A. All traffic at once after it passes the offline evaluation suite
B. Model, prompt and tools released together behind one flag
C. All traffic for internal users first, with no metrics collected
D. A small share of traffic first, with metrics and a way back
Answer: D
Why: Staged rollout with rollback bounds impact.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 2.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-018
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.3
Select: 1
Q: A remote MCP server must serve many clients over the network. Which transport fits?
A. stdio
B. Streamable HTTP
C. A shared volume
D. A Unix pipe
Answer: B
Why: stdio is for a local subprocess; HTTP serves remote clients.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/transports, section "Transports"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-019
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.3
Select: 1
Q: An organisation must limit which MCP servers developers can connect. Where is this enforced?
A. In managed settings with an allowlist
B. In a deny rule in each user's settings
C. In each project's committed .mcp.json file
D. In the CLAUDE.md shared by the team
Answer: A
Why: Managed allowlists cannot be overridden by users.
Source: https://code.claude.com/docs/en/mcp, section "Server status"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-020
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.4
Select: 1
Q: An answer must point to the exact passages it used, with valid references. Which feature fits?
A. Asking for quotes with page numbers in the prompt
B. A second call that matches each claim to a page
C. Citations enabled on the provided documents
D. Structured output with a field for page numbers
Answer: C
Why: The API extracts cited text from the documents.
Source: https://platform.claude.com/docs/en/build-with-claude/citations
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-021
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.4
Select: 1
Q: Answers from a RAG system are wrong. What should be checked first?
A. Whether the system prompt tells the model to be accurate
B. Whether a larger model answers the same questions better
C. Whether the answers would improve at a higher effort level
D. Whether the right passages were actually retrieved
Answer: D
Why: Separate retrieval failures from generation failures.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 2.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-022
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.4
Select: 1
Q: The right passage is retrieved but ranked twentieth, and only five are sent. What helps?
A. Smaller chunks, so that more of them fit in the five
B. A prompt telling the model the passages may be incomplete
C. A reranking step before the passages are selected
D. A larger model that reasons well from partial evidence
Answer: C
Why: Reranking moves the relevant passage into the window.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 2.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-023
Domain: Observability and Production Monitoring
Objective: 3.1
Select: 1
Q: How can usage and cost of Claude Code be exported across an organisation?
A. By adding a CLAUDE.md rule that reports cost
B. By parsing each developer's local transcripts weekly
C. By reading spend totals from each repository's history
D. Through OpenTelemetry metrics and events
Answer: D
Why: OTel is the export mechanism.
Source: https://code.claude.com/docs/en/monitoring-usage, section "Monitoring"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-024
Domain: Observability and Production Monitoring
Objective: 3.1
Select: 1
Q: Which data lets a team attribute spend to particular agent runs?
A. Token and cost metrics recorded with run identifiers
B. The number of requests sent with each API key
C. Token counts estimated from the length of prompts
D. Organisation spend totals reported for each day
Answer: A
Why: Cost must be measured per run to be attributed.
Source: https://code.claude.com/docs/en/agent-sdk/observability, section "Observability with OpenTelemetry"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-025
Domain: Observability and Production Monitoring
Objective: 3.1
Select: 1
Q: Why are structured logs preferred to free text for agent operations?
A. Their compact form lowers the model's token usage
B. Their fields can be filtered and aggregated reliably
C. Their fields are redacted automatically before storage
D. Their records link into traces, so tracing is unneeded
Answer: B
Why: Structure enables analysis.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-026
Domain: Observability and Production Monitoring
Objective: 3.2
Select: 1
Q: Which is a usable service-level indicator for an agent product?
A. The number of tokens consumed per active user
B. The share of tasks completed correctly within a time limit
C. The share of requests that returned HTTP 200
D. The average number of tool calls made per task
Answer: B
Why: An SLI measures user-visible quality or latency.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-027
Domain: Observability and Production Monitoring
Objective: 3.2
Select: 1
Q: An alert fires on every single failed request and is now ignored. What is better?
A. Alert on each failed request but route it to a quieter channel
B. Replace alerts with a weekly review of the error dashboard
C. Alert only when every request has failed for a full hour
D. Alert when the error rate threatens the agreed objective
Answer: D
Why: Alerts should tie to objectives.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-028
Domain: Observability and Production Monitoring
Objective: 3.3
Select: 1
Q: Thousands of traces are collected daily and nobody can read them all. What is a sound method?
A. Read the newest hundred traces and ignore the earlier ones
B. Ask the agent to summarise what went wrong in its own runs
C. Sample them and group failures into cohorts by cause
D. Keep only traces that raised an API error and read those
Answer: C
Why: Sampling and cohort analysis find systematic causes.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-029
Domain: Observability and Production Monitoring
Objective: 3.3
Select: 1
Q: A sample of traces is taken only from successful runs. What is wrong?
A. It cannot show how or why the failures happen
B. Successful runs are too long to store at any useful rate
C. It biases the sample toward the more expensive runs
D. Traces of successful runs cannot be grouped into cohorts
Answer: A
Why: Samples must include failures.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-030
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: A tool returns correct data but the final answer is wrong. Where does the fault most likely lie?
A. In the tool, which should return less data to the model
B. In the transport, which may have altered the result
C. In how the model or harness used the result
D. In the tool's input schema, which should be made stricter
Answer: C
Why: Check each layer; the data layer has been cleared.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-031
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: How can a team tell whether a failure comes from the model or from the harness?
A. Upgrade the model and the harness together and rerun
B. Replay the same inputs while holding one layer fixed
C. Read the final answer and judge which layer it sounds like
D. Ask the model which of the two layers caused the failure
Answer: B
Why: Controlled replay isolates the layer.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-032
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: An agent's tool call is unexpectedly blocked or changed. Which component should be inspected first?
A. The hooks and permission rules around the tool
B. The model's effort level for the session
C. The context window left in the session
D. The tool's name and the order of definitions
Answer: A
Why: Hooks can block or rewrite tool calls.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "How hooks work"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-033
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: A failure appears only with very long inputs. What should be suspected and tested first?
A. A tool schema that fails validation
B. A rate limit on requests per minute
C. A prompt cache entry that expired
D. Context limits or truncation along the path
Answer: D
Why: Length-dependent failures point to limits.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-034
Domain: Advanced Debugging and Incident Response
Objective: 4.2
Select: 1
Q: After an incident is fixed, what keeps it from returning unnoticed?
A. Keep the failed traces and reread them before big releases
B. Write it up in the incident review and close the ticket
C. Add a line to the system prompt telling the model to avoid it
D. Add it to the evaluation suite and add monitoring for it
Answer: D
Why: Incidents become tests and monitors.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-035
Domain: Advanced Debugging and Incident Response
Objective: 4.2
Select: 1
Q: A rollback is impossible because the old configuration was overwritten. Which practice prevents this?
A. Freeze the configuration permanently after the launch
B. Edit the live configuration only through a reviewed request
C. Keep every released configuration versioned and restorable
D. Take a screenshot of the settings after each incident
Answer: C
Why: Rollback needs retained versions.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-036
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.1
Select: 1
Q: An evaluation suite passes while users report failures on edge cases. What is wrong with the suite?
A. It does not mirror the real task distribution and edge cases
B. It grades with code where an LLM judge should have been used
C. Its thresholds are set too high for the model to reach
D. It has too few repeated runs of each case to be stable
Answer: A
Why: Validity depends on representative cases.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Eval design principles"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-037
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.1
Select: 1
Q: A flaky case makes the CI gate fail at random. What is the sound response?
A. Lower the whole suite's threshold until it stops failing
B. Run it several times and set a threshold, or fix the case
C. Retry it until it passes and record only the passing run
D. Remove the case from the suite and test it after release
Answer: B
Why: Non-determinism needs thresholds, not retries until green.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-038
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.2
Select: 1
Q: How is an LLM judge's agreement with experts established?
A. Ask the judge to explain each grade and read a few
B. Run the judge twice and check that its grades repeat
C. Compare its grades with human grades on a labelled set
D. Compare its grades with those of a second LLM judge
Answer: C
Why: Agreement is measured against human labels.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-039
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.2
Select: 1
Q: When is LLM-based grading appropriate?
A. When the output is a number that must match exactly
B. When judgement is needed that code rules cannot express
C. When the answer is one label from a short fixed list
D. When a required string must appear in every answer
Answer: B
Why: Use code where possible and models for nuance.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Grade your evaluations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-040
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.3
Select: 1
Q: Which method tests whether a change helps real users?
A. An A/B test with a chosen metric and enough traffic
B. An offline evaluation on a fixed set of past cases
C. A survey asking users which variant they would prefer
D. Releasing to everyone and comparing with last month
Answer: A
Why: Online experiments measure real effect.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-041
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.3
Select: 1
Q: Live quality must be tracked without grading every response. What is practical?
A. Grade only the responses that users rate down
B. Rely on the offline suite and user complaints
C. Grade every response with a second, larger model
D. Grade a sampled share of live traffic continuously
Answer: D
Why: Sampling gives ongoing signal at manageable cost.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-042
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.3
Select: 1
Q: An A/B test is stopped as soon as the new variant looks ahead. What is the problem?
A. The metric must then be changed before the next test
B. Stopping early biases the result toward the old variant
C. The sample grows too large to show any difference
D. Early differences may be noise rather than a real effect
Answer: D
Why: Decide sample size in advance.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-043
Domain: Cost and Latency Optimization at Scale
Objective: 6.1
Select: 1
Q: Most requests are easy and a few are hard. Which design lowers cost without hurting the hard ones?
A. Send every request to the larger model at low effort
B. Route easy requests to a smaller model and hard ones to a larger
C. Cache every response and reuse it for similar requests
D. Send every request to the smaller model and retry failures
Answer: B
Why: Routing matches model cost to difficulty.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Routing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-044
Domain: Cost and Latency Optimization at Scale
Objective: 6.1
Select: 1
Q: One tenant's usage can blow the whole budget. What control helps?
A. Per-tenant budgets with limits and alerts
B. A monthly review of the usage report by tenant
C. A shorter maximum response for every tenant
D. One organisation spend cap, set a little higher
Answer: A
Why: Budgets per tenant contain spend.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 6.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-045
Domain: Cost and Latency Optimization at Scale
Objective: 6.2
Select: 1
Q: An agent calls several independent read-only tools one at a time. What cuts latency?
A. Raise the turn limit so the agent is not cut off
B. Lower the effort so each call is chosen faster
C. Let the read-only calls run concurrently
D. Stream the final answer as soon as it starts
Answer: C
Why: Parallel read-only work reduces wall time.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Parallel tool execution"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-046
Domain: Cost and Latency Optimization at Scale
Objective: 6.2
Select: 2
Q: Which TWO changes tend to reduce latency? (Choose two.)
A. Choosing a faster model for the task
B. Adding more examples to each request
C. Raising the effort level for every request
D. Trimming prompt and output length
E. Sending independent calls one after another
Answer: A, D
Why: Smaller work and faster models respond sooner.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-047
Domain: Cost and Latency Optimization at Scale
Objective: 6.2
Select: 1
Q: The first request after idle time is noticeably slow for a large shared prompt. What can reduce that?
A. Pre-warming the cache before users arrive
B. Raising max_tokens on that first request
C. Sending that first request through a batch
D. Streaming the response to that first request
Answer: A
Why: Pre-warming writes the cache ahead of traffic.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Pre-warming the cache"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-048
Domain: Runtime Guardrails and Production Security
Objective: 7.1
Select: 1
Q: With Bash sandboxing on, which of these still runs outside the sandbox?
A. A shell command run by Claude
B. A local MCP server
C. A test script launched from Bash
D. A package install run by Claude
Answer: B
Why: Hooks and local MCP servers run with the user's access.
Source: https://code.claude.com/docs/en/sandboxing, section "Tools and programs that run outside the sandbox"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-049
Domain: Runtime Guardrails and Production Security
Objective: 7.1
Select: 1
Q: A guardrail blocks many legitimate requests. What is the right response?
A. Lower every threshold without measuring what gets through
B. Tell users how to phrase requests so the filter passes them
C. Measure false positives and tune the threshold with cases
D. Remove the guardrail until complaints stop, then restore it
Answer: C
Why: Tune guardrails against measured error rates.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 7.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-050
Domain: Runtime Guardrails and Production Security
Objective: 7.2
Select: 1
Q: An attacker plants text in a file the agent reads, asking it to send secrets out. What is this?
A. Token passthrough
B. A direct jailbreak
C. DNS rebinding
D. Prompt injection
Answer: D
Why: Injected text tries to redirect the agent.
Source: https://code.claude.com/docs/en/security, section "Protect against prompt injection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-051
Domain: Runtime Guardrails and Production Security
Objective: 7.2
Select: 1
Q: Before launch, how are an agent's injection defences tested?
A. Ask the model to list the attacks that could succeed against it
B. Run the functional evaluation suite on a larger sample of cases
C. Red team it with adversarial inputs and fix what gets through
D. Monitor production closely and fix attacks as they appear
Answer: C
Why: Adversarial testing finds gaps.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 7.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-052
Domain: Runtime Guardrails and Production Security
Objective: 7.2
Select: 2
Q: Which TWO rules apply to access tokens with MCP? (Choose two.)
A. Any unexpired token from a known issuer is accepted
B. Tokens are not placed in the URL query string
C. Servers forward client tokens unchanged to upstream APIs
D. Servers check the token was issued for them
E. Tokens go in the query string when headers are awkward
Answer: B, D
Why: Audience binding and no tokens in URLs.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization, section "Token Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-053
Domain: Runtime Guardrails and Production Security
Objective: 7.3
Select: 1
Q: Where should an agent's API key never appear?
A. In a server-side environment variable
B. In the CI system's encrypted secrets
C. In a secret manager that the server reads
D. In prompts, source control or client-side code
Answer: D
Why: Those places expose the key.
Source: https://platform.claude.com/docs/en/manage-claude/api-keys, section "Create and use a key"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-054
Domain: Runtime Guardrails and Production Security
Objective: 7.3
Select: 1
Q: After an incident nobody can tell which agent changed a record. What was missing?
A. A distinct identity per agent with audit logging
B. A larger context window to recall actions
C. Tracing of token usage for each run
D. A shared service account with audit logging
Answer: A
Why: Attribution needs identity and logs.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 7.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-055
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.1
Select: 1
Q: Parallel agents change overlapping modules and merges keep failing. What helps most?
A. Give every agent its own worktree and keep the same split
B. Split the work so that each agent owns separate files
C. Merge less often so that conflicts arrive all at once
D. Ask the agents to tell each other before editing a module
Answer: B
Why: Decomposition avoids conflicts.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 8.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-056
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.2
Select: 1
Q: A new AI review bot is to gate merges. What should come first?
A. Make it a required check and relax it if people complain
B. Run it in shadow mode and measure its findings
C. Let it approve small pull requests to save reviewer time
D. Replace one human reviewer and compare the defect rate
Answer: B
Why: Calibrate before gating.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 8.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-057
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.2
Select: 1
Q: By itself, what does a Claude Code Review do to a pull request?
A. Posts findings without approving or blocking it
B. Requests changes until every finding is resolved
C. Approves it when it finds no important issues
D. Pushes commits that fix the problems it finds
Answer: A
Why: Gating needs a separate approval mechanism.
Source: https://code.claude.com/docs/en/code-review, section "Code Review"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-058
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.3
Select: 1
Q: An unattended agent meets an ambiguous, irreversible step. What should it do?
A. Choose the most likely option and record the assumption
B. Skip it, finish the rest and report the task as done
C. Pause at a checkpoint and escalate to a person
D. Retry the step with a higher effort level and proceed
Answer: C
Why: Irreversible ambiguity escalates.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 8.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-059
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.4
Select: 1
Q: An organisation must stop developers from loosening permission rules. What applies?
A. A user settings file distributed during onboarding
B. A CLAUDE.md rule asking developers to keep defaults
C. A project settings file committed to each repository
D. Managed settings that allow only managed rules
Answer: D
Why: Managed settings override user and project levels.
Source: https://code.claude.com/docs/en/managed-settings, section "Deploy a managed settings file"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-R-060
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.4
Select: 1
Q: Which level takes priority when managed and user settings disagree?
A. The managed setting
B. Whichever was edited most recently
C. The stricter of the two, merged by key
D. The user setting, as the most specific
Answer: A
Why: Managed settings sit above other levels.
Source: https://code.claude.com/docs/en/managed-settings, section "Deploy managed settings"
Support: direct
Checked: 2026-12-26
Status: ai-checked
