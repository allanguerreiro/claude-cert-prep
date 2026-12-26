# CCAR-F study bank

Unofficial, original questions. Not taken from the exam.

### CCARF-S-001
Domain: Agentic Architecture & Orchestration
Objective: 1.1
Q: A support agent built on the Messages API sometimes stops before finishing: it replies "Let me check that order" and the program ends, even though the same response contains a tool call. The loop exits whenever the response contains a text block. What should control the loop?
A. The stop reason: run the tools and continue while it is "tool_use", and finish on "end_turn"
B. A fixed number of iterations large enough for the longest ticket seen so far
C. A closing phrase such as "Task completed" that the system prompt asks the model to always write
D. The length of the text block, treating short texts as intermediate messages
Answer: A
Why: A response can carry text and a tool call at once, so only the stop reason says whether the model is waiting for a result. A magic phrase depends on the model writing it; a fixed count cuts long tasks or wastes turns; text length says nothing about completion.
Source: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons, section "tool_use"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-002
Domain: Agentic Architecture & Orchestration
Objective: 1.1
Q: In an agent loop, the program executes the requested tool and then calls the API again with only the original user message. The model keeps requesting the same tool. What is wrong?
A. The tool choice must be set to "none" after the first call to prevent repetition
B. The assistant turn with the tool call and the tool result were not appended to the history
C. The tool description is too long, so the model loses track of having already called that tool
D. The system prompt should state that each tool may be called only once
Answer: B
Why: The API keeps no state between requests, so without the call and its result the model sees the task as not started. Description length is unrelated; disabling tools would block legitimate later calls; a once-only rule cannot help a model that never saw the first call.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-003
Domain: Agentic Architecture & Orchestration
Objective: 1.3
Q: A research coordinator asks a synthesis subagent to "write the final report". The report ignores findings that the search subagents had returned to the coordinator. What is the cause?
A. Subagents do not see the coordinator's history, so the findings must be included in the delegation prompt
B. The synthesis subagent ran too soon after the searches and the shared memory was not yet updated
C. Subagents inherit only the last message of the parent, so the findings should have been sent at the end
D. The coordinator needs a higher output limit so that the findings propagate to children
Answer: A
Why: Each subagent starts with its own context. There is no shared memory to wait for, no inheritance of a last message, and the parent's output limit does not move data into a child.
Source: https://code.claude.com/docs/en/sub-agents, section "What loads at startup"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-004
Domain: Agentic Architecture & Orchestration
Objective: 1.3
Q: A coordinator needs three independent literature searches. It delegates one, waits for the result, then delegates the next, and latency is high. What is the best change?
A. Request all three subagents in a single coordinator response so they run in parallel
B. Let each subagent launch the next one when it finishes
C. Lower the output token limit of every subagent
D. Merge the three topics into a single subagent with one long prompt that covers all of them in one pass
Answer: A
Why: Independent tasks can be issued together in one turn. One combined subagent stays sequential and mixes contexts; chaining subagents keeps the wait and moves control away from the coordinator; a token limit truncates results without removing the sequence.
Source: https://code.claude.com/docs/en/agent-sdk/subagents, section "Subagents in the SDK"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-005
Domain: Agentic Architecture & Orchestration
Objective: 1.2
Q: A research coordinator sends every query through search, document analysis, synthesis and report writing. A request to reformat a paragraph the user pasted takes minutes. What should change?
A. Every subagent should be given a shorter system prompt so that the whole pipeline runs faster
B. The pipeline should run all four subagents in parallel for every query that arrives
C. The coordinator should pick which subagents to call according to what each query needs
D. The user should be asked to choose the subagents by name before sending each request
Answer: C
Why: Dynamic selection matches effort to the query. Shorter prompts still run needless stages, the stages depend on each other and users should not have to know the architecture.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Prompt engineering and evaluations for research agents"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-006
Domain: Agentic Architecture & Orchestration
Objective: 1.4
Q: A release agent must not publish a package unless the test run for that exact commit passed. The instruction is in its prompt, yet one release went out untested. What should be added?
A. A stronger sentence in the prompt saying that publishing without tests is strictly forbidden
B. A few-shot example in which the agent runs the tests and only then publishes the package
C. A summary step in which the agent reports after publishing whether it had run the tests
D. A gate in code that refuses the publish call without a recorded passing run for the commit
Answer: D
Why: Only a check before execution guarantees the order. Wording and examples are probabilistic, and a later report cannot undo a release.
Source: https://code.claude.com/docs/en/hooks-guide, section "Automate actions with hooks"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-007
Domain: Agentic Architecture & Orchestration
Objective: 1.5
Q: Three backend tools return dates as Unix timestamps, ISO strings and "Mar 5", and the agent sometimes compares them wrongly. Where is the most reliable place to normalise them?
A. A post-tool-use hook that converts every result to one format before the model reads it
B. A system prompt paragraph describing how to interpret each format
C. An extra conversion tool that the model can decide to call whenever it wants some date normalised
D. A final review pass that looks for date mistakes in the answer
Answer: A
Why: The hook acts on every result without depending on a model decision. Prompt guidance and review passes are probabilistic, and an optional conversion tool may simply not be called.
Source: https://code.claude.com/docs/en/agent-sdk/hooks, section "Outputs"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-008
Domain: Agentic Architecture & Orchestration
Objective: 1.4
Q: An agent escalates a billing dispute to a human who cannot see the chat transcript. What should the escalation carry?
A. A sentiment score and the sentence "please review this conversation"
B. Only the customer id, so the human can investigate without bias
C. A self-contained summary with customer and order ids, the problem, actions already taken, the amount and a recommended next step
D. The raw JSON of every tool result in the order received
Answer: C
Why: The human only has what is handed over. An id alone repeats the investigation, raw dumps bury the point, and a sentiment score refers to a conversation they cannot open.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-009
Domain: Agentic Architecture & Orchestration
Objective: 1.6
Q: A team asks Claude to add tests to a large legacy service nobody knows well. Which decomposition fits best?
A. Map the code first, prioritise by risk, and adjust the subtasks as dependencies are discovered
B. One subagent per directory, started before anything has been explored
C. One request containing the whole repository and asking for every missing test to be written at once
D. A fixed chain that writes tests file by file in alphabetical order
Answer: A
Why: The scope is unknown, so the plan must follow what is found. A fixed order ignores risk and hidden dependencies, one huge request dilutes attention, and splitting before exploring repeats work and misses cross-directory links.
Source: https://code.claude.com/docs/en/common-workflows, section "Work with tests"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-010
Domain: Agentic Architecture & Orchestration
Objective: 1.6
Q: Every pull request must be reviewed for style, security and test coverage, always in the same way. Which structure is the best fit?
A. A single prompt that asks for a complete review and nothing else
B. An agent that decides freely each time which concerns deserve attention
C. A fixed chain of focused passes, one per concern, with a final step that combines them
D. Forking the session once per changed line
Answer: C
Why: A predictable, repeated task suits prompt chaining. Free choice gives inconsistent coverage, a single broad prompt tends to shallow work, and forking per line is costly and solves nothing.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Prompt chaining"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-011
Domain: Agentic Architecture & Orchestration
Objective: 1.7
Q: An engineer finished a long analysis of a codebase and wants to compare two refactoring strategies, each starting from that same understanding, without one influencing the other. What should they use?
A. Compact the session and then ask for both strategies in one reply
B. Fork the session into two branches, one per strategy
C. Try both strategies one after the other in the same session
D. Start two empty sessions and describe the codebase again from the beginning in each one of them
Answer: B
Why: Forking keeps the shared analysis and lets the branches diverge. Sequential attempts contaminate the second, empty sessions lose the analysis, and one reply mixes the two lines of work.
Source: https://code.claude.com/docs/en/agent-sdk/sessions, section "Continue, resume, and fork"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-012
Domain: Agentic Architecture & Orchestration
Objective: 1.7
Q: A developer resumes yesterday's debugging session. Overnight, a colleague rewrote two of the files that were analysed. What is the soundest approach?
A. Resume and continue, because the session detects file changes by itself
B. Delete the changed files from disk and restore them from the old session
C. Resume and ask the model to ignore anything that might be outdated
D. Say which files changed so they are read again, or start fresh with a short summary if most findings are stale
Answer: D
Why: Old tool results stay in the history as if current. The session does not refresh them by itself, the model cannot guess what is stale, and restoring old content would destroy the colleague's work.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.7
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-013
Domain: Agentic Architecture & Orchestration
Objective: 1.4
Q: A customer writes: "My order arrived damaged, I was charged twice, and I need to change my address." How should the agent handle it?
A. Split the message into the separate issues, work each one, and answer them together
B. Escalate at once because more than one topic was raised
C. Handle only the first issue now and wait for the customer to raise the other two again later on
D. Choose the issue with the highest amount and close the ticket after it
Answer: A
Why: Multi-part requests should be decomposed and all resolved. Dropping items hurts first-contact resolution, the number of topics is not an escalation trigger, and closing early leaves problems open.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 1.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-014
Domain: Agentic Architecture & Orchestration
Objective: 1.2
Q: A coordinator receives a synthesis that is thin on one of the requested aspects. What should a well-designed orchestrator do?
A. Publish the report as it stands, since every one of the subagents has already had its turn once
B. Ask the synthesis subagent to make that section longer
C. Evaluate the gap and delegate a targeted follow-up search before synthesising again
D. Restart the whole research from the beginning with the same prompts
Answer: C
Why: An iterative refinement loop fills the specific gap. Publishing hides it, padding adds words without evidence, and a full restart repeats good work and is likely to reproduce the gap.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Architecture overview for Research"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-015
Domain: Agentic Architecture & Orchestration
Objective: 1.1
Q: An agent's loop has a safety cap of 25 iterations. What is the right role for that cap?
A. A replacement for checking the stop reason in the cases where some of the tools are slow to respond
B. A target the agent should always reach so answers are thorough
C. The main way to decide that the task is complete
D. A backstop against runaway loops, while normal completion comes from the stop reason
Answer: D
Why: Limits protect cost and safety. Using one as the completion signal truncates or pads work, and it neither replaces the stop reason nor is a goal.
Source: https://code.claude.com/docs/en/agent-sdk/agent-loop, section "Turns and messages"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-016
Domain: Agentic Architecture & Orchestration
Objective: 1.3
Q: A coordinator prompt lists twelve exact search steps. The search subagent follows them even when the first steps show they do not fit the question. How should the delegation be written?
A. Remove the subagent's tools so it cannot deviate
B. State the goal, the quality criteria and the constraints, and leave the approach to the subagent
C. Add many more steps that try to cover every situation the search subagent might possibly meet
D. Delegate one step at a time and approve each before the next
Answer: B
Why: Goal-oriented delegation lets the subagent adapt. Longer scripts stay rigid, step-by-step approval adds latency and overhead, and removing tools prevents the work.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Prompt engineering and evaluations for research agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-017
Domain: Tool Design & MCP Integration
Objective: 2.1
Q: A single process_document tool extracts figures, writes summaries and checks claims, chosen by a free-text "mode". The agent often picks the wrong mode. What is the best redesign?
A. Three separate tools, each with its own description and input and output contract
B. A second tool that guesses the mode from the conversation before each call
C. A longer list of example modes inside the description of the same single tool
D. A system prompt rule telling the agent to write the mode in capital letters
Answer: A
Why: Purpose-specific tools make the choice explicit and checkable. More examples or casing keep the ambiguity, and a guessing tool adds another point of failure.
Source: https://www.anthropic.com/engineering/writing-tools-for-agents, section "Choosing the right tools for agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-018
Domain: Tool Design & MCP Integration
Objective: 2.2
Q: A tool call fails and the MCP server answers only "Operation failed". The agent retries five times on what was a permission problem. What should the server return?
A. The same text followed by the server's full stack trace
B. An error flag with a category, whether a retry makes sense and a readable explanation
C. An empty successful result so the agent moves on
D. A success status with the word "failed" inside the data
Answer: B
Why: The agent needs to know the kind of failure to decide. Empty or successful results hide the failure, and a stack trace is noise that does not say whether to retry.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling errors with is_error"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-019
Domain: Tool Design & MCP Integration
Objective: 2.2
Q: A refund tool rejects a request because it exceeds the policy limit. How should the error be marked?
A. As a normal result with a refund of zero
B. As a transient error so the agent tries again later
C. As a business error that is not retryable, with an explanation the agent can give the customer
D. As a validation error that asks the agent to send the request again with a smaller refund amount
Answer: C
Why: Policy violations will fail again however often they are retried. Calling it transient causes loops, suggesting a smaller amount invites working around the policy, and a zero refund looks like success.
Source: https://modelcontextprotocol.io/specification/2025-11-25/server/tools, section "Error Handling"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-020
Domain: Tool Design & MCP Integration
Objective: 2.3
Q: One agent has 18 tools covering search, billing, deployment and reporting, and it often picks the wrong one. What is the best structural change?
A. Give every tool a shorter description to save context
B. Duplicate the most used tools so they are easier to find
C. Add an instruction to think carefully before choosing a tool
D. Split the work among role-specific agents, each with only the few tools it needs
Answer: D
Why: Many tools reduce selection reliability. Shorter descriptions make it worse, a general instruction does not remove the overlap, and duplicates add ambiguity.
Source: https://www.anthropic.com/engineering/writing-tools-for-agents, section "Choosing the right tools for agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-021
Domain: Tool Design & MCP Integration
Objective: 2.3
Q: A document-analysis subagent was given a general fetch_url tool and started browsing unrelated sites. What is the best fix?
A. Keep the general tool and add a firm "do not browse other sites" rule to the subagent's prompt
B. Replace it with a narrower tool that only loads and validates document URLs
C. Remove all tools and paste every document by hand
D. Raise the subagent's output limit so it finishes sooner
Answer: B
Why: A constrained tool makes the misuse impossible. A prompt ban is probabilistic, removing all tools breaks the job, and output limits do not govern browsing.
Source: https://code.claude.com/docs/en/sub-agents, section "Restrict which tools a subagent can use"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-022
Domain: Tool Design & MCP Integration
Objective: 2.4
Q: A team wants every developer to get the same GitHub MCP server when they clone the repository, without committing any token. What should they do?
A. Describe the server in CLAUDE.md and let Claude connect from the description
B. Commit .mcp.json containing one shared token for the whole team and rotate that token every month
C. Declare it in each developer's ~/.claude.json by sending the file around
D. Declare the server in the project's .mcp.json and reference the token as an environment variable
Answer: D
Why: Project scope is shared through version control and variable expansion keeps secrets out. Passing personal files around drifts, a committed token is exposed, and CLAUDE.md text does not configure a server.
Source: https://code.claude.com/docs/en/mcp, section "Environment variable expansion in .mcp.json"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-023
Domain: Tool Design & MCP Integration
Objective: 2.4
Q: An agent spends many calls listing projects and tables just to learn what data exists on an MCP server. What would help most?
A. Raise the maximum number of agent iterations
B. Ask every user to include the names of the relevant projects and tables in each of their requests
C. Expose a catalog of the available data as MCP resources
D. Add a tool that returns one random record at a time
Answer: C
Why: Resources give the agent a map without exploratory actions. Random records do not describe the structure, more iterations pay for the same exploration, and pushing the burden to users is fragile.
Source: https://modelcontextprotocol.io/docs/learn/server-concepts, section "Core Server Features"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-024
Domain: Tool Design & MCP Integration
Objective: 2.5
Q: You need to find every place in a repository that calls a function named calculateTax. Which built-in tool fits first?
A. Read, applied to each file in turn
B. Glob, which matches file names and paths
C. Grep, which searches file contents
D. Edit, using the function name as the match text
Answer: C
Why: The question is about content. Glob only looks at names, reading everything wastes context, and Edit changes files.
Source: https://code.claude.com/docs/en/tools-reference, section "Tools reference"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-025
Domain: Tool Design & MCP Integration
Objective: 2.5
Q: An Edit call fails because the text to replace appears three times in the file, only one occurrence should change, and no surrounding text makes it unique. What is a sensible fallback?
A. Read the file and write the corrected full content
B. Use Glob to narrow down which occurrence is meant
C. Delete the file and create it again from memory
D. Repeat the same Edit until it succeeds
Answer: A
Why: Read then Write is the reliable fallback. Repeating changes nothing, recreating from memory loses content, and Glob does not look inside files.
Source: https://code.claude.com/docs/en/tools-reference, section "Edit tool behavior"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-026
Domain: Tool Design & MCP Integration
Objective: 2.3
Q: In an extraction service, document metadata must always be extracted before any enrichment tool runs. With a model that supports forced tool use, what guarantees the first step?
A. Set the tool choice of the first request to the metadata tool by name
B. Set the tool choice to "any" on the first request, with every extraction and enrichment tool defined
C. Ask in the system prompt for the metadata tool to be used first
D. Leave the tool choice on "auto" and list the metadata tool first
Answer: A
Why: Forcing a named tool guarantees which one is called. Order in the list and prompt requests are only hints, and "any" guarantees some tool, not that one.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, section "Forcing tool use"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-027
Domain: Tool Design & MCP Integration
Objective: 2.4
Q: A team needs a standard integration with a popular issue tracker. What should they consider first?
A. Writing a server from scratch so every detail is under control
B. Having the agent scrape the tracker's web pages with shell commands
C. Pasting issues into the prompt by hand each day
D. An existing, maintained MCP server for that tracker, building their own only for team-specific workflows
Answer: D
Why: Existing servers cover standard needs with less to maintain. Custom code is justified for unique workflows; scraping is brittle and manual pasting does not scale.
Source: https://code.claude.com/docs/en/mcp, section "Connect Claude Code to tools via MCP"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-028
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: A new team member says Claude Code ignores the project's coding standards, although they work for everyone else. The standards live in the lead's ~/.claude/CLAUDE.md. What is the fix?
A. Move them to the project's CLAUDE.md, which is versioned with the repository
B. Move them into a skill in the lead's personal skills folder, so that Claude can load them on demand
C. Ask the new member to restate the standards in every prompt
D. Increase the new member's context window
Answer: A
Why: User-level files apply to one person only. Restating is error-prone, a personal skill is still personal, and context size has nothing to do with a file the person does not have.
Source: https://code.claude.com/docs/en/memory, section "Choose where to put CLAUDE.md files"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-029
Domain: Claude Code Configuration & Workflows
Objective: 3.3
Q: Database migration files live inside many services and must never drop a column without a two-step plan. How should Claude receive that guidance only when working on migrations?
A. A section in the root CLAUDE.md that every session loads whatever files it is editing
B. A skill that each developer has to remember to invoke before editing a migration
C. A rule file in .claude/rules/ whose paths pattern matches migration files in any service
D. A CLAUDE.md written separately in one of the services and referenced by the others
Answer: C
Why: A path pattern follows the files wherever they are. The root file always loads, one service's file does not apply elsewhere and manual invocation is easy to miss.
Source: https://code.claude.com/docs/en/memory, section "Organize rules with .claude/rules/"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-030
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: A developer's Claude Code follows a convention in one repository folder but not another, and nobody knows which instruction files are being loaded. What should they do first?
A. Run /context all and check which files appear under Memory files
B. Ask Claude to promise that it will follow the convention from now on
C. Raise the output token limit so that longer instructions can be applied
D. Delete every CLAUDE.md and rewrite the conventions from the beginning
Answer: A
Why: /context all lists the memory files actually loaded, so the cause can be diagnosed; /memory opens and edits them, including locations that do not exist yet. Deleting destroys information, a promise changes nothing and output limits do not load files.
Source: https://code.claude.com/docs/en/memory, section "Claude isn't following my CLAUDE.md"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-031
Domain: Claude Code Configuration & Workflows
Objective: 3.2
Q: A codebase analysis skill prints pages of output that crowd out the rest of the conversation. Which frontmatter setting addresses this?
A. argument-hint, so it asks for a smaller folder
B. context: fork, so it runs in an isolated subagent context
C. A longer description, so it is invoked less often
D. allowed-tools, listing only read tools
Answer: B
Why: Forked context keeps verbose work out of the main session. The hint is autocomplete text, the tool list is about permissions, and the description only affects when it is chosen.
Source: https://code.claude.com/docs/en/skills, section "Types of skill content"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-032
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: A rule says Claude must never read the .env file. Where should it be enforced?
A. A comment at the top of the .env file
B. A sentence in CLAUDE.md asking it not to
C. A few-shot example in a skill showing a refusal
D. A deny permission rule in the settings file
Answer: D
Why: A prohibition needs enforcement before the tool runs. Instructions, examples and comments are guidance, and the comment would even require reading the file.
Source: https://code.claude.com/docs/en/permissions, section "Read and Edit"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-033
Domain: Claude Code Configuration & Workflows
Objective: 3.1
Q: A team wants the formatter to run after every file edit, without relying on the model remembering. What should they configure?
A. A clear instruction in CLAUDE.md telling Claude to run the formatter after each file it edits
B. A PostToolUse hook matching the edit and write tools
C. A slash command that developers run at the end of the day
D. A permission allow rule for the formatter command
Answer: B
Why: A hook runs on each matching event. An instruction may be skipped, a manual command is not automatic, and an allow rule permits the command without ever running it.
Source: https://code.claude.com/docs/en/hooks-guide, section "Auto-format code after edits"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-034
Domain: Claude Code Configuration & Workflows
Objective: 3.4
Q: A new export feature could use a message queue or a scheduled job, each needing different infrastructure and changes in many modules. How should Claude Code start?
A. By implementing the queue directly, switching later if problems appear
B. By writing both versions in full and keeping whichever compiles first
C. With direct execution and very detailed instructions for one of the two
D. In plan mode, comparing both approaches against the codebase before editing
Answer: D
Why: Competing architectures with multi-file impact call for planning. The others commit to or build a design before it has been examined.
Source: https://code.claude.com/docs/en/common-workflows, section "Plan before editing"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-035
Domain: Claude Code Configuration & Workflows
Objective: 3.4
Q: A bug report has a clear stack trace pointing to a missing null check in one function. What is the proportionate approach?
A. Delegate the investigation to several parallel subagents
B. Produce a written architecture plan for the whole module before touching the function at all
C. Fork the session to compare several redesigns
D. Make the change directly and run the relevant test
Answer: D
Why: A small, well-understood fix does not need planning overhead, forks or parallel agents.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 3.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-036
Domain: Claude Code Configuration & Workflows
Objective: 3.5
Q: Claude keeps transforming input data in slightly wrong ways despite a long prose description of the format. What usually helps most?
A. Repeating the description with stronger wording
B. Two or three concrete input and expected output examples, including an edge case
C. Splitting the long description into many shorter sentences with headings and bullet points
D. Asking Claude to be more careful
Answer: B
Why: Examples remove the ambiguity that prose leaves. Emphasis, requests for care and rephrasing keep the same room for interpretation.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-037
Domain: Claude Code Configuration & Workflows
Objective: 3.5
Q: Before building a caching layer in an unfamiliar domain, a developer wants to surface questions they have not thought of, such as invalidation and failure behaviour. What should they ask Claude to do?
A. Write the documentation first and code afterwards without discussion
B. Implement the simplest possible cache first and revisit the design after production incidents
C. Generate three implementations and pick one at random
D. Interview them with questions before implementing
Answer: D
Why: The interview pattern brings out design decisions early. The other options postpone or skip them.
Source: https://code.claude.com/docs/en/best-practices, section "Brainstorm with Claude first"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-038
Domain: Claude Code Configuration & Workflows
Objective: 3.6
Q: A CI review must keep Claude Code's built-in behaviour and also enforce one extra rule about logging personal data. Which option fits?
A. --append-system-prompt with the extra rule
B. --output-format json with no other change
C. --max-turns set to one for the whole run
D. --system-prompt with only the extra rule
Answer: A
Why: Appending adds to the default prompt. --system-prompt replaces it, a turn limit only bounds the run and the output format carries no rule.
Source: https://code.claude.com/docs/en/cli-reference, section "CLI flags"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-039
Domain: Claude Code Configuration & Workflows
Objective: 3.6
Q: A pipeline must turn review findings into inline pull request comments. Which output setup is most dependable?
A. JSON output format together with a JSON schema for the findings
B. A request in the prompt to "answer in JSON if possible"
C. Plain text parsed with regular expressions
D. Markdown tables requested in the prompt and then converted into comments by a custom script
Answer: A
Why: A schema gives validated structure for the script. Free text, polite requests and table parsing break when wording varies.
Source: https://code.claude.com/docs/en/headless, section "Get structured output"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-040
Domain: Prompt Engineering & Structured Output
Objective: 4.1
Q: A code review prompt says "report only important issues" and still produces many style nitpicks. What is the best revision?
A. Limit the response to 100 words
B. Ask for a confidence number from 1 to 10 on each finding and drop anything that scores below 9
C. List which categories to report and which to skip, with a short code example of each
D. Add "be very conservative"
Answer: C
Why: Concrete categories replace a vague judgement. "Conservative" is equally vague, self-rated confidence is poorly calibrated, and a length limit cuts real findings too.
Source: https://code.claude.com/docs/en/code-review-customize, section "Example REVIEW.md"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-041
Domain: Prompt Engineering & Structured Output
Objective: 4.1
Q: Developers started ignoring an automated reviewer because one category, "possible performance problem", is mostly wrong. Security findings are accurate. What should be done now?
A. Keep every category switched on so that no real problem is ever missed by the reviewer
B. Temporarily disable the noisy category while improving its criteria
C. Disable the whole reviewer until every category is perfect
D. Show a warning that some findings may be wrong
Answer: B
Why: False positives in one category erode trust in all of them. Keeping them continues the damage, switching off everything loses the good security findings, and a warning does not reduce noise.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-042
Domain: Prompt Engineering & Structured Output
Objective: 4.2
Q: An extraction prompt handles tables well but returns empty fields when the same data appears in running prose. What is the most effective addition?
A. An instruction to never return empty fields
B. A larger output token limit
C. Making every field of the schema required so the model cannot leave any of them empty
D. A few examples showing correct extraction from differently structured documents
Answer: D
Why: Few-shot examples teach the model to generalise across formats. Banning empties and requiring fields push it to invent values, and output size is not the issue.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-043
Domain: Prompt Engineering & Structured Output
Objective: 4.3
Q: An invoice schema marks purchase_order_number as a required string. Invoices without one come back with plausible but invented numbers. What should change?
A. Add a regular expression the number must match
B. Ask the model to invent numbers with a recognisable prefix
C. Make the field optional or nullable and say to use null when it is absent
D. Keep retrying the extraction until the number returned no longer looks like it was invented
Answer: C
Why: Required fields pressure the model to fill them. A pattern only makes inventions look right, retries cannot find absent data, and marked inventions are still false data.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-044
Domain: Prompt Engineering & Structured Output
Objective: 4.3
Q: With strict JSON schema output, an extracted invoice is valid JSON, but the line items do not add up to the total. What does this show?
A. JSON cannot represent decimal amounts reliably enough for invoices
B. The schema needs many more required fields before the totals can be expected to agree
C. Schemas guarantee structure, not meaning, so a separate semantic check is needed
D. Strict mode was not actually enabled
Answer: C
Why: Valid structure can hold wrong values. Strict mode explains the valid JSON, not the arithmetic; more required fields do not add them up; and the format is not the cause.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-045
Domain: Prompt Engineering & Structured Output
Objective: 4.3
Q: A classification schema has the categories bug, feature and docs. Some tickets fit none and get forced into "bug". What is the best change?
A. Add "other" with a free-text detail field, and "unclear" for ambiguous cases
B. Add fifty narrow categories to cover every possibility
C. Remove the enum and accept any string
D. Tell the model to skip any ticket that does not clearly fit one of the three categories
Answer: A
Why: An escape value keeps the data honest and extensible. Free strings lose consistency, skipping loses tickets, and a huge enum is hard to choose from.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-046
Domain: Prompt Engineering & Structured Output
Objective: 4.4
Q: Validation rejects an extraction because a date is in the wrong format. What should the retry request contain?
A. The same request sent again unchanged, since results can vary from one attempt to the next
B. Only the sentence "that was wrong, try again"
C. The original document, the failed extraction and the specific validation error
D. The schema alone, without the document
Answer: C
Why: Specific feedback guides the correction. A bare retry or unchanged request gives nothing to fix, and without the document there is nothing to extract from.
Source: https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, section "Handling errors with is_error"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-047
Domain: Prompt Engineering & Structured Output
Objective: 4.4
Q: A required value is not in the source document at all; it lives in a contract that was never provided. Validation keeps failing. What should the system do?
A. Retry with higher temperature until a value passes
B. Stop retrying, mark the value as missing and get the other document or a person
C. Loosen validation so any invented value is accepted
D. Ask the model to estimate from similar contracts it may know
Answer: B
Why: No retry can extract what is not there. The other options manufacture data.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-048
Domain: Prompt Engineering & Structured Output
Objective: 4.5
Q: An enrichment step needs Claude to call your own lookup function (a client tool), read the result and then finish the record. Why can this not run as one request in the Message Batches API?
A. A batch request cannot run a tool midway and continue with its result
B. Batch requests are not allowed to include any tool definitions
C. Batch results cannot be linked to the records they came from
D. Batches only accept documents that are shorter than one page
Answer: A
Why: A batch request cannot wait for your code to run a client tool and send the result back; server tools, by contrast, do run inside a batch. Tools can be defined, custom_id links results and there is no one-page limit.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "What can be batched"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-049
Domain: Prompt Engineering & Structured Output
Objective: 4.5
Q: A batch of 1,000 documents finishes with 30 failures due to length. What should be resubmitted?
A. All 1,000 documents again, so that every result comes from exactly the same run and prompt
B. Only the 30 failed documents, identified by custom_id, after splitting them
C. The 30 failures unchanged, several times
D. Nothing, since 97% success is enough
Answer: B
Why: custom_id allows targeted resubmission with a changed strategy. Reprocessing everything wastes money, unchanged inputs fail again, and dropping documents is not a fix.
Source: https://platform.claude.com/docs/en/build-with-claude/batch-processing, section "Prepare and create your batch"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-050
Domain: Prompt Engineering & Structured Output
Objective: 4.6
Q: The same session that wrote a module is asked to review it and finds nothing. Why is an independent instance likely to do better?
A. It can read the files faster and more completely, because it starts with an empty context
B. It is always a larger model
C. It does not carry the reasoning that justified the original choices
D. It has permission to edit more files
Answer: C
Why: The author session tends to confirm its own decisions. Model size, permissions and reading speed are not what makes a fresh reviewer critical.
Source: https://code.claude.com/docs/en/best-practices, section "Give Claude a check to run"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-051
Domain: Prompt Engineering & Structured Output
Objective: 4.6
Q: An automated reviewer produces more findings than the team can check by hand. Which addition helps route human attention?
A. A second run of the same prompt, keeping every finding that appears in either run
B. A verification pass that reports a confidence with each finding, calibrated against past human verdicts
C. A request in the prompt to report only findings the model considers important
D. A rule that shows the team only the first ten findings produced by each review
Answer: B
Why: Confidence per finding, calibrated on real outcomes, supports routing. Cutting at ten is arbitrary, a union grows the list and "important" is undefined.
Source: https://code.claude.com/docs/en/code-review, section "Code Review"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-052
Domain: Context Management & Reliability
Objective: 5.1
Q: After many turns, a support conversation is summarised and the agent starts saying "a refund of around 90 dollars" for an 89.99 refund, with the date forgotten. What design prevents this?
A. Ask the customer to repeat the details when needed
B. Store the important numbers only in the very first message and trim the middle of the history
C. Summarise more often so each summary is shorter
D. Keep ids, amounts and dates in a facts block that is sent with every request and never summarised
Answer: D
Why: Exact facts must live outside lossy summaries. More summarising loses more, asking again hurts service, and trimming gives no guarantee the first message stays or is updated.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Compaction"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-053
Domain: Context Management & Reliability
Objective: 5.1
Q: An order lookup returns 45 fields, and the agent needs five. Long sessions become unreliable. What is the best change?
A. Move the lookup to the end of every conversation
B. Call the lookup twice so the model sees the data again
C. Ask the model to ignore the other 40 fields
D. Trim each result to the relevant fields before it enters the context
Answer: D
Why: Trimming saves context and reduces noise. Repeating doubles the problem, ignored fields still occupy space, and ordering the call does not shrink it.
Source: https://www.anthropic.com/engineering/writing-tools-for-agents, section "Choosing the right tools for agents"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-054
Domain: Context Management & Reliability
Objective: 5.6
Q: A synthesis merges findings from several subagents, and the final report states figures that nobody can trace to a document. What should the subagents have been required to return?
A. A single overall confidence score for the whole set of findings they produced
B. The list of search queries they ran, in the order in which they ran them
C. A fluent summary of everything they read, written in the style of the final report
D. Each claim paired with its source, the relevant excerpt and the publication date
Answer: D
Why: Claim-source mappings survive merging and allow checking. Fluent summaries lose attribution, and queries or one score do not say where a figure came from.
Source: https://www.anthropic.com/engineering/built-multi-agent-research-system, section "Architecture overview for Research"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-055
Domain: Context Management & Reliability
Objective: 5.2
Q: A customer says: "I want to talk to a person." The agent could probably solve the issue. What should it do?
A. Reply that automated help is faster
B. Ask why before deciding
C. Solve the issue first and then offer a human
D. Hand over to a human now, with a summary
Answer: D
Why: An explicit request for a human is honoured immediately. Delaying, questioning or persuading ignores it.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-056
Domain: Context Management & Reliability
Objective: 5.2
Q: A customer asks to match a competitor's price. The policy covers only price changes on the company's own site. What should the agent do?
A. Refuse and close the ticket as out of policy
B. Escalate, because the policy does not address the request
C. Apply the discount to keep the customer happy
D. Invent a partial discount as a compromise
Answer: B
Why: Gaps in policy are for humans. Granting or inventing discounts creates policy, and closing treats silence as a decision.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-057
Domain: Context Management & Reliability
Objective: 5.2
Q: A search for "Maria Silva" returns three customer accounts. What should the agent do before looking at any order?
A. Use the first result returned
B. Pick the account with the most recent activity
C. Ask for another identifier, such as email or order number
D. Show the order history of all three so the customer can choose
Answer: C
Why: Guessing can act on the wrong account, and showing other people's data is a privacy breach.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-058
Domain: Context Management & Reliability
Objective: 5.3
Q: A search subagent times out. It reports "no results" to the coordinator, and the report states that no research exists on the topic. What went wrong?
A. The timeout value was too generous
B. An access failure was reported as a valid empty result
C. The report format lacked a conclusion section
D. The coordinator should not have used a subagent for searching
Answer: B
Why: "Could not search" and "found nothing" call for different decisions. Delegation and report format are not the cause, and a shorter timeout would not fix the false message.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-059
Domain: Context Management & Reliability
Objective: 5.4
Q: During a long codebase investigation, answers start referring to "the usual repository pattern" instead of the classes found earlier. What helps?
A. Disable every form of summarisation and never clear anything from the conversation history
B. Record key findings in a scratchpad file and consult it, delegating noisy exploration to subagents
C. Ask the model to sound more specific
D. Keep reading more files into the same context
Answer: B
Why: This is context degradation. Durable notes and isolated exploration keep specifics available; more reading worsens it, tone requests do not restore facts and a context that only grows eventually fills.
Source: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents, section "Context engineering for long-horizon tasks"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCARF-S-060
Domain: Context Management & Reliability
Objective: 5.5
Q: An extraction system reports 97% overall accuracy, and the team wants to remove human review. What should be checked first?
A. How many documents were processed per hour
B. Whether the 97% figure is higher than the figure the same system reported in the previous month
C. Accuracy by document type and by field, with sampling of high-confidence results
D. Whether the model says it is confident
Answer: C
Why: An average can hide a type that fails often. A trend, self-report or throughput does not show where errors concentrate.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161298/Claude_Certified_Architect_-_Foundations_Exam_Guide_v1.2.pdf, task statement 5.5
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked
