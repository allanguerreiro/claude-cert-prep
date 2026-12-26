# CCAR-F reserved mock

Unofficial, original questions. Not taken from the exam.

### CCARF-R-001
Domain: Agentic Architecture & Orchestration
Objective: 1.1
Q: A billing agent's loop treats any response as final unless it contains the word "searching". After a model update, many tasks end early. What is the durable fix?
A. End the loop only after a set number of seconds
B. Drive the loop from the response's stop reason
C. Add more trigger words to the list
D. Ask the model in the system prompt to always write "searching" before tools
Answer: B
Why: The stop reason is the structured signal; wording changes between models. Longer word lists and requested phrases stay fragile, and a timer is unrelated to completion.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "Quick reference"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-002
Domain: Agentic Architecture & Orchestration
Objective: 1.1
Q: A tool execution in an agent loop throws an exception. What should the program send back to the model?
A. Nothing at all, and simply call the model again with the history as it was before the tool call
B. A tool result for that call marked as an error, with what failed, so the model can decide what to do
C. A new user message saying everything went fine
D. The same tool call repeated by the program until it works
Answer: B
Why: The call needs a matching result, and an informative error lets the model adapt. Omitting it leaves an unanswered call, reporting success is false, and blind repetition may loop on a permanent failure.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling errors with is_error"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-003
Domain: Agentic Architecture & Orchestration
Objective: 1.1
Q: A team hard-codes the sequence "lookup customer, lookup order, refund" for every ticket, and questions about delivery dates trigger refund logic. What design is more appropriate?
A. Add another hard-coded branch for every kind of sentence that a customer could possibly write
B. Run the same sequence and discard unwanted results
C. Let the model choose tools from context, keeping code gates only for rules that must always hold
D. Remove the refund tool from the system
Answer: C
Why: Model-driven decisions handle varied requests, and gates protect critical rules. Exhaustive branching is unmaintainable, removing refunds breaks the service and discarding results still executes actions.
Source: https://www.anthropic.com/research/building-effective-agents, section "When (and when not) to use agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-004
Domain: Agentic Architecture & Orchestration
Objective: 1.2
Q: In a multi-agent system, subagents send messages directly to each other. Failures are hard to trace and errors are handled differently in each. What change addresses this?
A. Route communication through a coordinator that handles errors and collects results
B. Let each subagent keep a detailed private log of its failures inside its own context window
C. Add more subagents to cross-check the others
D. Give every subagent the same system prompt
Answer: A
Why: A hub gives one place for observability and error handling. Identical prompts or private context do not reveal the flow, and more agents add more paths.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-005
Domain: Agentic Architecture & Orchestration
Objective: 1.2
Q: Two research subagents return nearly the same articles. What should the coordinator improve?
A. Give each a distinct scope, such as different subtopics or source types
B. Deduplicate by asking the synthesis to ignore repeated articles and keep the prompts
C. Run them one after the other with identical prompts
D. Increase how many results each returns
Answer: A
Why: Partitioning the work prevents duplication at the source. Sequential identical prompts repeat it, later deduplication still pays for it and more results add more overlap.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Prompt engineering and evaluations for research agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-006
Domain: Agentic Architecture & Orchestration
Objective: 1.3
Q: A coordinator built with the Agent SDK is configured with subagent definitions but never delegates. Its `tools` option, which limits which built-in tools are available, lists only Read and Grep. What is missing?
A. The coordinator needs its own second copy of each data tool before it can hand work to others
B. Each subagent definition must include a fixed order number
C. The tool that spawns subagents must be among the available tools
D. The subagents must share the coordinator's system prompt
Answer: C
Why: Spawning is itself a tool (Agent, called Task in the exam guide) that must be available. Listing it in allowedTools only auto-approves it. Shared prompts, duplicate tools and ordering numbers do not enable delegation.
Source: https://code.claude.com/docs/en/agent-sdk/custom-tools, section "Configure allowed tools"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-007
Domain: Agentic Architecture & Orchestration
Objective: 1.3
Q: A subagent receives findings as one paragraph that mixes claims, URLs and dates, and it later attributes claims to the wrong sources. How should context be passed?
A. As a shorter paragraph without the URLs
B. In a structured form that keeps each claim with its source and date
C. As the complete raw web pages only, leaving out the findings extracted from them
D. In several messages, one sentence in each
Answer: B
Why: Separating content from metadata while keeping them linked preserves attribution. Removing URLs loses it, raw pages lose the analysis and splitting sentences does not add structure.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Long context prompting"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-008
Domain: Agentic Architecture & Orchestration
Objective: 1.5
Q: Company policy forbids refunds above a threshold without manager approval. Which implementation guarantees it?
A. A hook that checks the amount before the tool runs, denies large ones and points to escalation
B. A post-tool-use hook that logs large refunds for later audit
C. A checking subagent that the agent is told to consult whenever it has doubts about an amount
D. A system prompt stating the threshold twice
Answer: A
Why: Only a check before execution prevents the action. Prompts and optional checks are probabilistic, and logging afterwards records the violation without stopping it.
Source: https://code.claude.com/docs/en/hooks-guide, section "Structured JSON output"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-009
Domain: Agentic Architecture & Orchestration
Objective: 1.4
Q: An agent should be allowed to close an account only after an identity check has succeeded in the same conversation. Which precondition is sound?
A. Trusting the customer's statement that they were verified earlier
B. A prompt asking the model to keep track of whether it has already verified this customer
C. Listing the verification tool before the close tool
D. Code that rejects the close call unless the verification result for that customer is recorded
Answer: D
Why: State held and checked by code is deterministic. Memory in the prompt, tool order and customer claims are not proof.
Source: https://code.claude.com/docs/en/hooks-guide, section "Automate actions with hooks"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-010
Domain: Agentic Architecture & Orchestration
Objective: 1.6
Q: Before modifying an unfamiliar payments codebase, an agent is asked to "improve reliability". What should the first step be?
A. Add retries to every function
B. Start one subagent per file and let each change whatever it considers unreliable in that file
C. Map the structure and the critical paths, then propose a prioritised plan
D. Rewrite the module with the most lines
Answer: C
Why: Open-ended work starts with understanding and priorities. The others change code before knowing what matters.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-011
Domain: Agentic Architecture & Orchestration
Objective: 1.6
Q: A document pipeline always does the same stages: read metadata, extract fields, validate, enrich. Why is a fixed chain preferable to letting an agent plan each run?
A. Agents cannot call more than one tool in a run
B. A chain needs no validation
C. A chain gives each stage so little context that it cannot be distracted by the other stages
D. The steps are known in advance, so a chain is more predictable and easier to test
Answer: D
Why: Use adaptive decomposition only when the path depends on discoveries. Agents can call many tools, validation is still needed and starving stages is not a benefit.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Prompt chaining"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-012
Domain: Agentic Architecture & Orchestration
Objective: 1.6
Q: An agent finds, midway through adding tests, that a module calls an external payment API. What does adaptive decomposition mean here?
A. Restart the investigation and forget what was learned
B. Continue with the original list of subtasks and let the new tests call the real payment API
C. Abandon the whole task and report failure
D. Add a subtask to mock the dependency before writing those tests, and revise the plan
Answer: D
Why: Plans change with findings. Ignoring the dependency risks real calls, one dependency does not end the task and discarding knowledge wastes work.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-013
Domain: Agentic Architecture & Orchestration
Objective: 1.7
Q: A developer wants to keep the current investigation intact while trying a risky alternative that may pollute the context with a long dead end. What should they do?
A. Fork the session and explore the alternative in the branch
B. Close the session and start over
C. Explore it in the same session and ask to forget it afterwards
D. Ask the model to delete the dead-end messages from its memory once the attempt has been judged
Answer: A
Why: A fork isolates the experiment. A request to forget does not remove history, starting over loses the investigation and the model cannot delete its own context.
Source: https://code.claude.com/docs/en/agent-sdk/sessions, section "Continue, resume, and fork"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-014
Domain: Agentic Architecture & Orchestration
Objective: 1.7
Q: A named session from two weeks ago holds old test output and file contents, and much has changed. What is the most reliable way to continue the work?
A. Resume it and rely on the old output as current
B. Resume it and run every earlier command again in the same order before doing anything new
C. Fork it so the old results become fresh
D. Start a new session with a concise summary of the conclusions that still hold
Answer: D
Why: A clean start with curated facts avoids stale data. Relying on or replaying old results is error-prone, and a fork copies the same stale context.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.7
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-015
Domain: Agentic Architecture & Orchestration
Objective: 1.4
Q: A request mixes a password reset, which the agent can do, with a complaint about a legal matter, which policy assigns to humans. What is the best handling?
A. Escalate both and do nothing else
B. Handle the reset and ignore the complaint
C. Resolve the reset and escalate the legal part with a clear summary
D. Handle both, giving the best legal opinion available and noting that it is not binding
Answer: C
Why: Each item is treated by its own rule. Escalating everything delays easy help, giving legal opinions breaks policy and ignoring an issue fails the customer.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-016
Domain: Tool Design & MCP Integration
Objective: 2.1
Q: Two tools, analyze_content and analyze_document, have nearly identical descriptions, and the agent confuses them. One is meant only for web search results. What change is best?
A. Rename and redescribe it around web results, stating its inputs, outputs and limits
B. Keep both and tell the agent to pick either
C. Add a third tool that chooses between the two
D. Remove both descriptions so that the model has to decide from the two tool names alone
Answer: A
Why: Clear names and contracts remove the overlap. "Either" keeps the bug, no description is worse and a router tool adds another choice.
Source: https://www.anthropic.com/engineering/writing-tools-for-agents, section "Writing effective tools for agents — with agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-017
Domain: Tool Design & MCP Integration
Objective: 2.1
Q: After adding "always verify the customer before anything else" to the system prompt, the agent calls get_customer even for questions about opening hours. What explains it?
A. The wording created a strong association that triggers the tool when it is not needed
B. The model is unable to answer any question without first calling at least one of its tools
C. Opening hours are stored in the customer record
D. The tool description is too short to be used at all
Answer: A
Why: Prompt wording can steer tool use unintentionally. The tool is clearly being used, tool calls are optional by default and nothing suggests hours are customer data.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Tool usage"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-018
Domain: Tool Design & MCP Integration
Objective: 2.2
Q: A search tool finds no orders for a valid customer. How should it respond?
A. A successful result with an empty list
B. An error saying "search failed"
C. An error marked as retryable
D. A permission error
Answer: A
Why: No matches is a valid answer. Reporting it as an error makes the agent retry or escalate for nothing.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 2.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-019
Domain: Tool Design & MCP Integration
Objective: 2.2
Q: A subagent hits a brief network timeout calling a tool. What is the recommended handling?
A. Retry locally a limited number of times, then report to the coordinator with what was attempted
B. Abort the entire workflow at once
C. Retry forever inside the subagent
D. Return an empty result marked as success so that the coordinator can carry on without delay
Answer: A
Why: Local recovery handles transient faults without noise, and bounded retries end in an informative report. The others waste resources, lose work or hide the failure.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-020
Domain: Tool Design & MCP Integration
Objective: 2.2
Q: A tool receives a date as "next Friday" although it needs YYYY-MM-DD. Which error response helps the agent most?
A. A business error saying the operation is forbidden
B. A validation error naming the field, the expected format and that the call can be corrected
C. "Bad request"
D. A transient error asking the agent to wait a short while and then retry the very same call
Answer: B
Why: The agent can fix its input if told what is wrong. A vague message gives no clue, waiting does not fix format and the operation is not forbidden.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling errors with is_error"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-021
Domain: Tool Design & MCP Integration
Objective: 2.5
Q: You must find every use of a function that a wrapper module re-exports under two other names. Which approach is most complete?
A. Grep once for the original function name and treat the matches as the full list of uses
B. Identify all the exported names in the wrapper first, then Grep the codebase for each of them
C. Glob for files whose names contain the function name and read each of those files
D. Read every file in the repository from the top until no new uses seem to appear
Answer: B
Why: Aliases hide uses from a single search. Glob matches names of files, not calls, and reading everything exhausts context without a clear stopping point.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 2.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-022
Domain: Tool Design & MCP Integration
Objective: 2.3
Q: A service expects structured data from one of several extraction tools, but sometimes the model answers in plain text. With a model that supports it, which setting fixes this while letting the model pick the tool?
A. Tool choice "any"
B. Tool choice "auto"
C. Tool choice "none"
D. Forcing one named extraction tool
Answer: A
Why: "any" requires a tool call and leaves the selection open. "auto" allows text, "none" forbids tools and forcing a name removes the choice.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, section "Forcing tool use"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-023
Domain: Tool Design & MCP Integration
Objective: 2.4
Q: A developer wants to try an experimental MCP server without affecting teammates. Where should it be configured?
A. In the project's CLAUDE.md, with a note saying that the server is only experimental
B. In the project's .mcp.json
C. In their own ~/.claude.json, which is not shared
D. In the repository's CI workflow
Answer: C
Why: Both local scope (the default, suggested for experiments) and user scope are stored in that private file. Project files and CI affect others, and CLAUDE.md does not configure servers.
Source: https://code.claude.com/docs/en/mcp, section "Local scope"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-024
Domain: Tool Design & MCP Integration
Objective: 2.4
Q: Several MCP servers are connected, and the agent prefers the built-in Grep over a richer code-search tool from one server. What is the likely remedy?
A. Shorten the MCP tool's description to a single word
B. Improve the MCP tool's description to state what it offers that Grep cannot
C. Delete the built-in tools from the computer
D. Connect the same MCP server a second time so its tools appear more often in the list
Answer: B
Why: The model chooses by description. Removing built-ins is not needed or sensible, a duplicate connection adds noise and a shorter description gives less reason to choose it.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, section "Best practices for tool definitions"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-025
Domain: Tool Design & MCP Integration
Objective: 2.5
Q: To find all files whose names end in .test.tsx anywhere in the project, which built-in tool is the direct choice?
A. Read on the root folder
B. Glob with a matching pattern
C. Edit with a wildcard
D. Grep for the word "test" in files
Answer: B
Why: Glob matches paths by pattern. Grep searches contents, Read opens files and Edit changes them.
Source: https://code.claude.com/docs/en/tools-reference, section "Tools reference"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-026
Domain: Tool Design & MCP Integration
Objective: 2.5
Q: An agent must understand how a feature works in a large repository. Which strategy uses context best?
A. Run the application and guess from its output
B. Search for entry points, read the relevant files, then follow their imports and callers
C. Read only the names of the files and folders and infer the behaviour of the feature from them
D. Read every file before asking any question
Answer: B
Why: Incremental discovery loads what matters. Reading everything exhausts context, and names or output alone do not show how code works.
Source: https://code.claude.com/docs/en/common-workflows, section "Find relevant code"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-027
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: A root CLAUDE.md has grown to hundreds of lines covering testing, APIs and deployment, and is hard to maintain. What is a good reorganisation?
A. Turn every line into its own slash command
B. Move it to each developer's home folder
C. Delete everything except the first section and let Claude infer the other conventions
D. Split it into topic files under .claude/rules/ or imported files
Answer: D
Why: Modular topic files are easier to maintain. Deleting loses conventions, home folders stop sharing and commands are not how standing rules load.
Source: https://code.claude.com/docs/en/memory, section "Organize rules with .claude/rules/"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-028
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: In a monorepo, each package's CLAUDE.md should include only the standards that apply to it, without copying text. What helps?
A. Import the needed standard files with the @path syntax
B. Keep every standard in one root file and tell Claude which sections to skip in each package
C. Paste the same text into each file
D. Store the standards in a wiki that is not in the repository
Answer: A
Why: Imports reuse one source selectively. Copies drift, a monolith loads everything and an external page is not loaded.
Source: https://code.claude.com/docs/en/memory, section "Import additional files"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-029
Domain: Claude Code Configuration & Workflows
Objective: 3.3
Q: Terraform files live in several directories and need special conventions that should not load when editing other code. What should be written?
A. A user-level CLAUDE.md on the infrastructure lead's machine
B. A directory CLAUDE.md in the repository root
C. A rule file with paths matching the Terraform files
D. A note in the README
Answer: C
Why: Path frontmatter loads the rule only for matching files. A root file loads always, a README is not an instruction file and a user file is not shared.
Source: https://code.claude.com/docs/en/memory, section "Organize rules with .claude/rules/"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-030
Domain: Claude Code Configuration & Workflows
Objective: 3.2
Q: A developer likes a team skill but wants a stricter personal variant without affecting colleagues. What should they do?
A. Edit the shared skill and commit the change
B. Create it under ~/.claude/skills/ with a different name
C. Put the stricter variant in the project's CLAUDE.md with a note that only they should use it
D. Edit the shared skill and never pull again
Answer: B
Why: A personal skill with its own name stays private and distinct. Editing shared files affects others or diverges the clone, and CLAUDE.md is shared too.
Source: https://code.claude.com/docs/en/skills, section "Resolve skills that share a name"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-031
Domain: Claude Code Configuration & Workflows
Objective: 3.2
Q: A team wants developers who type their custom skill without arguments to see what input it expects. Which frontmatter field is for that?
A. context
B. allowed-tools
C. paths
D. argument-hint
Answer: D
Why: argument-hint shows the expected argument. context controls where the skill runs, allowed-tools concerns tool permission and paths scopes when something applies.
Source: https://code.claude.com/docs/en/skills, section "Frontmatter reference"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-032
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: Settings allow "Bash(git *)" and deny "Bash(git push *)". Claude tries to push. What happens?
A. It runs, because the allow rule appears broader
B. The result depends on the order in which the two rules happen to be typed in the settings
C. It is denied, because deny rules are evaluated before allow rules
D. It runs, because allow rules win over deny rules
Answer: C
Why: Deny is checked first. Breadth and typing order do not let an allow override a matching deny.
Source: https://code.claude.com/docs/en/permissions, section "Manage permissions"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-033
Domain: Claude Code Configuration & Workflows
Objective: 3.4
Q: A migration to a new library affects more than forty files, and the developer is worried that exploration output will exhaust the context. What combination is sensible?
A. Editing files one by one with no plan, compacting after each
B. Reading every one of the affected files into the main session and only then writing the plan
C. Direct execution on all files in one turn
D. Plan mode with exploration delegated to a subagent that returns a summary, then execution of the approved plan
Answer: D
Why: Planning covers the design risk and delegation protects context. Jumping in risks rework, loading everything exhausts context and editing blind gives no overall design.
Source: https://code.claude.com/docs/en/agent-sdk/subagents, section "Benefits of using subagents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-034
Domain: Claude Code Configuration & Workflows
Objective: 3.5
Q: Claude's implementation of a parser keeps failing edge cases. What iteration method gives it the clearest signal?
A. Say "it still does not work"
B. Ask for a completely different implementation each time until one happens to pass
C. Write tests with expected results first and feed back the failures
D. Ask Claude whether it thinks the code is correct
Answer: C
Why: Failing tests are concrete and repeatable. A vague complaint, random rewrites and self-assessment do not say what is wrong.
Source: https://code.claude.com/docs/en/best-practices, section "Write a specific prompt"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-035
Domain: Claude Code Configuration & Workflows
Objective: 3.5
Q: Three problems in a generated function interact: fixing one changes what the right fix for the others is. How should they be reported?
A. Only the most visible one
B. One at a time, waiting for each fix
C. Together in one detailed message
D. In three separate new sessions
Answer: C
Why: Interdependent problems are best solved with the whole picture. Sequential or separate fixes undo each other, and reporting one leaves the rest.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 3.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-036
Domain: Claude Code Configuration & Workflows
Objective: 3.6
Q: Automated reviews after each push keep repeating comments already posted. What should the pipeline provide?
A. The earlier findings, asking to report only new or still unresolved ones
B. The same prompt run in a fresh session with no history
C. A shorter diff, with some of the previously reviewed files removed from what is sent
D. A request to write fewer comments
Answer: A
Why: Knowing what was reported prevents duplicates. Removing files hides issues, a vague request drops good findings and a blank session repeats everything.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 3.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-037
Domain: Claude Code Configuration & Workflows
Objective: 3.6
Q: Automated code review flags generated files that the team never wants reviewed, while the same rules should not affect everyday coding sessions. Where should the instruction go?
A. In a comment at the top of each of the generated files
B. In REVIEW.md, which holds instructions used for code review only
C. In CLAUDE.md, which every session in the repository loads
D. In a developer's ~/.claude/CLAUDE.md on their own machine
Answer: B
Why: REVIEW.md scopes what review flags and skips. CLAUDE.md affects all work, a user file is not shared and comments are not configuration.
Source: https://code.claude.com/docs/en/code-review-customize, section "Customize Code Review"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-038
Domain: Claude Code Configuration & Workflows
Objective: 3.6
Q: An unattended review job must not run indefinitely or exceed a spending amount. Which options bound it?
A. --system-prompt and --append-system-prompt
B. --max-turns and --max-budget-usd
C. --output-format and --json-schema
D. --resume and --fork-session
Answer: B
Why: The first pair limits turns and spend. The others manage sessions, output shape and prompts.
Source: https://code.claude.com/docs/en/cli-reference, section "CLI flags"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-039
Domain: Prompt Engineering & Structured Output
Objective: 4.1
Q: A prompt asks Claude to "check that comments are accurate" and results are erratic. Which rewrite is strongest?
A. Check comments like a senior engineer would
B. Flag comments that you are sure are wrong
C. Check all of the comments very carefully and thoroughly, looking for any possible accuracy issue at all
D. Flag a comment only when it describes behaviour that contradicts the code, ignoring style and wording
Answer: D
Why: An explicit, testable criterion narrows the judgement. Care, certainty and personas leave "accurate" undefined.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Be clear and direct"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-040
Domain: Prompt Engineering & Structured Output
Objective: 4.1
Q: A reviewer labels similar bugs "critical" one day and "low" the next. What makes severity consistent?
A. A definition of each level with a concrete code example
B. Telling the model to be consistent
C. Using only two levels named high and low, with no definitions
D. Asking for a severity score from 1 to 100
Answer: A
Why: Shared definitions and examples anchor the scale. Fewer or more levels without meaning, and a plea for consistency, do not.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-041
Domain: Prompt Engineering & Structured Output
Objective: 4.2
Q: An agent mishandles ambiguous requests such as "my order is broken": sometimes it escalates, sometimes it refunds. What should the prompt include?
A. Every past support transcript the company has, so the model can find similar cases itself
B. A list of fifty forbidden words
C. A few examples of ambiguous requests with the right action and the reason
D. An instruction to use good judgement
Answer: C
Why: Targeted examples with reasoning teach how to decide. Word lists and "good judgement" do not, and dumping transcripts floods context without a clear lesson.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-042
Domain: Prompt Engineering & Structured Output
Objective: 4.3
Q: A downstream program crashes because the model sometimes adds a sentence before the JSON. What is the most dependable solution?
A. Add a script that strips whatever text appears before the first opening brace of the reply
B. Define a tool or output format with a JSON schema and read the structured result
C. Add "return only JSON" in capital letters
D. Ask the model to apologise when it adds text
Answer: B
Why: Schema-based output removes the free-text path. Emphasis is probabilistic, stripping breaks on braces in prose and apologies are still extra text.
Source: https://platform.claude.com/docs/en/build-with-claude/structured-outputs, section "When to use structured outputs"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-043
Domain: Prompt Engineering & Structured Output
Objective: 4.3
Q: An extraction schema must record monetary values and dates in one consistent form, and sources write them in many ways. Besides the schema, what should the prompt give?
A. A larger list of required fields
B. No instruction, because a strict schema normalises meaning
C. A request to copy the source text exactly into the number and date fields, unchanged
D. Explicit normalisation rules, such as ISO dates and a numeric amount with currency code
Answer: D
Why: Schemas fix types, not conventions. Copying raw text into numeric fields fails, strictness does not normalise meaning and more required fields are unrelated.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency, section "Specify the output format you want"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-044
Domain: Prompt Engineering & Structured Output
Objective: 4.4
Q: An invoice states a total of 150 while its lines add to 145. How can the output be designed to surface this?
A. Extract both the stated total and the computed total, with a flag when they differ
B. Adjust whichever line item is least legible so that the sum matches the stated total
C. Extract only the computed total
D. Extract only the stated total and trust it
Answer: A
Why: Recording both preserves evidence of the conflict. Choosing one hides it and altering lines falsifies data.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-045
Domain: Prompt Engineering & Structured Output
Objective: 4.4
Q: A team wants to learn why developers dismiss some automated findings. What should each finding record?
A. The code pattern that triggered it
B. Only the file name
C. A longer explanation in free prose
D. The time of day of the run
Answer: A
Why: Tracking the trigger pattern lets dismissals be grouped and criteria fixed. File names, timestamps and prose are hard to aggregate by cause.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-046
Domain: Prompt Engineering & Structured Output
Objective: 4.5
Q: A report on technical debt is needed every Monday morning from thousands of files, and cost matters. Which processing choice fits?
A. Batches submitted one hour before the deadline
B. Synchronous requests sent one file at a time, starting early on each Monday morning
C. A single request containing all files
D. Message Batches, submitted early enough to allow for the processing window
Answer: D
Why: The work is not urgent and batches are cheaper, but may take up to 24 hours. Morning synchronous calls cost more, one request cannot hold thousands of files and one hour is not a safe margin.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Batch limitations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-047
Domain: Prompt Engineering & Structured Output
Objective: 4.5
Q: Results must be ready 30 hours after documents arrive, and a batch can take up to 24 hours. What is the longest a document may wait before being submitted?
A. 24 hours
B. 12 hours
C. 6 hours
D. 30 hours
Answer: C
Why: 30 minus 24 leaves 6 hours of waiting. Longer waits can miss the deadline.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Batch limitations"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-048
Domain: Prompt Engineering & Structured Output
Objective: 4.5
Q: Before sending 100,000 documents to batch extraction with a new prompt, what is the prudent step?
A. Send everything and fix the prompt if results are bad
B. Split the job into ten batches with ten different prompts
C. Test with a single easy document
D. Refine the prompt on a representative sample and check the results
Answer: D
Why: A representative sample finds problems cheaply. A full run risks paying twice, one easy case proves little and mixed prompts give inconsistent data.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Best practices for effective batching"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-049
Domain: Prompt Engineering & Structured Output
Objective: 4.6
Q: A research tool must generate SQL and also have it reviewed for subtle errors. Which arrangement gives the more critical review?
A. The same conversation with extended thinking turned on
B. A second instance that receives the query and requirements but not the generation reasoning
C. Generating the query twice in one conversation
D. The same conversation, asked afterwards "are you sure this query has no subtle errors?"
Answer: B
Why: An independent reviewer is not anchored on the author's reasoning. The other options keep the same context.
Source: https://code.claude.com/docs/en/best-practices, section "Give Claude a check to run"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-050
Domain: Context Management & Reliability
Objective: 5.1
Q: An agent connected to many MCP servers reaches its context limit after only a few turns, although messages and results are short. What is a likely cause?
A. Short messages are expanded by the API before they are counted against the window
B. The model stores every earlier session and reloads it at the start of each new one
C. MCP tools keep their results in the window even when they were never called
D. The definitions of all the tools, sent with every request, take up much of the window
Answer: D
Why: Names, descriptions and schemas consume context on each request, so expose only what the task needs. The other mechanisms do not exist.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-051
Domain: Context Management & Reliability
Objective: 5.5
Q: An extraction model reports 0.9 confidence on fields that are wrong far more often than one time in ten. Before using confidence to skip human review, what should be done?
A. Ask the model in the prompt to be more honest about how confident it really is
B. Average the confidence of all the fields and use one threshold for each document
C. Raise the threshold to 0.99 for all fields and skip review for everything above it
D. Calibrate the review thresholds for each field against a labelled validation set
Answer: D
Why: Raw scores are not probabilities until checked against labels. A higher guess, a plea or an average does not measure real error rates.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-052
Domain: Context Management & Reliability
Objective: 5.2
Q: An agent's instructions say to escalate whenever the customer sounds angry. Simple cases flood the human queue while complex calm ones are missed. What criteria are better?
A. A higher threshold of anger from sentiment analysis before any conversation is escalated
B. The length of the first message
C. The model's own confidence on a scale of 1 to 10
D. An explicit request for a human, gaps or exceptions in policy and inability to make progress
Answer: D
Why: Mood, self-confidence and length do not measure case complexity; the listed triggers do.
Source: https://platform.claude.com/docs/en/about-claude/use-case-guides/customer-support-chat, section "Establish success criteria"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-053
Domain: Context Management & Reliability
Objective: 5.2
Q: A customer is upset about quality but has not asked for a person, and a replacement is within the agent's authority. What should the agent do first?
A. Offer the replacement right away without acknowledging the complaint, then close the ticket
B. Escalate immediately because the customer is upset
C. Acknowledge the frustration and offer the replacement, escalating if they then ask for a person
D. Keep refusing escalation even if they ask repeatedly
Answer: C
Why: Dissatisfaction is not a request for a human. Solve within authority, and respect the request if it comes.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-054
Domain: Context Management & Reliability
Objective: 5.6
Q: A synthesis agent turns quarterly revenue figures, news events and technical findings into flowing paragraphs, and readers cannot compare the numbers. What should the instructions say?
A. Convert every finding of every type into bullet points of the same maximum length
B. Render each content type suitably, such as tables for financial figures and prose for news
C. Remove the figures from the report and link to the original documents instead
D. Write longer paragraphs that repeat each number with more surrounding context
Answer: B
Why: Format should follow content. Uniform bullets or longer prose keep comparison hard, and removing figures loses the substance.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-055
Domain: Context Management & Reliability
Objective: 5.3
Q: One of four research areas could not be covered because a source was down. How should the final report treat it?
A. Omit the area without mentioning it
B. Fill the missing area from the model's general knowledge so that the report reads as complete
C. Deliver the report and state clearly which area is incomplete and why
D. Deliver nothing until all sources work
Answer: C
Why: Coverage notes keep the report useful and honest. Silent omission or filling misleads, and delivering nothing wastes the other three areas.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Basic hallucination minimization strategies"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-056
Domain: Context Management & Reliability
Objective: 5.6
Q: Two credible sources give different market shares, 12% from March and 8% from July, using different methods. What should the synthesis do?
A. Report both with source, date and method, and mark the disagreement
B. Keep only the more recent figure, since newer data should always replace older data
C. Keep the higher one
D. Average them to 10%
Answer: A
Why: Preserving attribution lets the reader judge. Averaging invents a figure and choosing one hides a conflict.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.6
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-057
Domain: Context Management & Reliability
Objective: 5.4
Q: A long refactoring session is filling with verbose command output, and the developer wants to keep working in it. Which action helps, and what is the risk?
A. Compact the conversation, which keeps every number exactly
B. Delete old commits from the repository's history so that there is less context for the session to carry
C. Compact the conversation, noting that exact details may be lost, so write critical values down first
D. Keep going, since old output is dropped without any effect
Answer: C
Why: /compact summarises, so precision can be lost. It is not exact, output does not vanish harmlessly and repository history is not context.
Source: https://code.claude.com/docs/en/how-claude-code-works, section "The context window"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-058
Domain: Context Management & Reliability
Objective: 5.4
Q: A multi-agent job that takes hours may crash. What makes it resumable?
A. Asking the model to remember the progress
B. Restarting the whole job from zero with the same prompts and hoping it does not crash again
C. Keeping everything only in the coordinator's context
D. Each agent saves its state to known files and the coordinator reads a manifest on restart
Answer: D
Why: Persisted state survives a crash. Context and model memory are lost with the process, and restarting repeats the work.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Production reliability and engineering challenges"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-059
Domain: Agentic Architecture & Orchestration
Objective: 1.5
Q: A support agent must send any refund over the limit to a person. A hook already blocks the call, but the agent then tells the customer the refund is impossible. What should the hook do?
A. End the whole session as soon as a large refund is attempted
B. Return a reason that directs the agent to the human escalation path
C. Silently return success so that the conversation is not interrupted
D. Lower the refund to the limit and let the call go through unnoticed
Answer: B
Why: Blocking should redirect to the right workflow. Faking success lies, changing the amount acts without approval and ending the session abandons the customer.
Source: https://code.claude.com/docs/en/hooks-guide, section "Structured JSON output"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-R-060
Domain: Prompt Engineering & Structured Output
Objective: 4.3
Q: An extraction schema requires a "warranty_months" number. Many product sheets do not mention a warranty, and the results show 12 for most of them. What is the right correction?
A. Set 12 as the documented default, since it is the most common warranty period
B. Add few-shot examples in which every product sheet states a warranty period
C. Allow null for the field and instruct that it is used when the sheet says nothing
D. Keep the field required and reject every record whose value happens to be 12
Answer: C
Why: A required number invites a plausible guess. Rejecting 12 discards true values, a documented default stores invented data and examples that always contain the value reinforce the habit.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked
