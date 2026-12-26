# CCDV-P study bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCDVP-S-001
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.1
Select: 1
Q: A research product must explore several independent directions at once, and the value of each answer is high. Which design fits?
A. A lead agent that delegates to subagents working in parallel
B. A single agent with a larger context window that researches one direction at a time
C. A prompt chain that fixes the directions and search steps before the run begins
D. Several agents that each research the whole question, followed by a vote
Answer: A
Why: Orchestrator-worker suits open, parallel exploration. Sequential or fixed paths do not.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Architecture overview for Research"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-002
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.1
Select: 1
Q: A lead agent spawns many subagents for a simple fact question. What should be changed?
A. Set a hard cap of one subagent for every query the system receives
B. Lower the lead agent's maximum output so that it cannot spawn as many
C. Move the lead agent to a smaller model that delegates less often
D. Put rules in its prompt that scale effort to query complexity
Answer: D
Why: Explicit scaling rules stop over-investment in simple queries.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Prompt engineering and evaluations for research agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-003
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.1
Select: 1
Q: A supervisor agent must let one worker only read code and never change it. How is this enforced?
A. Run the worker in plan mode and tell it to skip any edits
B. State in the worker's prompt that it is a read-only reviewer
C. Define that subagent with a restricted tool list
D. List only the read tools in the supervisor's allowed tools
Answer: C
Why: Tool restrictions are enforced by the harness; a request is not.
Source: https://code.claude.com/docs/en/agent-sdk/subagents, section "Subagents in the SDK"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-004
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.2
Select: 1
Q: A long-running agent must continue tomorrow with the same history. What should the application keep?
A. The request ID of the last call, to fetch the history from the API
B. The session ID, so that the session can be resumed
C. The message list from the last response, which holds the history
D. A transcript summary to place in the next run's system prompt
Answer: B
Why: Resuming by session ID restores the conversation.
Source: https://code.claude.com/docs/en/agent-sdk/sessions, section "Work with sessions"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-005
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.2
Select: 1
Q: An agent working for hours must remember decisions beyond its context window. Which technique fits?
A. Moving to a model with a larger window and keeping all history
B. Caching the history so that it no longer counts toward the window
C. Writing notes to storage outside the context and reading them
D. Relying on compaction to keep every decision in its summary
Answer: C
Why: Structured note-taking persists state outside the window.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Context retrieval and agentic search"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-006
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.3
Select: 1
Q: Production data shows an agent follows the same four steps in nearly every run, with rare variation. What should be considered?
A. Keep the agent, and list the four steps in its system prompt
B. Keep the agent, and lower its effort to make runs cheaper
C. Split the four steps across four subagents with a lead agent
D. Encode those steps as a workflow and keep the agent for the rest
Answer: D
Why: Predictable paths are cheaper and more reliable as workflows.
Source: https://www.anthropic.com/research/building-effective-agents, section "When (and when not) to use agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-007
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.3
Select: 1
Q: Several teams build agents with different harnesses and incompatible logging. What should a platform lead do first?
A. Adopt a popular framework and require every team to move to it
B. Agree on shared standards from evidence of what works in production
C. Let each team keep its own harness and compare them in a year
D. Mandate the harness that the most senior team already uses
Answer: B
Why: Standards follow production evidence.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 1.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-008
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.4
Select: 1
Q: Old tool results deep in history take most of the context. Which light-touch change helps first?
A. Clear the old tool results from the history
B. Remove tool definitions that the last turn did not use
C. Summarise the system prompt so it takes fewer tokens
D. Drop the oldest user messages, including the first one
Answer: A
Why: Clearing stale tool results is a safe first step.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Compaction"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-009
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.4
Select: 1
Q: An agent has hundreds of tools and picks wrong ones while definitions fill the context. What fits?
A. Prompt caching of all definitions, so they stop filling context
B. Tool search that loads only the tools a request needs
C. Longer tool descriptions, so that choices become clearer
D. One general tool that takes the operation as a text field
Answer: B
Why: On-demand discovery cuts context and improves selection.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-010
Domain: Advanced Agent Architecture and Orchestration
Objective: 1.4
Select: 1
Q: An agent preloads whole files "just in case" and loses focus. What is the alternative?
A. Keep references and load data when it is actually needed
B. Move to a model with a larger window and keep preloading them
C. Preload them after the instructions so they are cached and read
D. Preload the files, but summarise each one before the task starts
Answer: A
Why: Just-in-time retrieval keeps context small.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Context retrieval and agentic search"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-011
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.1
Select: 1
Q: A 429 arrives because the monthly spend cap was reached. What should the client's breaker do?
A. Back off exponentially with jitter, since 429 is always transient
B. Fail over to another model in the same organisation and continue
C. Queue the requests and retry each after the usual retry-after delay
D. Stop retrying and alert, since retries fail until access resumes
Answer: D
Why: A spend cap is not a transient limit.
Source: https://platform.claude.com/docs/en/api/rate-limits, section "Reaching your spend cap"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-012
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.1
Select: 1
Q: A response ends with model_context_window_exceeded. What should the fallback logic do?
A. Retry with a larger max_tokens so the answer can finish
B. Fall back to a refusal handler with a different model
C. Treat it as truncated and reduce or compact the context
D. Wait for the retry-after time and resend the same request
Answer: C
Why: It is a context stop, distinct from rate limits and refusals.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "model_context_window_exceeded"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-013
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.1
Select: 2
Q: Which TWO signals let a client tell how to treat a failed or stopped call? (Choose two.)
A. The stop reason on successful responses
B. The order of fields in the request body
C. The length of the request ID string
D. The time of day the call was sent
E. The HTTP status and error type
Answer: A, E
Why: Errors and stop reasons are distinct channels.
Source: https://platform.claude.com/docs/en/api/errors, section "HTTP errors"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-014
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: A workload hits the input-token limit, although most of each prompt is a repeated prefix. What raises throughput?
A. Send the requests as separate conversations to reset the count
B. Lower max_tokens, which is counted against the input limit
C. Cache the prefix, since cached input does not count toward the limit
D. Spread the calls over several API keys in the same workspace
Answer: C
Why: Cache-aware limits make caching a throughput lever.
Source: https://platform.claude.com/docs/en/api/rate-limits, section "Cache-aware ITPM"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-015
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: One tenant's batch job starves others that share a workspace. What helps isolate them?
A. Automatic retries with backoff for the tenants that are starved
B. A higher usage tier, so that the shared limit is large enough
C. Separate API keys for each tenant within the same workspace
D. Separate workspaces with their own configured limits
Answer: D
Why: Workspace limits contain one consumer's usage.
Source: https://platform.claude.com/docs/en/api/rate-limits
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-016
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.2
Select: 1
Q: How does the API replenish rate-limit capacity?
A. All at once at the start of each hour
B. Continuously, up to the maximum limit
C. Only after a full day with no requests
D. When the client sends a reset request
Answer: B
Why: The token bucket refills continuously.
Source: https://platform.claude.com/docs/en/api/rate-limits, section "About rate limits"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-017
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.3
Select: 1
Q: A release must not change behaviour when a newer model ships. What should the deployment do?
A. Pin the specific model version and upgrade it on purpose
B. Use the model alias and watch error rates after each release
C. Freeze the system prompt, which keeps behaviour constant
D. Leave the default model and pin only the SDK version
Answer: A
Why: Pinning makes model change a deliberate rollout.
Source: https://code.claude.com/docs/en/model-config, section "Model aliases"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-018
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.3
Select: 1
Q: A local HTTP MCP server can be reached by a malicious web page through DNS rebinding. What must the server validate?
A. The request's content type
B. The Origin header of incoming connections
C. The protocol version sent
D. The User-Agent header
Answer: B
Why: Origin validation blocks rebinding attacks.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/transports, section "Security Warning"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-019
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.3
Select: 1
Q: A rollback of a prompt change takes a day because prompts are edited in place. What fixes this?
A. Ask the model to restore the earlier behaviour on request
B. Require two people to approve each edit made in place
C. Version prompts and deploy them as releasable artefacts
D. Keep a changelog describing each edit to the live prompt
Answer: C
Why: Versioned configuration makes rollback immediate.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 2.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-020
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.4
Select: 1
Q: A codebase changes constantly and a prebuilt embedding index goes stale. Which approach helps?
A. Load the whole repository into a cached system prompt
B. Rebuild the embedding index on a monthly schedule
C. Add a reranker on top of the existing index
D. Let the agent search the live files with tools as needed
Answer: D
Why: Agentic search reads current data.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Context retrieval and agentic search"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-021
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.4
Select: 1
Q: A retrieval tool's results should be citable with their source. How should they be returned?
A. As search result blocks with citations enabled
B. As plain text blocks that name the source inside the string
C. As documents added to the system prompt after each search
D. As a JSON string holding titles, addresses and passages
Answer: A
Why: search_result blocks carry source and enable citations.
Source: https://platform.claude.com/docs/en/build-with-claude/search-results
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-022
Domain: Production Integration, Reliability, and Knowledge Grounding
Objective: 2.4
Select: 1
Q: Retrieved chunks cut tables in half, so answers miss values. What should be changed?
A. The prompt, asking the model to infer the missing cells
B. The chunking, so that related content stays together
C. The number of chunks sent, keeping the same boundaries
D. The embedding model, keeping the same chunk boundaries
Answer: B
Why: Chunk boundaries determine what the model can see.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 2.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-023
Domain: Observability and Production Monitoring
Objective: 3.1
Select: 1
Q: A team must see which tool calls and model requests made one agent run slow. What should they collect?
A. API error logs showing the requests that failed
B. The final answer of each run, with its total duration
C. Token and cost totals for each run, grouped by day
D. Traces with spans for model requests and tool calls
Answer: D
Why: Traces show the structure and timing of a run.
Source: https://code.claude.com/docs/en/agent-sdk/observability, section "Observability with OpenTelemetry"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-024
Domain: Observability and Production Monitoring
Objective: 3.1
Select: 1
Q: Logs of agent runs must support debugging but the data includes personal information. What is the right approach?
A. Log everything and ask engineers not to read personal details
B. Log only the final answers, which carry less personal information
C. Log structured metadata and redact or omit sensitive content
D. Log full prompts and responses, encrypted, and keep them indefinitely
Answer: C
Why: Observability has to respect privacy limits.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-025
Domain: Observability and Production Monitoring
Objective: 3.2
Select: 1
Q: Quality falls slowly over weeks with no deploy. What should monitoring watch for?
A. Drift in inputs and in sampled output quality scores
B. Server latency and availability, which move before quality does
C. The API error rate, since a quality drift shows up as errors
D. Changes to the prompt file, since behaviour follows its version
Answer: A
Why: Inputs and outputs can drift without code change.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-026
Domain: Observability and Production Monitoring
Objective: 3.2
Select: 1
Q: A release must not ship if it breaches the latency objective. Where does the check belong?
A. In an alert that fires after users have met the slow version
B. In a review of production metrics once the rollout is complete
C. In the release criteria, measured before and after rollout
D. In the system prompt, asking the model to answer within the limit
Answer: C
Why: Objectives gate releases.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-027
Domain: Observability and Production Monitoring
Objective: 3.2
Select: 1
Q: An agent's latency objective is about what users feel. Which measure fits best?
A. The total tokens used to finish each task
B. The share of requests returning HTTP 200
C. The average model response time per call
D. A high percentile of end-to-end task time
Answer: D
Why: Percentiles show the experience of slower users.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-028
Domain: Observability and Production Monitoring
Objective: 3.3
Select: 1
Q: Agent failures differ between runs and are hard to reproduce. What helps diagnose them?
A. Logging the final answer and latency of every run
B. Tracing of decision patterns across many runs
C. Raising effort so that each run behaves the same way
D. Replaying one failed run and reading its final message
Answer: B
Why: Full tracing shows why agents failed.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-029
Domain: Observability and Production Monitoring
Objective: 3.3
Select: 1
Q: Failures cluster in requests that use one particular tool. What is the next step?
A. Examine that cohort's traces and test the tool in isolation
B. Raise the retry count for every call to that tool
C. Move the agent to a larger model and compare the error rate
D. Remove the tool and route those requests to another one
Answer: A
Why: A cohort points to a component to isolate.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 3.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-030
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: A small prompt change causes large differences in agent behaviour. What does this imply for debugging?
A. Freeze all prompts, since any change is too risky to debug
B. Test only the changed prompt's first response, not full runs
C. Ship related changes together and compare overall results
D. Isolate one change at a time and test it against cases
Answer: D
Why: Agentic systems amplify small changes, so isolate them.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-031
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: The API rejects a request after the harness reorders content around tool results. What should be checked?
A. That a user text block comes before each tool result
B. That the system prompt is repeated after each tool result
C. That tool results immediately follow their tool use blocks
D. That each tool result carries the name of its tool
Answer: C
Why: Tool results must directly follow the tool use in the history.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-032
Domain: Advanced Debugging and Incident Response
Objective: 4.1
Select: 1
Q: Behaviour differs between two services that send "the same" conversation. What should be compared?
A. The exact messages, system prompt and parameters sent
B. The SDK language and version each service was built with
C. The token totals that each of the services reports
D. The response texts returned to each of the services
Answer: A
Why: The request content determines behaviour, so compare it exactly.
Source: https://platform.claude.com/docs/en/build-with-claude/working-with-messages, section "Multiple conversational turns"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-033
Domain: Advanced Debugging and Incident Response
Objective: 4.2
Select: 1
Q: An incident is causing wrong actions in production right now. What comes first?
A. Find the root cause before changing anything in production
B. Mitigate, for example by rolling back or disabling the action
C. Raise logging and keep observing until the pattern is clear
D. Fix the prompt and release it after the full evaluation suite
Answer: B
Why: Stop the harm first, then diagnose.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-034
Domain: Advanced Debugging and Incident Response
Objective: 4.2
Select: 2
Q: Which TWO actions belong to triage of an agent incident? (Choose two.)
A. Finish the root cause analysis before containing anything
B. Rewrite the failing component before restoring service
C. Judge the severity and who is affected
D. Contain the harm before the full diagnosis
E. Widen the agent's permissions so it can repair the damage
Answer: C, D
Why: Triage assesses impact and contains it.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-035
Domain: Advanced Debugging and Incident Response
Objective: 4.2
Select: 1
Q: The team cannot yet explain an incident but a recent change correlates with it. What is reasonable?
A. Ship a prompt change that counteracts its effect
B. Leave it in place until the root cause has been proven
C. Raise logging and wait for the pattern to repeat
D. Revert that change while the investigation continues
Answer: D
Why: Reverting a suspect change is a low-risk mitigation.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-036
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.1
Select: 1
Q: A release gate compares a new prompt with the old one. What should the gate use?
A. A fixed task set with success criteria and thresholds
B. A judge's verdict on which prompt sounds more natural
C. The new prompt's token count and latency against the old one
D. A side-by-side reading of a few outputs by the author
Answer: A
Why: Gates need measurable criteria and a stable suite.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Define your success criteria"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-037
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.1
Select: 1
Q: A team waits to build hundreds of cases before evaluating anything. What is advised?
A. Generate a large synthetic set and start with that alone
B. Collect a few hundred cases first so the scores are meaningful
C. Start now with a small sample of real cases
D. Rely on manual spot checks until the design has settled
Answer: C
Why: Early changes have large effects that small samples detect.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Effective evaluation of agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-038
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.1
Select: 2
Q: Which TWO properties make an automated grader practical at scale? (Choose two.)
A. Fast to run
B. Scores given without a rubric
C. Consistent results
D. Criteria adapted to each output
E. Human judgement on every case
Answer: A, C
Why: Code-based grading is the fastest, most reliable and most scalable; consistency is what reliability means here.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Grade your evaluations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-039
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.1
Select: 1
Q: The same cases are used to tune a prompt and to decide release. What is the risk?
A. The judge starts remembering the earlier answers it graded
B. The prompt overfits the cases and the score misleads
C. The score becomes noisier because the cases are reused
D. The suite gets slower as the prompt grows to fit the cases
Answer: B
Why: Keep a held-out set for decisions.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-040
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.2
Select: 1
Q: A judge model scores answers from the same model that produced them, using a vague rubric. What should change first?
A. Switch the judge to another model and keep the same rubric
B. Give the judge a detailed rubric and check it against humans
C. Ask the judge to score each answer three times and average
D. Ask the judge to report its confidence with each score
Answer: B
Why: Calibration needs a clear rubric and human comparison.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Tips for LLM-based grading"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-041
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.2
Select: 1
Q: The judge starts scoring higher after a model upgrade with no quality change. What is this and what should be done?
A. Judge drift; recheck it against the labelled human set
B. A rubric fault; loosen the criteria to match the new scores
C. Normal variance; average the old and new scores together
D. Real improvement; keep the threshold and record the new level
Answer: A
Why: Judges must be revalidated when they change.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-042
Domain: Evaluation Engineering and Quality Assurance
Objective: 5.3
Select: 1
Q: A thumbs-up rate rises while task completion falls. What should the team do?
A. Keep the change, since users are saying that they like it
B. Drop completion, which thumbs-up already reflects
C. Combine both into one score and ship if it rises
D. Treat completion as primary and study why they diverge
Answer: D
Why: Choose metrics that reflect the goal.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-043
Domain: Cost and Latency Optimization at Scale
Objective: 6.1
Select: 1
Q: Unit cost is dominated by a large shared instruction block. Which change is most effective?
A. Lower max_tokens to shorten every response
B. Count tokens before sending each request
C. Cache the shared prefix across requests
D. Send requests through the Batches API
Answer: C
Why: Caching discounts repeated input.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Explicit cache breakpoints"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-044
Domain: Cost and Latency Optimization at Scale
Objective: 6.1
Select: 1
Q: Nightly reports can wait hours. What lowers their cost by half?
A. Streaming the responses
B. Lowering max_tokens by half
C. Submitting them as message batches
D. Caching each night's unique data
Answer: C
Why: Batches cost half.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Pricing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-045
Domain: Cost and Latency Optimization at Scale
Objective: 6.1
Select: 1
Q: A cost model for a new agent feature uses only the price of one call. What is missing?
A. The list price of batch processing
B. The number of turns, tokens per turn, retries and cache use
C. The price of the next model tier up
D. The monthly spend cap of the organisation
Answer: B
Why: Agent cost is per task, across turns.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 6.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-046
Domain: Cost and Latency Optimization at Scale
Objective: 6.2
Select: 1
Q: Users complain that a chat feels slow to start, though total time is acceptable. Which metric and change apply?
A. Total generation time; lower max_tokens
B. Throughput; send requests in batches
C. Cache hit rate; cache the user's message
D. Time to first token; stream the response
Answer: D
Why: Streaming improves perceived start time.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency, section "How to measure latency"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-047
Domain: Cost and Latency Optimization at Scale
Objective: 6.2
Select: 1
Q: A latency-sensitive path does simple extraction at high effort. What should be tried?
A. Lower the effort and verify quality with evals
B. Lower max_tokens until the thinking is cut off
C. Send it through the Batches API to skip queues
D. Move to a larger model and keep the effort high
Answer: A
Why: Effort trades capability for speed.
Source: https://platform.claude.com/docs/en/build-with-claude/effort, section "How effort works"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-048
Domain: Runtime Guardrails and Production Security
Objective: 7.1
Select: 1
Q: A team relies on Bash sandboxing alone to stop a malicious repository from harming the machine. What is the problem?
A. The sandbox is not a security boundary against a hostile chooser
B. The sandbox blocks network access that legitimate builds need
C. The sandbox is disabled whenever a repository has its own settings
D. The sandbox covers file writes but lets commands read any file
Answer: A
Why: Stronger isolation is needed for hostile input.
Source: https://code.claude.com/docs/en/sandboxing, section "Bash sandboxing overview"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-049
Domain: Runtime Guardrails and Production Security
Objective: 7.1
Select: 1
Q: A destructive action must require a human in an otherwise automated agent. What enforces it?
A. A system prompt line requiring confirmation before destructive actions
B. A PostToolUse hook that asks a person to review the action
C. An auto approval mode that lets the model judge the risk itself
D. A hook or permission rule that asks or denies before it runs
Answer: D
Why: Gates must act before execution.
Source: https://code.claude.com/docs/en/hooks-guide, section "Structured JSON output"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-050
Domain: Runtime Guardrails and Production Security
Objective: 7.2
Select: 1
Q: Tool results from the web can carry instructions. Which structure is recommended?
A. Append it to the user's own message as one block of text
B. Place it in the system prompt, labelled as reference material
C. Keep untrusted content clearly separated from instructions
D. Summarise it and give the summary the weight of an instruction
Answer: C
Why: Separation reduces indirect injection.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Indirect prompt injection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-051
Domain: Runtime Guardrails and Production Security
Objective: 7.2
Select: 1
Q: Which defence most directly limits data exfiltration by a compromised agent?
A. A system prompt rule against sending data
B. Restrict the network destinations it can reach
C. A filter on the agent's final answer text
D. A log of every outbound tool call
Answer: B
Why: Egress control limits where data can go.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 7.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-052
Domain: Runtime Guardrails and Production Security
Objective: 7.2
Select: 1
Q: An MCP server receives a token issued for another service. What must it do?
A. Accept it if its signature verifies and it has not expired
B. Forward it to the upstream service, which will validate it
C. Reject it, since it was not issued for this server
D. Exchange it silently for the server's own admin token
Answer: C
Why: Audience validation prevents token misuse.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization, section "Token Handling"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-053
Domain: Runtime Guardrails and Production Security
Objective: 7.3
Select: 1
Q: A workload should call the API without a long-lived static key. What fits?
A. Workload identity federation with short-lived tokens
B. A personal key of the engineer who owns the workload
C. A long-lived key held in a secret manager and rotated yearly
D. An Admin API key shared by the workloads that need it
Answer: A
Why: Federation exchanges an identity for short-lived credentials.
Source: https://platform.claude.com/docs/en/manage-claude/workload-identity-federation
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-054
Domain: Runtime Guardrails and Production Security
Objective: 7.3
Select: 1
Q: An agent reads one table but holds database admin rights. What should change?
A. Keep admin rights and log every query it runs
B. Keep admin rights and add a prompt rule to only read
C. Keep admin rights and hide the other table names
D. Give it an identity with read access to that table only
Answer: D
Why: Least privilege bounds damage.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 7.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-055
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.1
Select: 1
Q: Several agents edit the same repository at once and overwrite each other. What isolates them?
A. A shared folder with a lock file
B. A separate git worktree for each agent
C. A commit after every single edit
D. A prompt asking them to take turns
Answer: B
Why: Worktrees isolate file edits.
Source: https://code.claude.com/docs/en/worktrees, section "Run parallel sessions with worktrees"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-056
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.1
Select: 1
Q: One agent in a fleet fails silently and its part is missing from the result. What should the orchestrator do?
A. Verify each agent's outcome and handle failures explicitly
B. Treat silence as success unless an error was raised
C. Retry the whole fleet from the start every time
D. Merge what exists and report the task as complete
Answer: A
Why: Fleet results must be checked.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161300/Claude_Certified_Developer-Professional_Exam_Guide.pdf, exam guide task statement 8.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-057
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.2
Select: 1
Q: Reviewers are flooded with style comments from an AI review. Where should the team tune what is flagged?
A. In the personal notes of a single reviewer
B. In the pull request title of each change
C. In the branch protection rules for main
D. In REVIEW.md and CLAUDE.md in the repository
Answer: D
Why: Guidance files tune review.
Source: https://code.claude.com/docs/en/code-review, section "Set up and use Code Review"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-058
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.3
Select: 1
Q: An agent is triggered by an event with nobody watching. How should it run?
A. As a scheduled chat that a person reads each morning
B. Non-interactively, with limits and permitted tools set
C. As an interactive session left open in a terminal
D. Headless, with all permission checks bypassed
Answer: B
Why: Unattended runs need headless mode with bounds.
Source: https://code.claude.com/docs/en/headless, section "Run Claude Code programmatically"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-059
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.3
Select: 1
Q: A repository wants Claude to act when mentioned in a pull request comment. What provides this?
A. A PostToolUse hook in project settings
B. An MCP prompt installed by each reviewer
C. The Claude Code GitHub Action in a workflow
D. A CLAUDE.md file with no workflow
Answer: C
Why: The action is event-driven.
Source: https://code.claude.com/docs/en/github-actions, section "Claude Code GitHub Actions"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVP-S-060
Domain: Agent Fleet Operations for Software Delivery
Objective: 8.4
Select: 1
Q: Leadership wants adoption and cost telemetry across all developers' Claude Code. How is it configured centrally?
A. Collect transcripts from developers' machines each week
B. Set OpenTelemetry export through managed settings
C. Commit the exporter variables to each project's settings
D. Ask each developer to set the exporter in user settings
Answer: B
Why: Managed settings configure telemetry for everyone.
Source: https://code.claude.com/docs/en/monitoring-usage, section "Administrator configuration"
Support: direct
Checked: 2026-12-26
Status: ai-checked
