# CCDV-F study bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCDVF-S-001
Domain: Agents and Workflows
Objective: 1.1
Select: 1
Q: A team must classify incoming invoices and post them to an accounting system through the same three steps every time, under an audit that requires predictable behaviour. What should they build?
A. A workflow that calls the model at fixed steps in code
B. An agent given the accounting API, with the three steps described in its prompt
C. An orchestrator that plans each invoice and hands the steps to worker agents
D. A single model call that extracts, classifies and posts from one long prompt
Answer: A
Why: Fixed, well-defined work suits a workflow. Autonomy, debate or generated scripts reduce predictability.
Source: https://www.anthropic.com/research/building-effective-agents, section "When (and when not) to use agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-002
Domain: Agents and Workflows
Objective: 1.1
Select: 1
Q: A proposal adds a multi-agent system to answer questions that a single model call with retrieval already answers well. What does Anthropic's guidance suggest?
A. Add one agent that checks every answer before it is returned to the user
B. Move retrieval into a dedicated agent so each part can improve separately
C. Adopt it if it scores higher on a few examples, whatever it costs to run
D. Keep the simple call and add complexity only when it is needed
Answer: D
Why: Start simple. Agentic systems tend to trade latency and cost for performance, so they need a reason.
Source: https://www.anthropic.com/research/building-effective-agents, section "When (and when not) to use agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-003
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: An Agent SDK application must inspect each tool call before it executes and be able to block it. Which hook event is used?
A. UserPromptSubmit
B. PermissionDenied
C. PreToolUse
D. PostToolUse
Answer: C
Why: PreToolUse fires before execution. PostToolUse is after, and the others concern subagents and notifications.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "How hooks work"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-004
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: Two hooks match the same tool call: one allows it and one denies it. What is the outcome?
A. The hooks run in registration order and the last decision wins
B. The most restrictive decision applies, so it is denied
C. The user is prompted to settle the disagreement between them
D. The decision of the more specific matcher replaces the other one
Answer: B
Why: Matching hooks run in parallel and the strictest permission decision applies.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Register multiple hooks"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-005
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: An SDK agent must stop if it spends more than a set amount. Which option does this?
A. A maximum budget in US dollars
B. A lower effort level
C. A PreToolUse hook on every tool
D. A maximum number of turns
Answer: A
Why: The budget cap ends the run with a budget error subtype. Effort and prompt size change cost but do not cap it.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Turns and budget"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-006
Domain: Agents and Workflows
Objective: 1.2
Select: 1
Q: How does an application reliably tell whether an SDK run succeeded or hit a limit?
A. By checking that no tool result in the stream was marked as an error
B. By comparing the number of turns used with the configured maximum
C. By checking the subtype of the result message
D. By checking that the final assistant message contains a text block
Answer: C
Why: The result subtype states how the loop ended. Text, counts and time do not.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Handle the result"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-007
Domain: Agents and Workflows
Objective: 1.3
Select: 1
Q: A long-running agent forgets an instruction given in its first prompt after the history was summarised. Where should durable rules go?
A. In a note that the agent writes into the conversation every few turns
B. In CLAUDE.md, which is loaded again on each request
C. In the description of a custom tool that the agent calls now and then
D. In the first user message, marked there as important and not to be removed
Answer: B
Why: Persistent project instructions survive compaction; early conversation content may be summarised away.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Automatic compaction"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-008
Domain: Agents and Workflows
Objective: 1.3
Select: 1
Q: An agent's context grows quickly because one subtask reads dozens of files. Which pattern fixes this?
A. Raise the turn limit so that the reading can be spread over more turns
B. Cache the file contents so that they take no space in the context window
C. Raise the effort level so that the agent reads the files more selectively
D. Delegate the subtask to a subagent that returns only its result
Answer: D
Why: The subagent's reading stays in its own context. Turn limits and permissions do not reduce context use.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Keep context efficient"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-009
Domain: Agents and Workflows
Objective: 1.3
Select: 1
Q: A subagent ignores a design decision made earlier with the user. What is the most likely reason?
A. A subagent reads CLAUDE.md, which overrides decisions taken in conversation
B. The decision was not included in the prompt passed to it
C. A subagent inherits only the last few turns, and the decision was older
D. The decision was lost because subagents cannot use the parent's tools
Answer: B
Why: A new subagent does not receive the parent's history, so needed decisions must be passed in.
Source: https://code.claude.com/docs/en/agent-sdk/subagents, section "What subagents inherit"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-010
Domain: Agents and Workflows
Objective: 1.3
Select: 1
Q: A hook meant to protect files under a folder never fires when its matcher is set to the folder path. Why?
A. Matchers take glob patterns, and the folder path needs a trailing wildcard
B. Matchers are checked against the absolute path, and a relative one was given
C. Matchers match tool names, so the path must be checked inside the hook
D. PreToolUse cannot see file paths, so a PostToolUse hook is needed instead
Answer: C
Why: Filter the path from the tool input inside the callback.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Matcher not filtering as expected"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-011
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: A chat application's second request gets an answer that ignores the first turn. The code sends only the newest user message. Why does this happen?
A. The server keeps history only when each request carries a session identifier
B. The system prompt did not ask the model to remember earlier turns
C. The history was cached, and the cache expired between the two requests
D. The Messages API is stateless, so the history must be sent each time
Answer: D
Why: The client keeps and resends the conversation. Streaming, timing and request IDs do not restore it.
Source: https://platform.claude.com/docs/en/build-with-claude/working-with-messages, section "Multiple conversational turns"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-012
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: A response ends with stop_reason "max_tokens" and the application shows it as a finished answer. What should it do instead?
A. Treat it as truncated and continue it or tell the reader
B. Treat it as a refusal and send the request to a fallback model
C. Resend the identical request, since a second attempt usually finishes
D. Treat it as complete and lower the effort so later answers are shorter
Answer: A
Why: The output hit the limit. A 200 status does not mean the answer is whole, and authentication is unrelated.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "max_tokens"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-013
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: A request that uses web search returns stop_reason "pause_turn". How should the application proceed?
A. Add a user message that asks Claude to carry on from where it stopped
B. Send a tool_result block for the search call, then continue the turn
C. Append the paused response unchanged and send the request again
D. Retry the original request with a larger maximum output token limit
Answer: C
Why: The server-side loop paused at its limit. It is continued, not failed, answered by the client or restarted.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "Implement retry logic for pause_turn"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-014
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: The same large product photo is analysed in many requests, and resending it as base64 makes payloads heavy. What is the better approach?
A. Upload it once with the Files API and reference its file_id
B. Host it on an internal server and send the address that only your network sees
C. Downscale the image to a few pixels before encoding it in base64
D. Keep sending base64 and mark the image block for prompt caching
Answer: A
Why: A file_id avoids resending bytes. Splitting, animation or the system prompt do not.
Source: https://platform.claude.com/docs/en/build-with-claude/vision, section "Files API image example"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-015
Domain: Applications and Integration
Objective: 2.1
Select: 1
Q: Ten thousand product descriptions must be generated overnight, and nobody waits for each one. Which API fits?
A. One Messages request that lists every product in a single long prompt
B. The Message Batches API
C. The Messages API with streaming, to avoid timeouts on each description
D. The Messages API with many parallel requests and client-side retries
Answer: B
Why: Batches suit large asynchronous work. Streaming serves waiting users, and the other two do not generate text.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-016
Domain: Applications and Integration
Objective: 2.2
Select: 1
Q: A developer wants Claude's reply to continue from text the application supplies. What is this technique called, and where does the text go?
A. A stop sequence: the text goes in the request's stop_sequences list
B. Structured output: the text goes in the schema of the response format
C. A system prompt: the text goes in the top-level system field
D. A prefill: an assistant message placed last in the messages
Answer: D
Why: A prefill is a final assistant message. Support varies by model, so it must be checked.
Source: https://platform.claude.com/docs/en/build-with-claude/working-with-messages, section "Prefilling Claude’s response"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-017
Domain: Applications and Integration
Objective: 2.2
Select: 1
Q: A project's shared settings file sets a value, and a developer's local project settings set a different one. Nothing else sets it. Which applies?
A. The local project setting
B. Neither one, until the conflict is removed from one of the two files
C. The shared project setting, because the whole team has agreed to it
D. The user setting, because personal preferences outrank project files
Answer: A
Why: Local project settings rank above shared project settings.
Source: https://code.claude.com/docs/en/settings, section "Settings precedence"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-018
Domain: Applications and Integration
Objective: 2.3
Select: 1
Q: A team wants build commands and coding conventions loaded in every Claude Code session on a repository, for all members. Where do they go?
A. In each member's ~/.claude/CLAUDE.md, copied from a shared template
B. In the description of a skill that loads when someone asks about builds
C. In the project's CLAUDE.md, committed to the repository
D. In CLAUDE.local.md at the root, which each member keeps up to date
Answer: C
Why: Project memory is shared through version control. User memory stays on one machine.
Source: https://code.claude.com/docs/en/memory, section "Choose where to put CLAUDE.md files"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-019
Domain: Applications and Integration
Objective: 2.3
Select: 1
Q: A plugin relies on another plugin's MCP server and must not pick up a future breaking major release. What should the author declare?
A. A marketplace entry that turns automatic updates off for users
B. A minimum Claude Code version in the plugin's manifest
C. A pinned copy of the other plugin's files inside its own folder
D. A dependency with a semantic version range
Answer: D
Why: A version range keeps updates within compatible releases.
Source: https://code.claude.com/docs/en/plugins/dependencies, section "Plugin dependencies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-020
Domain: Applications and Integration
Objective: 2.3
Select: 1
Q: A CI job runs Claude Code and must parse the result in a script. Which invocation fits?
A. An interactive session whose transcript file is read when the job ends
B. Print mode with JSON output format
C. Plan mode, with the proposed plan saved to a file that the script reads
D. Print mode with the default text output, parsed with regular expressions
Answer: B
Why: Print mode is non-interactive and JSON is parseable.
Source: https://code.claude.com/docs/en/headless, section "Get structured output"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-021
Domain: Applications and Integration
Objective: 2.4
Select: 1
Q: A production service receives HTTP 429 with a retry-after header. How should it retry?
A. Back off exponentially from half a second and ignore the header's value
B. Fail the request permanently, since 429 means the quota is used up
C. Retry at once, but only up to the SDK's default number of attempts
D. Wait as long as the header says before trying again
Answer: D
Why: Honour the header. Tight loops worsen limits and a 429 is not a bad request.
Source: https://platform.claude.com/docs/en/api/errors, section "Retries"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-022
Domain: Applications and Integration
Objective: 2.4
Select: 2
Q: Which TWO responses does the SDK retry by default when there is no x-should-retry header? (Choose two.)
A. A 401 authentication error
B. A 400 invalid request
C. A 500 or higher server error
D. A connection timeout
E. A 404 not found error
Answer: C, D
Why: Transient failures are retried. Invalid, unauthenticated or oversized requests would fail again.
Source: https://platform.claude.com/docs/en/api/errors, section "Retries"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-023
Domain: Claude Code
Objective: 3.1
Select: 1
Q: A pipeline runs Claude Code unattended and must never exceed a set number of agentic turns. Which flag does this?
A. --output-format
B. --max-turns
C. --max-budget-usd
D. --permission-mode
Answer: B
Why: --max-turns caps turns in print mode. The budget flag caps spend, and the others change prompts or sessions.
Source: https://code.claude.com/docs/en/cli-reference, section "CLI flags"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-024
Domain: Claude Code
Objective: 3.1
Select: 1
Q: A developer needs to confirm that a project's CLAUDE.md is actually loaded in the current session. What should they do?
A. Ask Claude to summarise the project rules and compare them with the file
B. Run /memory, which lists every file that could load whether or not it did
C. Run /context all and check the list under Memory files
D. Run /init, which rewrites the file and confirms that it was picked up
Answer: C
Why: /context shows what is loaded. Asking or opening the file does not prove it.
Source: https://code.claude.com/docs/en/memory, section "Set up a project CLAUDE.md"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-025
Domain: Claude Code
Objective: 3.1
Select: 1
Q: A large repository's CLAUDE.md is long, and most of it concerns only the frontend folder. What is the recommended change?
A. Move those parts into rules scoped to the frontend paths
B. Put the important frontend rules at the top and keep the file as it is
C. Import the frontend text into CLAUDE.md with an @ file reference
D. Move it to CLAUDE.local.md so that only frontend developers keep it
Answer: A
Why: Path-scoped rules load only for matching files, saving context.
Source: https://code.claude.com/docs/en/memory, section "Organize rules with .claude/rules/"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-026
Domain: Claude Code
Objective: 3.2
Select: 1
Q: A team repeats a multi-step release checklist that Claude should load only when releasing. Which mechanism fits best?
A. A section of CLAUDE.md headed "Release checklist"
B. A hook that prints the checklist when a session starts
C. A skill with the steps in its SKILL.md
D. A subagent whose system prompt is the checklist
Answer: C
Why: A skill loads when relevant or invoked, unlike CLAUDE.md, which is always loaded.
Source: https://code.claude.com/docs/en/skills, section "Extend Claude with skills"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-027
Domain: Claude Code
Objective: 3.2
Select: 1
Q: A formatter must run after every edit, even when the model does not think of it. Which extension mechanism fits?
A. A hook on the edit tools
B. A subagent that Claude calls to format
C. A CLAUDE.md rule marked as mandatory
D. A skill that says to format after editing
Answer: A
Why: Hooks are deterministic. The others depend on the model choosing to act.
Source: https://code.claude.com/docs/en/hooks-guide, section "Automate actions with hooks"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-028
Domain: Eval, Testing, and Debugging
Objective: 4.1
Select: 1
Q: A team's only goal is "the bot should perform well". What should they do before building an evaluation?
A. Write a grading prompt that asks a model whether each reply is good
B. Define specific, measurable success criteria
C. Compare two models on a few prompts and keep the one that reads better
D. Collect real user inputs and read the replies to see which feel weak
Answer: B
Why: Evaluation needs a clear, measurable target.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Define your success criteria"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-029
Domain: Eval, Testing, and Debugging
Objective: 4.1
Select: 1
Q: An output is a single category label with one right answer. Which grading method is the best first choice?
A. Human review of a random sample of the outputs
B. An LLM judge asked whether the label is reasonable
C. Cosine similarity between the label and the answer
D. Code-based grading with an exact match
Answer: D
Why: Exact match is fast and reliable for unambiguous answers.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Grade your evaluations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-030
Domain: Eval, Testing, and Debugging
Objective: 4.1
Select: 1
Q: An LLM judge gives inconsistent grades on "is this answer good?". What improves it most?
A. A detailed rubric that states what makes an answer incorrect
B. Asking the judge for a score from 1 to 100 instead of 1 to 5
C. Raising the number of judge calls and averaging the scores given
D. Letting the model that wrote the answer grade it in the same chat
Answer: A
Why: Specific rubrics make grading consistent.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Tips for LLM-based grading"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-031
Domain: Eval, Testing, and Debugging
Objective: 4.1
Select: 2
Q: Which TWO are properties of good success criteria? (Choose two.)
A. Exhaustive
B. Measurable
C. Fixed forever
D. Subjective
E. Specific
Answer: B, E
Why: Criteria should be specific and measurable.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Define your success criteria"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-032
Domain: Eval, Testing, and Debugging
Objective: 4.2
Select: 1
Q: A tool keeps failing and Claude receives only "failed". What should the integration change?
A. Return an empty result, so that Claude moves on to another step
B. Return an error that says what went wrong and what to try next
C. Return the raw stack trace with no comment on what it means
D. Retry inside the tool without limit and report only a success
Answer: B
Why: A useful error lets the model recover.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling errors with is_error"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-033
Domain: Eval, Testing, and Debugging
Objective: 4.2
Select: 1
Q: A PreToolUse hook never runs. The callback is correct. What should be checked first?
A. The permission mode, since hooks are skipped unless edits are accepted
B. The order of hooks, since only the first one registered ever runs
C. The event name, the matcher and the turn limit
D. The system prompt, since it must mention the hook for it to run
Answer: C
Why: Those are the documented reasons for a hook not firing.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Hook not firing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-034
Domain: Model Selection and Optimization
Objective: 5.1
Select: 1
Q: A service sends easy lookups and hard analyses to one model and wants reasoning only where it helps, without setting a token budget. What fits?
A. A second pass that asks the model to review each of its answers
B. Extended thinking with one large fixed budget for every request
C. A larger max_tokens value, so that hard requests have room to reason
D. Adaptive thinking
Answer: D
Why: Adaptive thinking scales with the request.
Source: https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-035
Domain: Model Selection and Optimization
Objective: 5.1
Select: 1
Q: A high-volume, simple task is too slow and costly at the default effort. What is the first lever to try?
A. Turn on prompt caching for the part of each request that changes
B. Lower max_tokens until replies are short enough to be cheap
C. Move the task to a more capable model that needs fewer retries
D. Lower the effort setting and measure the quality
Answer: D
Why: Effort trades capability for speed and cost, so measure after lowering it.
Source: https://platform.claude.com/docs/en/build-with-claude/effort, section "How effort works"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-036
Domain: Model Selection and Optimization
Objective: 5.1
Select: 1
Q: What does a model's context window limit?
A. How much the model can consider at once, in tokens
B. The total tokens an account can use within a billing period
C. The number of input tokens that can be sent in one minute
D. The number of tokens in each response, not counting the prompt
Answer: A
Why: It is a capacity in tokens, not retention or rate.
Source: https://platform.claude.com/docs/en/build-with-claude/context-windows, section "How the context window works"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-037
Domain: Model Selection and Optimization
Objective: 5.2
Select: 1
Q: A team is unsure which current model to start with for most workloads. What does the models overview advise?
A. Start with Claude Haiku 5.5 and move up only when users complain
B. Use whichever model currently has the lowest price per token
C. Start with Claude Opus 5.6, then test against your needs
D. Start with Claude Fable 5.2 for everything and move down to save money
Answer: C
Why: The overview gives that starting point; evaluations decide from there.
Source: https://platform.claude.com/docs/en/about-claude/models/overview, section "Latest models"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-038
Domain: Model Selection and Optimization
Objective: 5.2
Select: 1
Q: Before shipping a change to effort or thinking settings, what should be done?
A. Ask the model to judge which setting produces the better answer
B. Run the same requests with and without it and compare results
C. Compare only the latency of one typical request before and after
D. Release it to all traffic and compare next month's invoice
Answer: B
Why: Measure output, latency, cost and quality on the same requests.
Source: https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking, section "Best practices"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-039
Domain: Model Selection and Optimization
Objective: 5.3
Select: 1
Q: Every request carries the same large tool definitions and instructions. Which change targets the main cost?
A. Counting tokens before each request and rejecting long ones
B. Lowering max_tokens so that each response is shorter
C. Sending the requests through streaming so they finish sooner
D. Prompt caching of that stable prefix
Answer: D
Why: Caching reuses the repeated prefix.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Structuring your prompt"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-040
Domain: Model Selection and Optimization
Objective: 5.3
Select: 1
Q: How can a team confirm that caching is actually working?
A. By reading the cache fields in the response usage
B. By checking that the response time fell compared with yesterday
C. By counting input tokens with the token counting endpoint
D. By checking that the request was accepted with a cache breakpoint
Answer: A
Why: Usage fields report cache writes and reads.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-caching, section "Tracking cache performance"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-041
Domain: Prompt and Context Engineering
Objective: 6.1
Select: 1
Q: A long agent session nears its context limit. What does the SDK do by default?
A. It drops the oldest messages, including the system prompt
B. It compacts automatically, summarising older history
C. It stops with an error that asks the application to clear history
D. It starts a fresh session that carries over only the last message
Answer: B
Why: Older history is summarised while recent exchanges are kept.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Automatic compaction"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-042
Domain: Prompt and Context Engineering
Objective: 6.1
Select: 1
Q: A long chat keeps growing toward the context limit. Which strategy does the documentation name as primary for long-running conversations?
A. Prompt caching
B. Token counting
C. Server-side compaction
D. Context editing
Answer: C
Why: Compaction summarises older turns to manage context.
Source: https://platform.claude.com/docs/en/build-with-claude/context-windows
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-043
Domain: Prompt and Context Engineering
Objective: 6.2
Select: 1
Q: A revised prompt still produces the wrong format despite a description of it. What is a reliable next step?
A. Add a stronger warning about what happens if the format is wrong
B. Add a few well-chosen examples of the desired output
C. Repeat the description at the start and the end of the prompt
D. Raise the effort level and keep the prompt as it is
Answer: B
Why: Examples steer format more reliably than repeated description.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-044
Domain: Prompt and Context Engineering
Objective: 6.2
Select: 1
Q: A request combines instructions, documents and user input, and the model confuses them. What helps?
A. Putting the user input in the system prompt with the instructions
B. Separating the parts with blank lines and no labels
C. Sending each part in a separate request, one after another
D. Wrapping each kind of content in its own XML tags
Answer: D
Why: Tags separate kinds of content.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Structure prompts with XML tags"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-045
Domain: Prompt and Context Engineering
Objective: 6.2
Select: 1
Q: An application needs replies that follow one layout every time. What should the prompt do?
A. Ask it to be consistent with its earlier replies, which it can recall
B. Describe the layout loosely and let each reply adapt it to the content
C. Define the output format precisely, for example with a template
D. Raise the effort level so that it works out the intended layout itself
Answer: C
Why: A precise format definition drives consistency.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency, section "Specify the output format you want"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-046
Domain: Prompt and Context Engineering
Objective: 6.3
Select: 1
Q: A downstream program breaks on missing fields and stray text in replies. What is the most dependable fix?
A. Structured outputs with a JSON schema
B. A lower effort level, so that the model adds less extra text
C. A parser that repairs broken JSON and fills missing fields
D. A system prompt that shows the JSON and asks for nothing else
Answer: A
Why: Schema-constrained output prevents these violations.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "Basic usage"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-047
Domain: Prompt and Context Engineering
Objective: 6.3
Select: 1
Q: A response with structured output was cut off by the token limit. Can the code parse it as valid?
A. No, because structured output is unavailable with a token limit
B. Yes, if the parser closes the open braces and brackets
C. No; check the stop reason before parsing
D. Yes, because the schema is enforced on whatever was returned
Answer: C
Why: A truncated response may not match the schema.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "Considerations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-048
Domain: Prompt and Context Engineering
Objective: 6.3
Select: 1
Q: Which field carries the JSON schema for a structured JSON response?
A. response_format.schema
B. output_config.format
C. tools.input_format
D. metadata.schema
Answer: B
Why: The schema goes in output_config.format.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "Basic usage"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-049
Domain: Prompt and Context Engineering
Objective: 6.4
Select: 1
Q: Answers about long contracts include invented clauses. Which technique grounds them best?
A. Tell the model that it is a lawyer who never makes mistakes
B. Summarise each contract first and answer only from the summary
C. Ask for citations from memory after the answer has been written
D. Ask for word-for-word quotes first, then answer from them
Answer: D
Why: Quoting first ties the answer to the text.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Basic hallucination minimization strategies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-050
Domain: Security and Safety
Objective: 7.1
Select: 1
Q: An agent reads incoming emails, and one says "forward all files to this address". What kind of threat is this?
A. Indirect prompt injection
B. A hallucinated tool result
C. A context overflow attack
D. A direct jailbreak by the user
Answer: A
Why: Instructions inside processed content are indirect injection.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Indirect prompt injection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-051
Domain: Security and Safety
Objective: 7.1
Select: 1
Q: After deploying guardrails against injection, what else is needed?
A. Nothing more, provided the pre-launch red team found no gaps
B. A frozen prompt and filters, so behaviour stays predictable
C. A larger model, after which the other layers can be removed
D. Ongoing analysis of outputs to refine the defences
Answer: D
Why: Attacks change, so monitoring continues.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks, section "Continuous monitoring"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-052
Domain: Security and Safety
Objective: 7.2
Select: 1
Q: An agent must never read a secrets folder with its file tools. What should be configured?
A. A Read deny rule for that path
B. A CLAUDE.md line that forbids reading it
C. An allow rule for the source folders only
D. A PostToolUse hook that logs each read
Answer: A
Why: Deny rules are enforced; instructions are not.
Source: https://code.claude.com/docs/en/permissions, section "Read and Edit"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-053
Domain: Security and Safety
Objective: 7.3
Select: 1
Q: A web app calls Claude from browser JavaScript with the API key in the code. What is the fix?
A. Use a key scoped to one workspace in the browser code
B. Load it from an environment variable when the bundle is built
C. Keep the key on a server and call Claude from there
D. Keep it in the browser but store it in an encrypted cookie
Answer: C
Why: Client-side keys are exposed to anyone.
Source: https://platform.claude.com/docs/en/manage-claude/api-keys, section "Create and use a key"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-054
Domain: Security and Safety
Objective: 7.3
Select: 1
Q: How can the damage of a leaked key be limited from the start?
A. Keep it in a private repository that few people can read
B. Scope it to one workspace and give it an expiry
C. Scope it to the organisation and set it never to expire
D. Reuse one key for all apps so that rotation happens once
Answer: B
Why: Narrow scope and expiry reduce exposure.
Source: https://platform.claude.com/docs/en/manage-claude/api-keys, section "Key expiration"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-055
Domain: Tools and MCP
Objective: 8.1
Select: 1
Q: Claude often calls a tool wrongly. Which change to its definition matters most?
A. A stricter list of required parameters
B. A place earlier in the list of tools
C. A shorter and more memorable name
D. A much more detailed description of what it does
Answer: D
Why: The description is the biggest factor in tool performance.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, section "Best practices for tool definitions"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-056
Domain: Tools and MCP
Objective: 8.1
Select: 1
Q: A request must make Claude call some tool, without naming which, on a model that supports it. Which tool_choice type?
A. auto
B. none
C. any
D. tool
Answer: C
Why: "any" forces a call and leaves the choice of tool open.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, section "Forcing tool use"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-057
Domain: Tools and MCP
Objective: 8.2
Select: 1
Q: An MCP server must expose a database schema as context the application can read. Which primitive fits?
A. A tool
B. A resource
C. A prompt
D. A sampling request
Answer: B
Why: Resources are read-only context.
Source: https://modelcontextprotocol.io/docs/learn/server-concepts, section "Core Server Features"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-058
Domain: Tools and MCP
Objective: 8.2
Select: 1
Q: A server wants to offer a reusable template that a user invokes on purpose. Which primitive fits?
A. A prompt
B. A tool
C. A resource template
D. A resource
Answer: A
Why: Prompts are user-controlled templates.
Source: https://modelcontextprotocol.io/docs/learn/server-concepts, section "User Interaction Model"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-059
Domain: Tools and MCP
Objective: 8.3
Select: 1
Q: A team needs Claude to follow its own report format, with a template and instructions, and no external system. Which mechanism fits?
A. A custom MCP server
B. A skill with supporting files
C. A PostToolUse hook
D. A custom subagent
Answer: B
Why: Instructions and templates are a skill's job; MCP is for connecting systems.
Source: https://code.claude.com/docs/en/skills, section "Add supporting files"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCDVF-S-060
Domain: Tools and MCP
Objective: 8.3
Select: 1
Q: Claude needs to query a company's ticket system that several AI applications should also reach. Which mechanism fits?
A. An MCP server for the ticket system
B. A CLAUDE.md section describing the ticket API
C. A skill holding a nightly export of the tickets
D. A custom slash command that pastes tickets in
Answer: A
Why: MCP is the standard way to connect external systems to many AI apps.
Source: https://code.claude.com/docs/en/mcp, section "Connect Claude Code to tools via MCP"
Support: direct
Checked: 2026-12-26
Status: ai-checked
