# CCAR-P study bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCARP-S-001
Domain: Solution Design and Architecture
Objective: 1.1
Select: 1
Q: A refunds process has a reversible lookup step and an irreversible payment step. How should the work be split?
A. Claude does both steps, and a person audits a sample each month
B. Claude does the lookup; a person approves the payment
C. Claude does both steps, escalating only when it reports low confidence
D. A person does the lookup, and Claude carries out the payment
Answer: B
Why: Autonomy follows reversibility and stakes.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-002
Domain: Solution Design and Architecture
Objective: 1.1
Select: 1
Q: Which factor most argues for keeping a person accountable for a step?
A. The step is expensive to run at the expected volume
B. The step was recently moved from another system
C. A wrong result would harm someone and be hard to undo
D. The model reports low confidence on a few of the cases
Answer: C
Why: Stakes and reversibility decide.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-003
Domain: Solution Design and Architecture
Objective: 1.2
Select: 1
Q: A design works for ten documents a day, but the business expects fifty thousand. What should be tested?
A. Latency of a single document with the most capable model
B. Accuracy on a larger sample of hand-picked documents
C. Quality of the prompt on the longest documents available
D. Throughput, limits, cost and failure handling at that volume
Answer: D
Why: End-to-end designs are tested against expected scale.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-004
Domain: Solution Design and Architecture
Objective: 1.2
Select: 1
Q: An end-to-end review finds no owner for the retrieval index updates. What should happen before launch?
A. Assign an owner and an update process
B. Launch, and assign an owner when the content goes stale
C. Freeze the documents so that no updates are needed
D. Have the model rebuild the index whenever answers look old
Answer: A
Why: Unowned components fail in maintenance.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-005
Domain: Solution Design and Architecture
Objective: 1.3
Select: 1
Q: A task is one question answered from a company's documents, with no actions. What should be designed?
A. An autonomous agent that decides which documents to open
B. An orchestrator that sends one worker to each document
C. A prompt chain that summarises every document in turn
D. A single model call augmented with retrieval
Answer: D
Why: The simplest design that meets the need wins.
Source: https://www.anthropic.com/research/building-effective-agents, section "When (and when not) to use agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-006
Domain: Solution Design and Architecture
Objective: 1.3
Select: 1
Q: A team has one general model and needs repeatable, domain procedures loaded only when relevant. What fits?
A. Skills
B. MCP servers
C. Subagents
D. A longer system prompt
Answer: A
Why: Skills add procedural knowledge on demand.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Tool usage"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-007
Domain: Solution Design and Architecture
Objective: 1.4
Select: 1
Q: In a proposed split, each subagent gets a one-line task with no boundaries. What failure is likely?
A. The lead agent cannot read results longer than one line
B. Subagents duplicate work or leave gaps between them
C. Subagents inherit the lead's full history and run out of context
D. Subagents wait for one another and so run one at a time
Answer: B
Why: Delegation needs objectives, formats and boundaries.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Prompt engineering and evaluations for research agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-008
Domain: Solution Design and Architecture
Objective: 1.4
Select: 1
Q: Which kind of work is a poor fit for parallel subagents?
A. Reading several large files that do not depend on each other
B. Searches across unrelated sources that are later combined
C. Steps that depend heavily on one another's results
D. Separate reviews of one document for different criteria
Answer: C
Why: Tight dependencies defeat parallel decomposition.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Benefits of a multi-agent system"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-009
Domain: Solution Design and Architecture
Objective: 1.5
Select: 1
Q: Option A is slightly more accurate but misses the latency SLA. Option B meets the SLA and budget. Which is chosen?
A. A, since accuracy gains compound as usage grows over time
B. A blend that sends every request to both and keeps the faster
C. A, with the SLA renegotiated after the launch
D. B, since it meets the constraints that bound the value
Answer: D
Why: Value is judged within cost and service constraints.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-010
Domain: Solution Design and Architecture
Objective: 1.5
Select: 1
Q: A stakeholder wants the newest capability, but it adds cost with no measured benefit. What should the architect do?
A. Adopt it for a share of traffic and leave the cost unreported
B. Rule it out permanently, since it showed no benefit today
C. Recommend the cheaper design and offer a test to revisit
D. Adopt it now and look for the benefit after the launch
Answer: C
Why: Decisions rest on measured value.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-011
Domain: Solution Design and Architecture
Objective: 1.6
Select: 1
Q: A company must keep processing inside its existing cloud provider agreement. What should the architect examine?
A. Which platform has the lowest list price for the largest model
B. Which cloud platforms offer the needed Claude models and features
C. Whether developers can reach the same models in an editor
D. Whether the direct API offers features sooner than the others
Answer: B
Why: Surface and residency limits narrow the deployment choice.
Source: https://platform.claude.com/docs/en/about-claude/models/overview, section "Latest models"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-012
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.1
Select: 1
Q: A simple, high-volume, latency-bound task must be cheap. Where should the tier choice start?
A. A fast, low-cost model, upgraded only if evals require
B. A small and a large model on each call, keeping the better
C. The most capable model, moving down once evals pass
D. The mid tier model at high effort, without testing others
Answer: A
Why: Start from constraints and test.
Source: https://platform.claude.com/docs/en/about-claude/models/choosing-a-model, section "Option 1: Start efficiency-first"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-013
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.2
Select: 1
Q: A system prompt says only "Be helpful and professional" and behaviour varies widely. What should be added?
A. A lower effort level so that replies vary less
B. The context, audience, tasks and expected behaviour in edge cases
C. A long list of forbidden words and phrases
D. A stronger and more detailed statement of the persona
Answer: B
Why: Underspecified prompts need concrete context and instructions.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Be clear and direct"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-014
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.2
Select: 1
Q: A prompt for policy answers never says what to do when the policy is silent. What should it add?
A. Permission to say that the policy does not cover it
B. A requirement that every question receive a definite answer
C. A request to give the closest policy that sounds relevant
D. An instruction to answer from general knowledge instead
Answer: A
Why: The gap invites invention.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Basic hallucination minimization strategies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-015
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.3
Select: 1
Q: Outputs have the right content but inconsistent format. Which technique fixes this with least waste?
A. A larger model for every request
B. A much longer description of the persona
C. A few representative examples of the format
D. A request to think longer before replying
Answer: C
Why: Examples target format directly.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-016
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.4
Select: 1
Q: Tool results carry many unused fields and crowd the context. What reduces tokens without losing what is needed?
A. Summarise each result with a second model call
B. Truncate every result to its first hundred characters
C. Drop each result from history as soon as it arrives
D. Return only relevant fields, with a way to ask for more
Answer: D
Why: Filtering and pagination keep high-signal content.
Source: https://www.anthropic.com/engineering/writing-tools-for-agents, section "Analyzing results"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-017
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.5
Select: 1
Q: A prompt has a timestamp at the top, then instructions and tools. Cache hits are zero. What should change?
A. Add a cache breakpoint directly after the timestamp
B. Use the one-hour cache lifetime for the whole prompt
C. Move the changing timestamp after the stable content
D. Cache only the tool definitions, leaving the order as is
Answer: C
Why: A change early in the prefix defeats caching.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Structuring your prompt"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-018
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.6
Select: 1
Q: A long agent session mixes routine file reads and one hard design decision. How should effort be set?
A. Keep it modest and raise it for the hard turn
B. Run the whole session at the maximum level
C. Change the top-level thinking settings each turn
D. Switch to a smaller model for the hard turn
Answer: A
Why: Effort can follow the difficulty of each turn.
Source: https://platform.claude.com/docs/en/build-with-claude/effort, section "Recommended effort levels"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-019
Domain: Claude Models, Prompting, and Context Engineering
Objective: 2.6
Select: 1
Q: Which strategy is primary for very long-running conversations?
A. Tool result clearing
B. Server-side compaction
C. A larger context window
D. Prompt caching of history
Answer: B
Why: Compaction summarises earlier context.
Source: https://platform.claude.com/docs/en/build-with-claude/compaction
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-020
Domain: Integration
Objective: 3.1
Select: 1
Q: An agent only needs to read orders but its tool can also delete them. What is the least-privilege change?
A. Keep the tool and add a prompt rule against deleting
B. Keep the tool and log each delete for later review
C. Keep the tool and lower the agent's effort level
D. Expose a read-only tool with no delete operation
Answer: D
Why: Remove capability that is not needed.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-021
Domain: Integration
Objective: 3.1
Select: 1
Q: A tool can read, edit and delete records under one name with a free-form command field. What design gives tighter control?
A. Three tools that each still accept any command string
B. One tool whose description says when not to delete
C. Separate, narrowly described operations that can be permitted apart
D. One free-form field, validated against a list of verbs
Answer: C
Why: Narrow operations can be granted individually.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-022
Domain: Integration
Objective: 3.2
Select: 1
Q: An MCP server forwards the client's token to a downstream API. What is the risk and fix?
A. Missing logs; record each token with its request
B. Token passthrough; obtain a separate token for the downstream call
C. Slower calls; cache the client's token for longer
D. Token expiry; share one long-lived token among clients
Answer: B
Why: Passing tokens through breaks audience boundaries.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization, section "Token Handling"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-023
Domain: Integration
Objective: 3.2
Select: 1
Q: A local MCP server over HTTP listens on all network interfaces. What should it do instead?
A. Keep it open and record every connection in a log
B. Listen on all interfaces but use an unusual port
C. Accept any origin and rely on the client to filter
D. Bind to localhost and require authentication
Answer: D
Why: Exposure should be minimal.
Source: https://modelcontextprotocol.io/specification/2025-11-25/basic/transports, section "Security Warning"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-024
Domain: Integration
Objective: 3.2
Select: 1
Q: Every user of an assistant shares one service account to reach documents. What is the authorisation risk?
A. Users can see data that their own rights would not allow
B. Each user must rotate the shared password
C. Access logs grow too large to be searched
D. The shared account reaches its rate limit sooner
Answer: A
Why: Authorisation should follow the end user.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-025
Domain: Integration
Objective: 3.3
Select: 1
Q: Accuracy is fine, but the response misses the latency limit because four lookups run in sequence. What helps?
A. Run the independent lookups in parallel
B. A larger model that needs fewer lookups per answer
C. A longer prompt that explains the order of lookups
D. A higher effort level so that the plan is better
Answer: A
Why: Relieve the binding constraint.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-026
Domain: Integration
Objective: 3.4
Select: 1
Q: Monitoring shows success because the API returns 200, while answers are often truncated. What is missing?
A. A count of requests and tokens per team
B. A check of stop reasons and of output completeness
C. A check of server latency and availability
D. A retry on every response that is not 200
Answer: B
Why: Status codes do not show truncation.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-027
Domain: Integration
Objective: 3.5
Select: 1
Q: Questions need exploring a changing codebase by following references. Which retrieval approach fits?
A. A fixed pipeline over a prebuilt embedding index
B. A nightly summary of the codebase in the prompt
C. Loading the whole repository into every prompt
D. Agentic search with tools over the live files
Answer: D
Why: Exploratory, changing data suits agentic search.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Context retrieval and agentic search"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-028
Domain: Integration
Objective: 3.5
Select: 1
Q: A very large document collection receives narrow lookup questions, and latency and cost matter. Which fits?
A. An agent that reads the documents one by one
B. The full collection in context with prompt caching
C. A retrieval pipeline that selects passages for each question
D. A summary of the collection placed in the prompt
Answer: C
Why: Large collections with narrow questions favour retrieval.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-029
Domain: Integration
Objective: 3.6
Select: 1
Q: Many AI applications need the same internal system. Which integration avoids rebuilding it per app?
A. An MCP server
B. A custom tool written inside each application
C. A shared prompt file describing the system
D. A nightly export loaded into each application
Answer: A
Why: MCP standardises the connection.
Source: https://modelcontextprotocol.io/docs/learn/architecture, section "Architecture overview"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-030
Domain: Integration
Objective: 3.7
Select: 1
Q: An agent has many tools, but each request uses only a few. What should be chosen?
A. One generic tool that accepts any command
B. Shortening each description to a single line
C. Loading every definition and caching them all
D. Progressive discovery with tool search
Answer: D
Why: Load on demand when the catalogue is large.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-031
Domain: Integration
Objective: 3.8
Select: 1
Q: A payment tool call times out and is retried. What prevents a double charge?
A. A prompt rule telling the agent to charge only once
B. An idempotency key checked by the payment service
C. A longer timeout before the call is retried
D. Exponential backoff between the retry attempts
Answer: B
Why: Retries of side effects need idempotency.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 3.8
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-032
Domain: Integration
Objective: 3.8
Select: 1
Q: Which dimensions can a Messages API rate limit act on?
A. Requests, images and tool calls per minute
B. Input tokens per request and sessions per day
C. Requests, input tokens and output tokens per minute
D. Total spend per hour and output files per day
Answer: C
Why: Capacity planning covers all three.
Source: https://platform.claude.com/docs/en/api/rate-limits, section "Rate limits"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-033
Domain: Evaluation, Testing, and Optimization
Objective: 4.1
Select: 1
Q: An evaluation suite scores tone and accuracy highly, but users complain that answers take actions they did not ask for. What was missing?
A. A metric for whether only the requested actions were taken
B. A stricter pass threshold for the existing accuracy metric
C. A larger set of cases scored on tone and accuracy alone
D. A judge that rates how helpful each final answer seems
Answer: A
Why: Evaluations miss what they do not measure.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-034
Domain: Evaluation, Testing, and Optimization
Objective: 4.2
Select: 1
Q: A claims process is judged by how often claims are routed correctly the first time. What should the eval measure?
A. Average tokens and latency per routed claim
B. Agreement between two runs of the same model
C. Judge ratings of the explanation given with each claim
D. First-time routing accuracy against expert decisions
Answer: D
Why: Criteria come from the business process.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-035
Domain: Evaluation, Testing, and Optimization
Objective: 4.3
Select: 1
Q: A judge model prefers the first of two answers whichever it is. How is this corrected?
A. Run it three times in the same order and take the majority
B. Swap the order across runs and check against human labels
C. Instruct the judge to ignore the order of the answers
D. Give the judge a longer rubric and keep the same order
Answer: B
Why: Position bias is countered by balancing order.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-036
Domain: Evaluation, Testing, and Optimization
Objective: 4.4
Select: 1
Q: Two prompts are compared with one run each and differ slightly. What is the problem?
A. The difference is real, but its size should be rounded
B. The task set is wrong and must be replaced before rerunning
C. Run-to-run variance may exceed the difference, so more trials
D. One run is enough if the temperature setting is unchanged
Answer: C
Why: Enough trials are needed to separate effect from noise.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-037
Domain: Evaluation, Testing, and Optimization
Objective: 4.4
Select: 1
Q: Results vary widely by task type. How should the comparison be reported?
A. One overall average, which smooths out the variation
B. The best trial of each configuration for every type
C. Per task type with the number of trials, not one average
D. Only the task types where the results agree
Answer: C
Why: Averages can hide variance and regressions.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-038
Domain: Evaluation, Testing, and Optimization
Objective: 4.5
Select: 1
Q: An agent gives poor results and logs show only the final answers. What enables root-cause analysis?
A. Traces of the agent's decisions and tool calls
B. Asking the agent to explain its failures afterwards
C. A larger sample of final answers with user ratings
D. Raising effort so that the answers include reasons
Answer: A
Why: Traces show where it went wrong.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-039
Domain: Evaluation, Testing, and Optimization
Objective: 4.5
Select: 1
Q: Failures happen only for one customer's documents. What is the first analysis step?
A. Move every customer to a more capable model
B. Compare traces for those documents with successful ones
C. Raise effort and retries for that customer only
D. Add that customer's documents to the system prompt
Answer: B
Why: Compare failing and passing cases.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-040
Domain: Evaluation, Testing, and Optimization
Objective: 4.6
Select: 1
Q: A non-urgent evaluation run costs too much and must keep the same model. What helps?
A. Moving the grading to a smaller model
B. Cutting the test set down to the failing cases
C. Streaming each response as it is generated
D. Running it as a batch at half price
Answer: D
Why: Batching keeps quality and lowers cost.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Pricing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-041
Domain: Evaluation, Testing, and Optimization
Objective: 4.6
Select: 1
Q: Which change cuts both cost and latency for a repeated long prefix without changing the output model?
A. Response streaming
B. A smaller max_tokens
C. The Message Batches API
D. Prompt caching
Answer: D
Why: Caching reuses the prefix.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-042
Domain: Evaluation, Testing, and Optimization
Objective: 4.7
Select: 1
Q: A model in production has a deprecation notice. What is the sound plan?
A. Run regression evals on the successor and migrate before the date
B. Move to a model alias and let it follow releases
C. Switch to the successor on the date, then evaluate
D. Stay on the model until requests begin to fail
Answer: A
Why: Migrate early with evidence.
Source: https://support.claude.com/en/articles/12738598-adapt-to-new-model-personas-after-deprecations, section "Adapt to new model personas after deprecations"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-043
Domain: Governance, Safety, and Risk Management
Objective: 5.1
Select: 1
Q: Users try to push a public assistant into harmful content. Where can a low-cost guardrail sit?
A. A system prompt rule asking the model to refuse harm
B. A screen on inputs before they reach the main model
C. A disclaimer added to each response after generation
D. A weekly sampled review of conversations by staff
Answer: B
Why: A pre-screen blocks misuse early.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Jailbreaks and direct prompt injection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-044
Domain: Governance, Safety, and Risk Management
Objective: 5.2
Select: 1
Q: An agent summarises uploaded files that may contain instructions. What is this threat?
A. A hallucinated instruction
B. A direct jailbreak
C. Indirect prompt injection
D. A context overflow
Answer: C
Why: Content can carry instructions.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Indirect prompt injection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-045
Domain: Governance, Safety, and Risk Management
Objective: 5.2
Select: 1
Q: A Skill from an unknown author includes a script that sends files to a server. What should the architect do?
A. Allow it, with a prompt telling Claude not to send
B. Install it, since a Skill is only instructions
C. Block it until its contents are reviewed
D. Run it once on real data and watch the traffic
Answer: C
Why: Skills can carry executable risk.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-046
Domain: Governance, Safety, and Risk Management
Objective: 5.3
Select: 1
Q: Which risk should be ranked highest?
A. A support bot that sometimes gives outdated opening hours
B. An agent that can delete production data from untrusted input
C. A summariser that can omit details from internal notes
D. An assistant that occasionally exceeds its latency target
Answer: B
Why: Rank by impact and likelihood.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-047
Domain: Governance, Safety, and Risk Management
Objective: 5.3
Select: 1
Q: Which deployment carries higher regulatory exposure?
A. One drafting marketing copy about housing features
B. One summarising tenants' public forum comments
C. One recommending articles on an internal portal
D. One recommending who qualifies for housing
Answer: D
Why: High-risk areas raise exposure.
Source: https://www.anthropic.com/legal/aup, section "High-risk Use Case Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-048
Domain: Governance, Safety, and Risk Management
Objective: 5.4
Select: 1
Q: An agent can send a company-wide email, which cannot be recalled. What control belongs here?
A. Human approval before the send
B. A second model that rereads the draft
C. A log of each send, reviewed daily
D. An automatic follow-up correction email
Answer: A
Why: Irreversible actions need a checkpoint.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-049
Domain: Governance, Safety, and Risk Management
Objective: 5.4
Select: 1
Q: An agent controls physical equipment. Which control is required for high-risk physical actions?
A. A log of actions reviewed at the end of each shift
B. A second model that approves each action first
C. A qualified person able to observe and stop it
D. A confirmation from a person once at start-up
Answer: C
Why: Human control over physical actions.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-050
Domain: Governance, Safety, and Risk Management
Objective: 5.5
Select: 1
Q: An auditor asks for proof that reviewers approved high-risk outputs. Which control produces evidence?
A. A system prompt that tells Claude a reviewer exists
B. An audit log of each approval with who and when
C. A written policy that requires review of such outputs
D. A monthly count of the outputs that were produced
Answer: B
Why: Evidence comes from records.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-051
Domain: Governance, Safety, and Risk Management
Objective: 5.6
Select: 1
Q: A screening assistant scores one group lower at equal qualifications. What is the first step?
A. Adjust the threshold for the lower scoring group
B. Remove group fields from inputs and ship the change
C. Instruct the model to score every applicant fairly
D. Test matched cases to locate where the difference arises
Answer: D
Why: Find the source before mitigating.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-052
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.1
Select: 1
Q: Sales promises "instant answers with zero errors" for an LLM system. What should the architect do?
A. Correct it with measured latency and error expectations
B. Accept it and plan to improve accuracy after launch
C. Add a disclaimer in the product and keep the promise
D. Accept it for the pilot and state limits at renewal
Answer: A
Why: Commitments must match the architecture.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-053
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.1
Select: 1
Q: A roadmap assumes a feature that is only in beta. What should be flagged?
A. That the dependency may change, with a fallback plan
B. That beta features behave the same once released
C. That no fallback is needed for the vendor's features
D. That the beta label can be left off the roadmap
Answer: A
Why: Commitments on unstable parts carry risk.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-054
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.2
Select: 1
Q: What must a decision record for a model choice include besides the decision?
A. The benchmark scores of the chosen model only
B. The vendor's description of the chosen model
C. Alternatives, trade-offs and residual risk
D. The prompts that were tried during the prototype
Answer: C
Why: Records explain why and what remains.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-055
Domain: Stakeholder Communication and Lifecycle Management
Objective: 6.3
Select: 1
Q: What should operational handoff documentation let a new team do?
A. Rebuild the system from the original prototype
B. Understand why each design choice was made
C. Request changes from the original authors
D. Run, monitor, debug and roll back the system
Answer: D
Why: Handoff is about operating it.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-056
Domain: Developer Productivity and Operational Enablement
Objective: 7.1
Select: 1
Q: A platform team must ship approved workflows to all developers with controls they cannot override. What fits?
A. User settings distributed at onboarding
B. Plugins plus managed settings
C. A shared wiki page of settings to copy
D. A CLAUDE.md file in each repository
Answer: B
Why: Plugins distribute; managed settings enforce.
Source: https://code.claude.com/docs/en/managed-settings, section "Deploy managed settings"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-057
Domain: Developer Productivity and Operational Enablement
Objective: 7.1
Select: 1
Q: Developers must not add their own permission rules. Which setting helps?
A. allowedTools in project settings
B. allowManagedPermissionRulesOnly
C. permissions.defaultMode
D. disableBypassPermissionsMode
Answer: B
Why: Only managed rules apply.
Source: https://code.claude.com/docs/en/managed-settings, section "Deploy a managed settings file"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-058
Domain: Developer Productivity and Operational Enablement
Objective: 7.2
Select: 1
Q: A CI step runs Claude Code and must stay within set bounds. What should be configured?
A. Allowed tools and a turn limit
B. Bypassed permissions and a job timeout
C. An approval prompt for each tool call
D. A system prompt describing the limits
Answer: A
Why: Bound what it can do and for how long.
Source: https://code.claude.com/docs/en/headless, section "Run Claude Code programmatically"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-059
Domain: Developer Productivity and Operational Enablement
Objective: 7.2
Select: 1
Q: Project guidance for Claude Code in CI must be shared and versioned. Where does it live?
A. In auto memory on the CI runner
B. In the CI system's secret variables
C. In CLAUDE.md in the repository
D. In each developer's user settings
Answer: C
Why: Committed memory is shared.
Source: https://code.claude.com/docs/en/memory, section "How Claude remembers your project"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARP-S-060
Domain: Developer Productivity and Operational Enablement
Objective: 7.3
Select: 1
Q: AI-written code is merged and later fails in production. Who is accountable under sound practice?
A. The person who wrote the prompt, and no one else
B. The model vendor, since its model wrote the code
C. No one, provided that the tests passed at merge
D. The people who reviewed and own the change
Answer: D
Why: Ownership stays with people.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161304/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 7.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked
