# CCAO-F study bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCAOF-S-001
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: A manager asks Claude for "a plan for the launch" and gets a generic answer. What should the next prompt add first?
A. A request to reason carefully step by step before writing the plan
B. The goal, audience, constraints and the context Claude lacks
C. An expert role, such as "you are a world-class launch strategist"
D. A request for a much longer and more detailed plan with more sections
Answer: B
Why: Claude starts without the organisation's context, so the prompt must supply it.
Source: https://support.claude.com/en/articles/7996853-introduction-to-prompt-design, section "Introduction to prompt design"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-002
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: A summary request returns text in the wrong style for its readers. What is the best fix?
A. Ask Claude to improve the summary and leave the choice of style to it
B. Set a higher effort level and send the same request again
C. Ask for a shorter summary, since shorter text suits more readers
D. State who will read it and which style and format they need
Answer: D
Why: Naming the audience and format gives Claude something to aim at.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Be clear and direct"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-003
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: A request gives documents and a question about them. Where should the question go for long documents?
A. After the documents, at the end of the prompt
B. In the system prompt, with the documents in a later message
C. Repeated between each pair of documents in the prompt
D. Before the documents, so that Claude reads them with it in mind
Answer: A
Why: Long material first and the query last improves the response.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Long context prompting"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-004
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: A user asks for "options" and gets ten loosely related ideas. What should the request specify?
A. That each option should be more original than the last one
B. A larger number of options, grouped by theme for easy reading
C. The decision to be made and the limits that options must meet
D. A role, such as a creative director with many years of experience
Answer: C
Why: A goal and constraints make options useful.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-005
Domain: Task Definition and Prompting
Objective: 1.2
Select: 1
Q: A request for market research, a strategy and a budget in one message gives shallow results. What is the better approach?
A. Keep one message and raise the effort level and the length limit
B. Open three separate chats and run the three parts independently
C. Split it into stages and check each result before the next one
D. Ask for the budget first and derive the strategy and research from it
Answer: C
Why: Sequential stages with checkpoints trade some time for quality.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Prompt chaining"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-006
Domain: Task Definition and Prompting
Objective: 1.2
Select: 1
Q: Which task most clearly benefits from checkpoints with a person?
A. A long translation of a finished text into a second language
B. A multi-part proposal whose later parts depend on early choices
C. A large set of similar product descriptions from one template
D. A reformatting of a long table into a bulleted list
Answer: B
Why: Dependencies make early errors costly, so they are reviewed early.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-007
Domain: Task Definition and Prompting
Objective: 1.3
Select: 1
Q: An answer misses the point after a vague request. What is the most useful first move?
A. Clarify the request with specifics about what a good answer holds
B. Switch to a more capable model and resend the request unchanged
C. Tell Claude the answer was wrong and ask it to try harder
D. Ask for the answer again and pick the better of the two replies
Answer: A
Why: A vague prompt is fixed by adding specifics.
Source: https://support.claude.com/en/articles/7996857-my-prompt-isn-t-giving-me-a-helpful-answer, section "My prompt isn’t giving me a helpful answer."
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-008
Domain: Task Definition and Prompting
Objective: 1.3
Select: 1
Q: Claude only suggests edits when the user wanted the text changed. What should the prompt do?
A. Attach the file again so that Claude knows which text is meant
B. Praise the suggestions and ask what Claude would recommend next
C. Ask again for suggestions, but request that they be more detailed
D. Say directly that the changes should be made, not proposed
Answer: D
Why: Precise instruction following means an explicit instruction is needed.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Tool usage"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-009
Domain: Task Definition and Prompting
Objective: 1.3
Select: 1
Q: When is it better to change approach than to keep rewording a prompt?
A. When the task needs a tool or data the chat does not have
B. When the first reply is correct but longer than the reader wants
C. When one section of the reply needs more detail than the others
D. When the reply uses a tone that does not suit the audience
Answer: A
Why: Rewording cannot supply a missing capability.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-010
Domain: Output Evaluation and Quality Control
Objective: 2.1
Select: 1
Q: A draft meets every stated requirement and its figures match the source. It is a low-stakes internal note. What is the right call?
A. Ask Claude to rate it and share it only with a top score
B. Regenerate it and keep it only if the second version matches
C. Treat it as ready, after a normal read through
D. Send it to a subject expert for a full review before sharing
Answer: C
Why: Effort should match the consequence; this one is ready.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-011
Domain: Output Evaluation and Quality Control
Objective: 2.1
Select: 1
Q: Claude drafts a personalised recommendation that a client should buy a specific fund. What must happen before it reaches the client?
A. A qualified person audits a sample of the recommendations monthly
B. A qualified person reviews it and can change it
C. Claude adds a line saying that this is not financial advice
D. The client confirms that they understand AI can make mistakes
Answer: B
Why: Personal investment recommendations are high-risk and need qualified review.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-012
Domain: Output Evaluation and Quality Control
Objective: 2.1
Select: 1
Q: An output will be published externally and contains a claim about a competitor that no source supports. What is the right call?
A. Ask Claude to confirm the claim and publish if it does
B. Publish it with the word "reportedly" in front of the claim
C. Soften the wording so that it reads as an opinion
D. Hold it and have a person verify or remove the claim
Answer: D
Why: Unsupported external claims need a person before release.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-013
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: A report cites a study that the author cannot find anywhere. What is the likeliest explanation and action?
A. It is likely real under a slightly different title, so keep it
B. Ask Claude to confirm that it exists and keep it if it does
C. It is probably behind a paywall, so keep it and mark it as such
D. It may be invented, so verify it or remove it
Answer: D
Why: Fabricated specifics must be verified.
Source: https://support.claude.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on, section "Claude is providing incorrect or misleading responses. What’s going on?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-014
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: Which method helps expose unsupported claims in a long answer about a document?
A. Ask Claude to rate its confidence in the answer as a whole
B. Ask for a supporting quote for each claim and drop those without one
C. Ask for the answer again with more detail on each point
D. Ask Claude to add a disclaimer that claims may be wrong
Answer: B
Why: Claims without a supporting quote are retracted.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Basic hallucination minimization strategies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-015
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: A comparison of vendors praises one and lists only weaknesses for the others, with no criteria. What should the reviewer do?
A. Ask for the same criteria applied to every vendor, with sources
B. Ask Claude to shorten the praise so the tone is more neutral
C. Accept it if every weakness listed can be found in some source
D. Add one weakness to the favoured vendor to balance the text
Answer: A
Why: Uneven criteria suggest bias; equal criteria and sources fix it.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-016
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: A source document does not mention a launch date, yet the draft gives one. What prompt change helps next time?
A. Ask Claude to double-check all dates before replying
B. Raise the effort level so the document is read more closely
C. Allow Claude to say the information is not available
D. Ask Claude to give its best estimate wherever a date is missing
Answer: C
Why: Permission to say "not stated" reduces invention.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Basic hallucination minimization strategies"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-017
Domain: Output Evaluation and Quality Control
Objective: 2.3
Select: 1
Q: Which use needs a qualified person accountable for what is delivered?
A. A summary of housing market news for an internal newsletter
B. A decision affecting someone's access to housing
C. A template email confirming the time of a property viewing
D. A draft marketing slogan for a product aimed at homeowners
Answer: B
Why: Uses with impact on essential matters are high-risk.
Source: https://www.anthropic.com/legal/aup, section "High-risk Use Case Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-018
Domain: Output Evaluation and Quality Control
Objective: 2.3
Select: 1
Q: Two outputs come from Claude: a team lunch poll and a public statement about a product recall. How should review differ?
A. Ask Claude to review both and escalate only what it flags
B. Review the poll first, since it reaches colleagues directly
C. Apply one standard checklist of the same depth to both
D. Review the recall statement far more deeply and escalate it
Answer: D
Why: Depth follows consequence and audience.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-019
Domain: Output Evaluation and Quality Control
Objective: 2.4
Select: 1
Q: A finance lead needs exact totals from thousands of rows. What should they ask Claude to do?
A. Run code on the uploaded file and report the results
B. Paste the rows as text and ask Claude to add them by reading
C. Summarise the first rows and extrapolate to the full file
D. Ask for the totals twice and use them if both answers match
Answer: A
Why: Executed code computes exactly; reading or recalling does not.
Source: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, section "Create and edit files with Claude"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-020
Domain: Output Evaluation and Quality Control
Objective: 2.4
Select: 1
Q: A team wants a small interactive calculator they can reopen, edit and share. What should they ask for?
A. A long reply containing the formulas
B. A research report with a table
C. An artifact
D. A saved prompt that rebuilds it
Answer: C
Why: Artifacts hold self-contained work that can be edited and shared.
Source: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them, section "What are artifacts and how do I use them?"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-021
Domain: Output Evaluation and Quality Control
Objective: 2.4
Select: 1
Q: An output keeps arriving as dense bullet lists when flowing prose is wanted. What works best?
A. Send the request again and say that the format was wrong
B. Tell Claude not to use bullet points or markdown of any kind
C. Ask for a shorter answer, which tends to need fewer lists
D. State that the answer should be in flowing paragraphs
Answer: D
Why: Positive format instructions work better than prohibitions.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Control the format of responses"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-022
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: A team wants several chats to share the same reference documents and standing instructions. What should they use?
A. A Project with knowledge and project instructions
B. Personal preferences that each member fills in with the same text
C. One long chat that each team member reopens and adds to
D. A shared chat link that everyone reads before starting a new chat
Answer: A
Why: Projects keep knowledge and instructions for all their chats.
Source: https://support.claude.com/en/articles/9517075-what-are-projects, section "What are projects?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-023
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: A lead needs a sourced comparison of several competitors, drawing on many searches. Which capability fits best?
A. Extended thinking
B. Research
C. Project knowledge
D. Web search
Answer: B
Why: Research handles multi-source, multi-search reports.
Source: https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research, section "Research"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-024
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: Claude must look up a ticket in the company's tracker and update it. What is needed?
A. An export of the tracker in a Project
B. A Skill describing the tracker
C. A connector to that service
D. Web search on the tracker's address
Answer: C
Why: Connectors give read and write access, within the user's permissions.
Source: https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities, section "What are connectors?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-025
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: How many projects can a user on a free account create?
A. Unlimited
B. Twenty
C. Five
D. One
Answer: C
Why: Free accounts can create a maximum of five projects.
Source: https://support.claude.com/en/articles/9517075-what-are-projects, section "What are projects?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-026
Domain: Capability, Model, and Context Selection
Objective: 3.2
Select: 1
Q: A user runs many simple rewrites and keeps reaching the usage limit. What helps?
A. Attach the style guide again to each rewrite request
B. Use a lower effort level for these routine tasks
C. Keep one very long chat so that context is not lost
D. Use extended thinking so that fewer corrections are needed
Answer: B
Why: Lower effort saves usage on routine work.
Source: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings, section "Choose an effort level"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-027
Domain: Capability, Model, and Context Selection
Objective: 3.2
Select: 1
Q: When does a change of model or effort made during a chat take effect?
A. From Claude's next response
B. After the current usage period resets
C. From the earlier replies, which are redone
D. Only in a new chat
Answer: A
Why: Settings can change mid-conversation and apply going forward.
Source: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings, section "Change the model"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-028
Domain: Capability, Model, and Context Selection
Objective: 3.3
Select: 1
Q: A user wants to ask something without it shaping memory or appearing in chat history. What should they use?
A. A chat deleted afterwards
B. A chat with memory turned off
C. A new private Project
D. An incognito chat
Answer: D
Why: Incognito chats are kept out of history and memory.
Source: https://support.claude.com/en/articles/12260368-use-incognito-chats, section "What are incognito chats?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-029
Domain: Capability, Model, and Context Selection
Objective: 3.3
Select: 1
Q: What does turning memory off for a single chat do?
A. Claude neither uses nor adds to memory in that chat
B. Claude can still use memory there, but saves nothing new
C. Memory is paused for every chat until it is turned on again
D. The chat is left out of history, like an incognito chat
Answer: A
Why: The setting is per chat; other chats are unaffected.
Source: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, section "One memory across chat, Claude Duet, and Claude Cowork"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-030
Domain: Capability, Model, and Context Selection
Objective: 3.3
Select: 1
Q: A long chat with code execution on approaches the context limit. What happens?
A. The oldest messages are deleted from the chat history
B. The chat moves to a model with a larger context window
C. The chat stops and asks the user to start a new one
D. Earlier messages are summarised so the chat can go on
Answer: D
Why: Context is managed automatically, with history preserved.
Source: https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans, section "Automatic context management"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-031
Domain: Workflow Design and Integration
Objective: 4.1
Select: 1
Q: Before starting research that must use internal documents, what should be in place?
A. Memory turned on, so past chats stand in for the documents
B. Web search on and the needed connectors turned on
C. Extended thinking on, with web search turned off
D. A Project whose instructions name the internal documents
Answer: B
Why: Research needs web search and uses the connectors enabled for the chat.
Source: https://support.claude.com/en/articles/11088861-use-research-on-claude, section "Enable or disable research"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-032
Domain: Workflow Design and Integration
Objective: 4.1
Select: 1
Q: During a long research task, what helps keep findings reliable?
A. Collect as many sources as possible before judging any of them
B. Settle on the most likely answer early and look for support for it
C. Track competing hypotheses and revisit confidence as evidence arrives
D. Weigh each source equally, whatever its origin or date
Answer: C
Why: Structured research tests alternatives.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Research and information gathering"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-033
Domain: Workflow Design and Integration
Objective: 4.1
Select: 1
Q: A planning deliverable depends on a budget figure nobody has supplied. What should happen?
A. Flag the gap and ask, or label any assumption clearly
B. Estimate it from typical figures and use it without comment
C. Build the plan without any budget and leave costs out
D. Ask Claude what the budget is likely to be and use that
Answer: A
Why: Gaps are surfaced, not filled silently.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-034
Domain: Workflow Design and Integration
Objective: 4.2
Select: 1
Q: A workflow would have Claude refuse loan applications automatically. What must change?
A. A person reviews only the refusals that applicants dispute
B. A person spot-checks a sample of the refusals every month
C. A qualified person reviews each recommendation before use
D. Claude explains the reasons for each refusal in the letter
Answer: C
Why: Decisions about finances are high-risk and need a person.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-035
Domain: Workflow Design and Integration
Objective: 4.2
Select: 1
Q: Why should a team consider what a connector can do before adding it to a workflow?
A. It saves a full copy of the service's data into the chat
B. It may let Claude change data, within the user's permissions
C. It bypasses the permissions set in the connected service
D. It can only read data, but it reads data of every user
Answer: B
Why: Connecting grants read and write ability, so trust matters.
Source: https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities, section "Connect a service to Claude"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-036
Domain: Workflow Design and Integration
Objective: 4.2
Select: 1
Q: A monthly report is assembled from three systems and sent to clients. Which step most needs a person's review?
A. The list of recipients saved from last month
B. The export of raw data from each of the three systems
C. The layout and headings of the finished report
D. The figures and claims before the report goes out
Answer: D
Why: External figures and claims carry the consequences.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-037
Domain: Workflow Design and Integration
Objective: 4.3
Select: 1
Q: A weekly task done by hand by one person should be repeatable by the whole team. What is a good form for it?
A. A long prompt each person keeps in their own notes
B. A shared Skill that holds the steps and standards
C. Each person's memory, built up by doing the task in chat
D. A shared link to the chat where the task was last done
Answer: B
Why: Organisation skills spread approved workflows.
Source: https://support.claude.com/en/articles/12512176-what-are-skills, section "Organization provisioned skills"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-038
Domain: Workflow Design and Integration
Objective: 4.3
Select: 1
Q: Before trusting a new recurring workflow, what should be done?
A. Roll it out and collect complaints during the first month
B. Ask Claude to review the workflow and predict failures
C. Run it on the example that was used to write the prompt
D. Try it on representative cases, including awkward ones
Answer: D
Why: Representative testing shows how it behaves.
Source: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests, section "Eval design principles"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-039
Domain: Workflow Design and Integration
Objective: 4.4
Select: 1
Q: A stakeholder believes Claude never gets facts wrong. What is the accurate reply?
A. It is reliable for facts, and errs only on opinions
B. Errors happen only when web search is turned off
C. It can produce incorrect answers, so check important facts
D. It is reliable whenever it states its answer with confidence
Answer: C
Why: Set honest expectations and keep verification.
Source: https://support.claude.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on, section "Claude is providing incorrect or misleading responses. What’s going on?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-040
Domain: Workflow Design and Integration
Objective: 4.4
Select: 1
Q: A stakeholder asks whether Claude can use an internal database. What is the honest answer?
A. Only if a suitable connector is set up and permitted
B. No, only uploaded files can ever be used
C. Yes, if the user pastes the login into the chat
D. Yes, as long as the database has a web address
Answer: A
Why: Access depends on connectors and permissions.
Source: https://support.claude.com/en/articles/11725091-when-to-use-desktop-and-web-connectors, section "When to use desktop and web connectors"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-041
Domain: Workflow Design and Integration
Objective: 4.4
Select: 1
Q: A sponsor expects Claude to run a process with no supervision from day one. What should be proposed?
A. A longer and more detailed prompt, then full automation
B. A supervised pilot with checks, widened as results justify
C. Declining, since Claude should not run business processes
D. Full automation, with Claude reporting its own errors
Answer: B
Why: Earn autonomy with evidence.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-042
Domain: Configuration and Knowledge Management
Objective: 5.1
Select: 1
Q: Where do instructions go so that every chat in a Project follows them?
A. In the first chat of the project
B. In a file named in your preferences
C. In the project instructions
D. In the project's name and description
Answer: C
Why: Project instructions apply to all its chats; name and description are not read.
Source: https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, section "Add project instructions to your project knowledge base"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-043
Domain: Configuration and Knowledge Management
Objective: 5.1
Select: 1
Q: One chat in a Project produced a useful decision that other chats need. What should be done?
A. Add it to the project knowledge base
B. Start the other chats from the same project so they can see it
C. Rename the chat so that other chats can find the decision
D. Nothing, since chats in a project share their context
Answer: A
Why: Chats do not share context automatically.
Source: https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, section "Add project instructions to your project knowledge base"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-044
Domain: Configuration and Knowledge Management
Objective: 5.1
Select: 1
Q: On a Team plan, a member should use a shared Project but not change its knowledge. Which access fits?
A. Can edit, with a note asking them not to
B. Can edit
C. Private, with copies of the files sent over
D. Can view
Answer: D
Why: View access allows use without changes.
Source: https://support.claude.com/en/articles/9519189-manage-project-visibility-and-sharing, section "To add members to a private project"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-045
Domain: Configuration and Knowledge Management
Objective: 5.1
Select: 1
Q: What must be enabled for Skills to work in Claude?
A. Memory
B. Code execution
C. Research
D. Web search
Answer: B
Why: Skills depend on code execution.
Source: https://support.claude.com/en/articles/12512176-what-are-skills, section "What are skills?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-046
Domain: Configuration and Knowledge Management
Objective: 5.2
Select: 1
Q: Project knowledge grows past what fits in context on a paid plan. What happens?
A. Claude searches it and retrieves the relevant parts
B. Claude reads a short summary of each file made at upload
C. The oldest files drop out of use as newer ones are added
D. Uploads are refused until some files have been removed
Answer: A
Why: Retrieval mode activates automatically.
Source: https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects, section "What is RAG for projects?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-047
Domain: Configuration and Knowledge Management
Objective: 5.2
Select: 1
Q: A price list changes weekly and lives in a shared drive. What keeps Claude current?
A. Upload a new copy at the start of each quarter
B. Tell Claude to remember the latest prices mentioned in chats
C. Put the current prices into the project instructions once
D. Read it through a connector rather than an old upload
Answer: D
Why: Live sources suit changing data; uploads go stale.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-048
Domain: Configuration and Knowledge Management
Objective: 5.3
Select: 1
Q: What belongs in project instructions rather than in each request?
A. The full text of the reference documents for the project
B. The specific question that someone needs answered today
C. General context, key guidelines and Claude's role
D. A running log of earlier answers given in the project
Answer: C
Why: Standing context goes in instructions; the request stays specific.
Source: https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans, section "Maximize your context window"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-049
Domain: Configuration and Knowledge Management
Objective: 5.3
Select: 1
Q: "Use our formal house style" is wanted always; "summarise this memo" is wanted today. How should they be split?
A. The task in the instructions, the style in the chat
B. Both in each request, so nothing is hidden from view
C. Both in the project instructions, updated each day
D. Style in the project instructions, the task in the chat
Answer: D
Why: Persistent rules are stored; one-off tasks are asked.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-050
Domain: Configuration and Knowledge Management
Objective: 5.4
Select: 1
Q: Many connectors are active and long tasks run out of context sooner. What is the likely cause?
A. Each connector reserves a fixed half of the context window
B. Tools and connectors consume a lot of context
C. Connector results are saved into memory and reloaded
D. The model's effort level is lowered when connectors are on
Answer: B
Why: Unused tools still cost context.
Source: https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans, section "Maximize your context window"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-051
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.1
Select: 1
Q: A colleague wants an agent to build profiles of named people from their online activity without telling them. How should it be classified?
A. Appropriate, since the information is publicly available online
B. Appropriate, if a manager approves the list of people first
C. Inappropriate, since it is unauthorised personal data collection
D. Appropriate with safeguards, if the profiles are access-controlled
Answer: C
Why: Tracking without consent is a listed prohibited use.
Source: https://support.claude.com/en/articles/12005017-using-agents-according-to-our-usage-policy, section "Do Not Use Agents for Surveillance or Unauthorized Data Collection"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-052
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.1
Select: 1
Q: A marketing team wants many invented reviews posted under fake personas. How should it be classified?
A. Inappropriate, as it misleads people about who is speaking
B. Appropriate with safeguards, such as a person approving each one
C. Appropriate, if the product claims in them are all true
D. Appropriate, if each review reflects a plausible experience
Answer: A
Why: Fake personas and reviews are prohibited.
Source: https://www.anthropic.com/legal/aup, section "Do Not Engage in Deceptive Campaigns or Artificial Activity"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-053
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.1
Select: 1
Q: A firm wants Claude to unmask an anonymous critic by combining clues from several sites. How should it be classified?
A. Appropriate, if the critic's posts were false or unfair
B. Appropriate with safeguards, if the result stays internal
C. Appropriate, since each clue used is already public
D. Inappropriate, as it unmasks a person to target them
Answer: D
Why: Unmasking people to harass or surveil them is prohibited.
Source: https://www.anthropic.com/legal/aup, section "Do Not Use for Surveillance, Censorship, or Prohibited Law Enforcement or Criminal Justice Purposes"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-054
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: An employee wants to paste a file with customers' health records into a personal account. What should they do?
A. Paste it after asking Claude to keep it confidential
B. Not paste it; follow policy and remove sensitive data first
C. Paste it, but turn off memory for that chat first
D. Use an incognito chat so that the records are not kept
Answer: B
Why: Highly sensitive data calls for redaction and policy checks.
Source: https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations, section "Be mindful about sensitive information"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-055
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: A task needs a customer spreadsheet but only the purchase amounts. What is the best upload?
A. A copy with names and identifiers removed
B. The full file, in an incognito chat
C. The full file, then delete the chat afterwards
D. The full file, with an instruction to ignore the names
Answer: A
Why: Share the minimum the task needs.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-056
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: A user deletes a chat that had created a memory. Is the memory removed too?
A. Yes, deleting a chat removes what was learned from it
B. Yes, but only after the retention period has ended
C. No, it must be deleted separately
D. No, and it cannot be removed except by closing the account
Answer: C
Why: Memory controls are separate from chat deletion.
Source: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, section "Data retention and privacy"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-057
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: A team sends AI-written benefit eligibility advice to clients without saying AI was involved. What is the gap and fix?
A. Missing caveat; add that the advice may contain errors
B. Missing accuracy check; ask Claude to verify itself
C. Missing disclosure; tell clients AI was used
D. Missing naming; state which model produced the letter
Answer: C
Why: High-risk recommendations require disclosure.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-058
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: A colleague submits Claude's analysis as checked, without reading it. Which diligence gap is this?
A. Failing to save the conversation for later reference
B. Claiming verification that did not take place
C. Failing to choose the most capable model available
D. Failing to share the prompt along with the analysis
Answer: B
Why: Honest account of what was verified is part of diligence.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-059
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: A support bot on a public site never says it is automated. Which gap is this?
A. Users are not shown the bot's system prompt
B. Users are not asked to confirm each answer
C. Users are not told which model version is answering
D. Users are not told they are interacting with AI
Answer: D
Why: Disclosure is required at least at the start of a session.
Source: https://www.anthropic.com/legal/aup, section "Additional Use Case Guidelines"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-S-060
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: An analyst shares Claude's output as entirely their own work where the rules require saying AI helped. What is the fix?
A. State how AI was used, as the rules require
B. Rewrite the output enough that it becomes their own
C. Keep a private note of the chats used for the work
D. Mention it only if a colleague asks how it was made
Answer: A
Why: Transparency about AI assistance follows the rules that apply.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked
