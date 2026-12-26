# CCDV-F reserved bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCDVF-R-001
Domain: Agents and Workflows
Objective: 1.1
Select: 1
Q: A coding task needs changes to an unknown number of files, and which files depends on what is found. Which pattern fits?
A. A prompt chain with a code check between each of its fixed steps
B. An orchestrator that breaks the task down and delegates to workers
C. Parallelisation that sends each file in the repository to its own call
D. An evaluator-optimizer loop that revises one draft until it is approved
Answer: B
Why: Orchestrator-workers decides subtasks at run time. Chains, routing and voting assume the shape is known.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Orchestrator-workers"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-002
Domain: Agents and Workflows
Objective: 1.1
Select: 1
Q: Support questions fall into refunds, technical faults and general enquiries, and tuning the prompt for one keeps harming the others. Which pattern addresses this?
A. Routing each input to a specialised follow-up
B. A prompt chain that applies the three specialised prompts in sequence
C. Parallel calls to all three prompts, keeping whichever reply is longest
D. One longer prompt that holds worked examples of all three categories
Answer: A
Why: Routing separates concerns. Chaining or voting still mixes them and an evaluator does not specialise prompts.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Routing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-003
Domain: Agents and Workflows
Objective: 1.1
Select: 1
Q: When is an evaluator-optimizer loop a good fit?
A. When the first draft is usually right and latency matters more than polish
B. When inputs fall into distinct categories that each need their own prompt
C. When there are clear criteria and iteration measurably improves results
D. When the subtasks cannot be known before the input has been seen
Answer: C
Why: The loop needs criteria to judge against and gains from revision.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Evaluator-optimizer"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-004
Domain: Agents and Workflows
Objective: 1.1
Select: 1
Q: A team wants Anthropic to run the agent loop and a sandbox for long asynchronous tasks, without hosting their own harness. Which option fits?
A. The Agent SDK running in containers that the team deploys and scales
B. Message batches, with one request for each step of each long task
C. The Messages API with server tools, with the loop kept in the team's service
D. Claude Managed Agents
Answer: D
Why: Managed Agents is the hosted runtime. A self-written loop must be hosted, batches do not run an agent with a sandbox and CLAUDE.md is instructions.
Source: https://platform.claude.com/docs/en/managed-agents/overview
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-005
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: A PreToolUse callback crashes because of a bug, and no failure option is configured. What happens to the guarded action?
A. The callback is retried, and the call waits until it succeeds
B. It goes ahead, so a guard must be set to block when it fails
C. The run ends with an error result before the tool can be called
D. The call is denied, because a guard that cannot decide fails closed
Answer: B
Why: By default a failed callback does not stop the action; the block-on-failure option changes that.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Block the action when a callback fails"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-006
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: A hook must change the file path a Write call uses, sending it into a sandbox folder. What does the callback return?
A. A deny decision whose reason asks Claude to write to the sandbox instead
B. A system message that states the sandbox path the model should use
C. An updated input, with a permission decision allowing it
D. A PostToolUse instruction that moves the file after it has been written
Answer: C
Why: updatedInput rewrites the arguments. A message informs the user but changes nothing.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Modify tool input"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-007
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: Claude requests several read-only tool calls and one call that edits files in the same turn. How can the SDK run them?
A. The edit runs first, so that the reads see the newest file contents
B. All calls run concurrently, with the edit applied to a copy of the file
C. All calls run one at a time, in the order in which Claude listed them
D. Read-only calls may run concurrently, while state changes run in order
Answer: D
Why: Concurrency applies to read-only tools; tools that modify state are sequential.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Parallel tool execution"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-008
Domain: Agents and Workflows
Objective: 1.3
Select: 2
Q: Which TWO benefits do subagents offer? (Choose two.)
A. Each one starts with the parent's full history, so no briefing is needed
B. They can ask the user for clarification in the middle of their task
C. Independent analyses can run in parallel
D. Intermediate tool output stays out of the main context
E. Their token usage does not count toward the budget of the session
Answer: C, D
Why: Isolation and parallelism are the documented benefits. They start fresh, still consume tokens and can be wrong.
Source: https://code.claude.com/docs/en/agent-sdk/subagents, section "Subagents in the SDK"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-009
Domain: Agents and Workflows
Objective: 1.3
Select: 1
Q: An agent runs without limits on an open-ended prompt such as "improve this codebase" and keeps going. Which control bounds the number of rounds?
A. A maximum number of turns
B. A maximum thinking budget for each turn
C. A matcher that limits which tools hooks see
D. A permission mode that accepts edits
Answer: A
Why: max turns limits the rounds of tool use. The other settings change behaviour, not the count.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Turns and messages"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-010
Domain: Agents and Workflows
Objective: 1.3
Select: 1
Q: A team wants a record every time a subagent finishes its work. Which hook fits?
A. SubagentStop
B. SessionEnd
C. Stop
D. PostToolUse
Answer: A
Why: SubagentStop fires on completion. The others fire on tool use, prompts and compaction.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Track subagent activity"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-011
Domain: Applications and Integration
Objective: 2.1
Select: 2
Q: An application reads images sent by users. Which TWO source types can an image block use? (Choose two.)
A. A cloud storage bucket reference
B. A local file path on the user's machine
C. A data URL placed in a text block
D. url
E. base64
Answer: D, E
Why: The documented sources are base64, url and file.
Source: https://platform.claude.com/docs/en/build-with-claude/working-with-messages, section "Vision"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-012
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: A service needs very long outputs but has no use for partial text. Which approach avoids HTTP timeouts with the least code?
A. Handle every stream event in your own code and join the text deltas
B. Stream through the SDK and take the final message it assembles
C. Send a non-streaming request and raise the client timeout to an hour
D. Ask for the output in several turns, each continuing the previous one
Answer: B
Why: The SDK can stream underneath and return one Message. A large non-streaming request risks dropped connections.
Source: https://platform.claude.com/docs/en/build-with-claude/streaming, section "Get the final message without handling events"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-013
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: Code parses a JSON output response and sometimes fails on replies that were cut off or refused. What should it check first?
A. Whether the schema marks every property as required
B. Whether the request used strict tool use as well
C. The stop reason of the response
D. Whether the parser accepts a trailing comma
Answer: C
Why: A refusal or token limit can leave output that does not match the schema.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "Considerations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-014
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: Every request repeats the same long instructions and examples before a short user question. How should the prompt be ordered for caching?
A. Put a cache breakpoint on the user question, at the end of every request
B. Put the user question first, so the model reads it before the background
C. Start with the date and user name, then the instructions and the examples
D. Put the static content first and the changing content after it
Answer: D
Why: Caching works on a prefix, so anything that changes early breaks reuse.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Structuring your prompt"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-015
Domain: Applications and Integration
Objective: 2.2
Select: 1
Q: An organisation must enforce a setting that no developer can override. Where should it be set?
A. In the shared project settings, with the file protected by code review
B. In a user settings file that the company copies to every new laptop
C. As command-line flags in a wrapper script that developers are told to use
D. In managed settings
Answer: D
Why: Managed settings rank highest in precedence.
Source: https://code.claude.com/docs/en/settings, section "Settings precedence"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-016
Domain: Applications and Integration
Objective: 2.2
Select: 1
Q: An application returns tool results together with a short follow-up question in one user message. How must the content be ordered?
A. The question first, so that Claude reads it before the tool results
B. Tool result blocks first, with the text after them
C. Either order, because each block is identified by its type field
D. The question inside one of the tool result blocks, ahead of its data
Answer: B
Why: Text before tool results is rejected.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling results from client tools"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-017
Domain: Applications and Integration
Objective: 2.3
Select: 1
Q: An administrator needs to limit which models developers can select in Claude Code. Which setting does this?
A. availableModels in managed settings
B. The model setting in the project's shared settings file
C. An effort cap applied to every session in managed settings
D. A list of approved models written into the managed CLAUDE.md
Answer: A
Why: The allowlist is enforced from managed settings. The model setting alone is only an initial choice.
Source: https://code.claude.com/docs/en/model-config, section "Restrict model selection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-018
Domain: Applications and Integration
Objective: 2.3
Select: 1
Q: A team sets the model in settings and finds that users can still switch to another one. What explains this?
A. Users can edit managed settings unless the file is made read-only
B. The setting applies to subagents, not to the main conversation
C. The model setting is a starting selection, not enforcement
D. Project settings outrank it only after the workspace has been trusted
Answer: C
Why: Enforcement needs an allowlist, not the model setting.
Source: https://code.claude.com/docs/en/model-config, section "Control the model users run on"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-019
Domain: Applications and Integration
Objective: 2.4
Select: 1
Q: Support asks for a way to identify one failed API call. What should the application log?
A. The message ID of the last successful response before the failure
B. The request ID returned with the response
C. The API key prefix and the time at which the call was made
D. The full request body, including everything the end user typed
Answer: B
Why: The request ID identifies the call. Keys must not be logged.
Source: https://platform.claude.com/docs/en/api/errors, section "Request ID"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-020
Domain: Applications and Integration
Objective: 2.4
Select: 1
Q: An upload fails with 413 request_too_large. What is the right reading?
A. The prompt exceeds the context window of the chosen model
B. The account has sent too many tokens within the current minute
C. The request body exceeds the size limit and must be made smaller
D. The requested max_tokens is above what the model can produce
Answer: C
Why: 413 concerns size. Retrying unchanged fails again.
Source: https://platform.claude.com/docs/en/api/errors, section "Request size limits"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-021
Domain: Applications and Integration
Objective: 2.4
Select: 1
Q: A streaming client treats every stream that opened with HTTP 200 as successful and sometimes shows partial answers as complete. What is missing?
A. Handling of error events that arrive inside the stream
B. A check that the response header reports a finished status
C. A longer client timeout, so that the stream is never cut short
D. A retry that reopens the stream whenever a ping event arrives
Answer: A
Why: Errors can arrive after the stream has started, so events must be handled.
Source: https://platform.claude.com/docs/en/build-with-claude/streaming, section "Error events"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-022
Domain: Applications and Integration
Objective: 2.4
Select: 1
Q: Which errors should a client treat as the service being temporarily overloaded, worth retrying later?
A. 429 caused by reaching the spend cap
B. 404 not_found_error
C. 500 api_error only when it repeats
D. 529 overloaded_error
Answer: D
Why: 529 is transient. The others require changing the request or credentials.
Source: https://platform.claude.com/docs/en/api/errors, section "HTTP errors"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-023
Domain: Claude Code
Objective: 3.1
Select: 1
Q: A settings file has a deny rule for a command and an allow rule that also matches it. What happens?
A. The rule written later in the settings file overrides the earlier one
B. Claude Code asks, because conflicting rules fall back to a prompt
C. The command is denied, since deny is evaluated first
D. The command runs, because the more specific of the two rules wins
Answer: C
Why: Order, not specificity, decides.
Source: https://code.claude.com/docs/en/permissions, section "Manage permissions"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-024
Domain: Claude Code
Objective: 3.1
Select: 1
Q: A developer wants to try another approach from the current conversation while keeping the original to return to. What should they use?
A. Compact the session, then continue with the new approach
B. Fork the session
C. Continue the most recent session in the same working directory
D. Resume the same session and tell Claude to ignore the last approach
Answer: B
Why: Forking copies history into a new session and leaves the original unchanged.
Source: https://code.claude.com/docs/en/agent-sdk/sessions, section "Continue, resume, and fork"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-025
Domain: Claude Code
Objective: 3.1
Select: 1
Q: Before a risky migration, a developer wants Claude Code to explore and propose changes without starting the work. Which mode fits?
A. Manual mode
B. Accept-edits mode
C. Auto mode
D. Plan mode
Answer: D
Why: Plan mode proposes first. The other modes let edits proceed.
Source: https://code.claude.com/docs/en/permission-modes, section "Analyze before you edit with plan mode"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-026
Domain: Claude Code
Objective: 3.2
Select: 1
Q: A skill that deploys to production must run only when a person types its command. Which frontmatter setting helps?
A. disable-model-invocation: true
B. user-invocable: false
C. context: fork
D. allowed-tools: Bash
Answer: A
Why: It stops Claude from triggering the skill on its own.
Source: https://code.claude.com/docs/en/skills, section "Extend Claude with skills"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-027
Domain: Claude Code
Objective: 3.2
Select: 1
Q: Which location makes a skill available to everyone who works in a repository?
A. A .claude/skills/ folder listed in the repository's .gitignore
B. The project's .claude/skills/ folder, committed
C. The ~/.claude/skills/ folder of each person on the team
D. A skills folder at the repository root, next to the README
Answer: B
Why: Committed project skills are shared. Home-directory skills are personal.
Source: https://code.claude.com/docs/en/skills, section "Choose where skills load"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-028
Domain: Eval, Testing, and Debugging
Objective: 4.1
Select: 1
Q: Which test set best predicts how a classifier will behave in production?
A. One mirroring the real distribution of tasks, edge cases included
B. A set with the same number of clear examples for every class
C. A large set generated by the model and used without any review
D. A set made only of the inputs that have failed in the past
Answer: A
Why: Representative data with edge cases is what predicts production behaviour.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Eval design principles"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-029
Domain: Eval, Testing, and Debugging
Objective: 4.1
Select: 1
Q: When choosing how to grade an evaluation, what should guide the choice?
A. Use human graders first, since no automated method can be trusted
B. Use an LLM judge for everything, so that all scores are comparable
C. The fastest, most reliable and scalable method that works
D. Use the method that agrees most often with the model being tested
Answer: C
Why: Prefer cheaper reliable grading and reserve costlier judgment for what needs it.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Grade your evaluations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-030
Domain: Eval, Testing, and Debugging
Objective: 4.2
Select: 1
Q: Output is cut off mid-sentence and the request succeeded with HTTP 200. Where does the cause show?
A. In an error object that the body carries next to the content
B. In the rate limit headers that are returned with the response
C. In the HTTP status of the response, which is 206 for partial output
D. In the response's stop reason
Answer: D
Why: A successful response still states why it stopped.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "The stop_reason field"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-031
Domain: Eval, Testing, and Debugging
Objective: 4.2
Select: 1
Q: A request marked for caching shows no cache writes and returns no error. The prompt is very short. What is the likely cause?
A. The cache_control field only works on the system prompt block
B. It is below the model's minimum cacheable length
C. The cache entry expired before the response finished being written
D. A first request never writes to the cache, only a second one does
Answer: B
Why: Short prompts are processed without caching and without an error.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Prompts below the minimum"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-032
Domain: Eval, Testing, and Debugging
Objective: 4.2
Select: 1
Q: An SDK run ends without a final answer and the result subtype is error_max_turns. What happened?
A. The context window filled up and could not be compacted
B. A tool kept failing until the SDK abandoned the run
C. The run reached its turn limit before finishing
D. The run reached its spending cap before finishing
Answer: C
Why: The turn cap stopped the loop.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Turns and messages"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-033
Domain: Eval, Testing, and Debugging
Objective: 4.2
Select: 1
Q: A team sees more thinking than it wants on routine requests. How can it see how much the model thought?
A. Read thinking_tokens in the response usage
B. Compare the length of the visible answers
C. Read the stop reason of each response
D. Count input tokens before each request
Answer: A
Why: Usage reports thinking tokens.
Source: https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking, section "Check how much Claude thought"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-034
Domain: Model Selection and Optimization
Objective: 5.1
Select: 1
Q: Code moving to another model relied on the default effort and now behaves differently. What should the team do?
A. Set a thinking token budget equal to the old model's average usage
B. Keep the default and adjust the system prompt until it matches
C. Lower max_tokens until the output length matches the old behaviour
D. Set effort explicitly, since the default differs by model
Answer: D
Why: Explicit settings avoid surprises when models change.
Source: https://platform.claude.com/docs/en/build-with-claude/effort, section "Best practices"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-035
Domain: Model Selection and Optimization
Objective: 5.1
Select: 1
Q: A request with many large images costs much more than expected. What determines an image's token cost?
A. Its format, since PNG images are charged more than JPEG ones
B. The number of distinct objects the model finds in the picture
C. The size of its file in bytes, regardless of its resolution
D. Its dimensions, counted in patches of pixels
Answer: D
Why: Larger images need more visual tokens.
Source: https://platform.claude.com/docs/en/build-with-claude/vision, section "Resolution and token cost"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-036
Domain: Model Selection and Optimization
Objective: 5.2
Select: 1
Q: A program must learn each model's token limits without hard-coding them. What should it use?
A. The token counting endpoint
B. The usage field of responses
C. The Models API
D. The rate limit headers
Answer: C
Why: The Models API reports limits and capabilities.
Source: https://platform.claude.com/docs/en/about-claude/models/overview, section "Using the Models API"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-037
Domain: Model Selection and Optimization
Objective: 5.2
Select: 1
Q: A newer model is released and the team uses an older one in production. What is a sensible plan?
A. Follow the migration guide and compare with regression evals
B. Point production at the new model and watch the error rate
C. Change the model and rewrite the prompts in one release
D. Stay on the old model until its retirement date is announced
Answer: A
Why: Migrate deliberately and measure; models do get retirement dates.
Source: https://platform.claude.com/docs/en/about-claude/models/overview, section "All models"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-038
Domain: Model Selection and Optimization
Objective: 5.3
Select: 1
Q: A nightly job can wait up to a day and cost matters most. Which option reduces the price?
A. Lowering the effort to the minimum without checking the quality
B. Sending the work through the Message Batches API
C. Sending the same requests in parallel within the rate limits
D. Caching each user's unique content as a separate prefix
Answer: B
Why: Batches are priced at half the standard rate.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Pricing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-039
Domain: Model Selection and Optimization
Objective: 5.3
Select: 1
Q: Parallel requests with the same long prefix are all sent at once and none reads the cache. Why?
A. The prefix must be sent twice before any entry is written
B. The entry expired because the requests took over five minutes
C. Parallel requests are each given a separate cache by design
D. The entry is available only after the first response starts
Answer: D
Why: Send one first, then fan out.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "When a cache entry is available"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-040
Domain: Model Selection and Optimization
Objective: 5.3
Select: 1
Q: A service wants to know a request's size before sending it, to manage cost. What should it use?
A. The usage field of the response
B. The token counting endpoint
C. The character count divided by four
D. A local tokenizer built for another model
Answer: B
Why: The endpoint counts the input tokens of a request.
Source: https://platform.claude.com/docs/en/build-with-claude/token-counting
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-041
Domain: Prompt and Context Engineering
Objective: 6.1
Select: 1
Q: Verbose command output is filling the context of an agent. Which change helps most?
A. Run that work in a subagent that returns a summary
B. Cache the output so that it no longer occupies the window
C. Ask the main agent to print the output and then ignore it
D. Raise the turn limit so the output is read in smaller pieces
Answer: A
Why: The subagent keeps the transcript out of the main context.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Keep context efficient"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-042
Domain: Prompt and Context Engineering
Objective: 6.1
Select: 1
Q: An instruction given only in conversation is lost after compaction. Where should it live to persist?
A. In a tool description read at the start
B. In a later user message that repeats it once
C. In a CLAUDE.md file
D. In the session name used to resume the work
Answer: C
Why: CLAUDE.md is loaded each session and survives compaction.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Automatic compaction"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-043
Domain: Prompt and Context Engineering
Objective: 6.1
Select: 1
Q: What counts toward the context window of a request?
A. The conversation turns, but not tool definitions or results
B. The input messages and system prompt, but not the response
C. All the text the model can reference, including its response
D. Only the content that was not served from the prompt cache
Answer: C
Why: The window covers input and output, not training data.
Source: https://platform.claude.com/docs/en/build-with-claude/context-windows, section "How the context window works"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-044
Domain: Prompt and Context Engineering
Objective: 6.2
Select: 1
Q: The model does only the minimum asked, and the team wants a richer result. What should the prompt do?
A. Give Claude a role as an expert and say nothing more about scope
B. State explicitly the extra work that is wanted
C. Raise max_tokens and leave the request as it is
D. Ask for the best possible answer without naming what that includes
Answer: B
Why: Ask for what you want.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Be clear and direct"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-045
Domain: Prompt and Context Engineering
Objective: 6.2
Select: 1
Q: Examples given for a task make every output copy one pattern too closely. What should improve them?
A. Make them diverse, covering edge cases
B. Keep a single detailed example and describe it at length
C. Make them as similar as possible so the pattern is unmistakable
D. Say in capital letters that the examples must not be copied
Answer: A
Why: Variety prevents over-imitation.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-046
Domain: Prompt and Context Engineering
Objective: 6.2
Select: 1
Q: A prompt asks for a change but the model only suggests it. What is the fix?
A. Raise the effort level and keep the wording of the request
B. Give it more tools and leave the request as it was
C. Ask it to think about the change more carefully first
D. Say explicitly that the change should be made
Answer: D
Why: Explicit instructions get explicit behaviour.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Be clear and direct"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-047
Domain: Prompt and Context Engineering
Objective: 6.3
Select: 1
Q: An application uses tools whose bad inputs would corrupt data. Which option makes the inputs follow the schema?
A. Forcing the tool with tool_choice
B. Strict tool use
C. Examples of valid inputs
D. A detailed tool description
Answer: B
Why: Strict mode guarantees schema validation on tool inputs.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "When to use structured outputs"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-048
Domain: Prompt and Context Engineering
Objective: 6.4
Select: 1
Q: A question-answering tool invents answers when the documents say nothing. What should the prompt allow?
A. An explicit answer that it does not know
B. Its best guess, clearly written and without any hedging
C. A longer answer that covers every related topic it can find
D. An answer drawn from general knowledge of similar documents
Answer: A
Why: Permitting "I don't know" reduces false information.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Basic hallucination minimization strategies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-049
Domain: Prompt and Context Engineering
Objective: 6.4
Select: 1
Q: Several documents are sent together and citations point to the wrong one. What structure helps?
A. List the file names in the system prompt and send plain text
B. Merge the documents and number the paragraphs as one long text
C. Wrap each document in tags with its source metadata
D. Put each document after the question, in the order they were sent
Answer: C
Why: Tagged documents with metadata keep attribution clear.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Long context prompting"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-050
Domain: Security and Safety
Objective: 7.1
Select: 1
Q: Users of a public chatbot craft inputs to get around its rules. Which mitigation is documented?
A. Raise the effort level for messages that look suspicious
B. Keep the system prompt secret and rely on that alone
C. Ask users to accept terms that forbid such inputs
D. Pre-screen inputs with a lightweight model
Answer: D
Why: A harmlessness screen filters input before the main model.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Jailbreaks and direct prompt injection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-051
Domain: Security and Safety
Objective: 7.2
Select: 1
Q: Which guardrail can block a destructive command even if the model is talked into trying it?
A. A skill that explains which commands are risky
B. A PostToolUse hook that reverts the changes
C. A PreToolUse hook that denies it
D. A system prompt rule that forbids such commands
Answer: C
Why: The hook runs before the tool and enforces the rule in code.
Source: https://code.claude.com/docs/en/hooks-guide, section "Structured JSON output"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-052
Domain: Security and Safety
Objective: 7.2
Select: 1
Q: Which approach gives the most robust protection?
A. Layering several safeguards together
B. One strong system prompt that lists every forbidden request
C. The model's built-in training, with monitoring turned off
D. A single output filter placed after the model
Answer: A
Why: Defence in depth.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Prompt within harmlessness_screen tool"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-053
Domain: Security and Safety
Objective: 7.3
Select: 1
Q: A production job runs unattended and must keep working when an employee leaves. Which key should it use?
A. A personal key of the lead
B. A service account key
C. A legacy key with no expiry
D. An Admin API key
Answer: B
Why: Service account keys are tied to the workload, and Admin keys are for managing the organisation.
Source: https://platform.claude.com/docs/en/manage-claude/api-keys, section "Key types"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-054
Domain: Security and Safety
Objective: 7.3
Select: 1
Q: Which key is meant for managing an organisation and not for calling Claude from an app?
A. The workspace key of a test app
B. The Developer API key
C. The personal key of a developer
D. The Admin API key
Answer: D
Why: Admin keys carry organisation management power.
Source: https://platform.claude.com/docs/en/manage-claude/api-keys
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-055
Domain: Tools and MCP
Objective: 8.1
Select: 1
Q: A tool call failed. How is this reported back to Claude?
A. An error entry added to the system prompt of the next request
B. A new user message in place of the result for that tool call
C. A tool_result with is_error set to true
D. A tool_result with empty content and no other marking
Answer: C
Why: The error travels in the tool result.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling errors with is_error"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-056
Domain: Tools and MCP
Objective: 8.1
Select: 1
Q: A search tool returns huge records of which the agent needs little. What should change?
A. Return the first hundred characters of every record
B. Return every field and let the model filter what it needs
C. Keep the fields but shorten their names to save tokens
D. Return only the relevant, high-signal information
Answer: D
Why: Irrelevant data wastes limited context.
Source: https://www.anthropic.com/engineering/writing-tools-for-agents, section "Choosing the right tools for agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-057
Domain: Tools and MCP
Objective: 8.2
Select: 1
Q: Who decides when an MCP tool is called?
A. The model, with human oversight mechanisms
B. The user, by explicitly invoking each one
C. The application, which picks them in advance
D. The server, when its data changes
Answer: A
Why: Tools are model-controlled.
Source: https://modelcontextprotocol.io/docs/learn/server-concepts, section "User Interaction Model"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-058
Domain: Tools and MCP
Objective: 8.2
Select: 1
Q: Who decides how MCP resource data is used?
A. The server, which pushes it into context
B. The application
C. The user, who must invoke it each time
D. The model, which calls it like a tool
Answer: B
Why: The application chooses how to retrieve and present resources.
Source: https://modelcontextprotocol.io/docs/learn/server-concepts, section "User Interaction Model"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-059
Domain: Tools and MCP
Objective: 8.2
Select: 1
Q: A team wants a project's MCP server shared with everyone who clones the repository, without committing secrets. What should they do?
A. Have each member add the server at user scope on their own
B. List the server and its token in the project's CLAUDE.md
C. Commit .mcp.json with the token and keep the repository private
D. Use .mcp.json with environment variables for secrets
Answer: D
Why: The file is shared and secrets stay in the environment.
Source: https://code.claude.com/docs/en/mcp, section "Environment variable expansion in .mcp.json"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-R-060
Domain: Tools and MCP
Objective: 8.3
Select: 1
Q: Several connected servers fill the context with tool definitions before any work starts. What helps?
A. Caching the definitions so they leave the context
B. Shortening each tool description to one line
C. Tool search, which loads only the tools needed
D. Loading each server only after it is first called
Answer: C
Why: Loading tools on demand reduces definition bloat.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
Support: direct
Checked: 2026-12-26
Status: ai-checked
