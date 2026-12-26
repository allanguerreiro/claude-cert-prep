# CCAO-F reserved bank

Original questions. Status `ai-checked`: written by AI from the cited page, not yet reviewed by a person.

### CCAOF-R-001
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: Which way of thinking about Claude helps when writing a work request?
A. As a colleague who carries what you told it into every later chat
B. As a newly hired contractor who needs specific instructions
C. As a search tool that works best with a few precise keywords
D. As a domain expert who can infer the company's habits from the topic
Answer: B
Why: A contractor is capable but lacks context, so instructions must be specific.
Source: https://support.claude.com/en/articles/7996853-introduction-to-prompt-design, section "Introduction to prompt design"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-002
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: An instruction says "never use jargon", and Claude still slips. Which rewrite tends to work better?
A. List every technical word that the reply is not allowed to contain
B. Ask Claude to use less jargon than it did in the last reply
C. State the ban again in capitals at the start and end of the prompt
D. Explain why: the readers are new staff who would not follow it
Answer: D
Why: A reason lets Claude generalise the instruction.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Add context to improve performance"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-003
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: A team wants replies in a house format that is hard to describe. What helps most?
A. A few examples of replies written in that format
B. A statement that the house format must be followed exactly
C. A detailed list of adjectives describing the tone and layout
D. The name of the house style, so that Claude can apply it
Answer: A
Why: Examples show format better than description.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Use examples effectively"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-004
Domain: Task Definition and Prompting
Objective: 1.1
Select: 1
Q: Answers must rely only on an attached policy. What should the prompt say?
A. Use the document first and fill small gaps from general knowledge
B. Quote the document where possible and estimate the rest
C. Use only the document, and say when it does not answer
D. Read the document carefully and answer every question confidently
Answer: C
Why: Restricting sources and permitting "not found" avoids invention.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Advanced techniques"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-005
Domain: Task Definition and Prompting
Objective: 1.2
Select: 1
Q: A long report is drafted in stages. Where should a person check the work?
A. In one thorough review of the finished report before it is delivered
B. At points between stages, before errors carry into later ones
C. By asking Claude at the end of each stage whether it is satisfied
D. At the outline only, since later stages follow from an approved outline
Answer: B
Why: Gates between steps catch problems before they propagate.
Source: https://www.anthropic.com/research/building-effective-agents, section "Workflow: Prompt chaining"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-006
Domain: Task Definition and Prompting
Objective: 1.2
Select: 1
Q: For a complex analysis, what may be asked of Claude before the final answer?
A. To state how confident it is, without checking against anything
B. To rewrite the answer in a shorter form before giving it
C. To ask a second time whether the question was understood
D. To check its work against the stated criteria
Answer: D
Why: A self-check against criteria catches errors.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices, section "Prompt for better reasoning"
Support: partial
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-007
Domain: Task Definition and Prompting
Objective: 1.3
Select: 1
Q: A long chat has drifted: early wrong assumptions keep shaping the answers despite corrections. What is the best move?
A. Ask Claude to ignore everything said earlier and continue in this chat
B. Raise the effort level so that Claude weighs the corrections more
C. Start a new chat with a clear brief that states the right facts
D. Keep correcting in the same chat, restating the right facts each time
Answer: C
Why: Restarting removes the stale context that keeps steering the replies.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-008
Domain: Task Definition and Prompting
Objective: 1.3
Select: 1
Q: The same prompt gives a good draft for one product and a poor one for another. What should be checked first?
A. Whether the second case is missing information the first one had
B. Whether a second attempt with the same prompt would also come out poor
C. Whether the prompt has grown too long for the second product
D. Whether the second product needs a more capable model than the first
Answer: A
Why: Differences in supplied context are the likely cause.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-009
Domain: Task Definition and Prompting
Objective: 1.3
Select: 1
Q: A prompt has failed three times for the same reason. What is the sensible next step?
A. Conclude that the task is beyond the model and do it by hand
B. Add several general instructions about quality and care
C. Find what it fails to say and change that before retrying
D. Send it again at a higher effort level and compare the replies
Answer: C
Why: Diagnose the gap, then change the prompt.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 1.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-010
Domain: Output Evaluation and Quality Control
Objective: 2.1
Select: 1
Q: A draft answers the question but skips a constraint the requester gave. How should it be judged?
A. It is ready, because the main question has been answered
B. It is ready, with a note that one constraint was left out
C. It should be discarded and the whole task done by hand
D. It needs revision before anyone relies on it
Answer: D
Why: A missed requirement means revision.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-011
Domain: Output Evaluation and Quality Control
Objective: 2.1
Select: 1
Q: What should a user do before acting on high-stakes advice from Claude?
A. Scrutinise it and not rely on Claude as the only source
B. Ask Claude to confirm that the advice is correct, then act
C. Regenerate the advice and act if both versions agree
D. Act on it if it comes with a clear explanation of the reasoning
Answer: A
Why: The help centre says to scrutinise high-stakes advice.
Source: https://support.claude.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on, section "Claude is providing incorrect or misleading responses. What’s going on?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-012
Domain: Output Evaluation and Quality Control
Objective: 2.1
Select: 1
Q: What is the first thing to compare an output against?
A. A second output from Claude for the same request
B. The requirements and sources of the request
C. The best earlier output produced for a similar task
D. The reviewer's own idea of how it should have been written
Answer: B
Why: Quality is judged against requirements and sources.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-013
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: An answer built on web search looks right. What should the reader still do?
A. Check that each cited link opens, without reading the page
B. Ask Claude whether the sources support the answer
C. Open the cited sources and check what they really say
D. Rely on it, since web search results come with citations
Answer: C
Why: Sources may hold context the synthesis left out.
Source: https://support.claude.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on, section "Claude is providing incorrect or misleading responses. What’s going on?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-014
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: Running the same question several times gives three different dates. What does this suggest?
A. The differences are normal variation and do not matter
B. The date is unreliable and needs independent checking
C. The date from the run at the highest effort can be trusted
D. The date given most often across the runs can be trusted
Answer: B
Why: Inconsistency across runs is a warning sign.
Source: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations, section "Advanced techniques"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-015
Domain: Output Evaluation and Quality Control
Objective: 2.2
Select: 1
Q: A summary states a total of 480 units, but the table in the same answer adds to 430. What should happen?
A. Recompute from the source data and correct the answer
B. Ask Claude which of the two is right and use that figure
C. Trust the table and publish it without looking at the source
D. Delete the total and leave readers to add up the table
Answer: A
Why: Internal inconsistency must be resolved against the source.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-016
Domain: Output Evaluation and Quality Control
Objective: 2.3
Select: 1
Q: A person receives advice produced from a high-risk AI recommendation. What must they be told?
A. How confident the model was in the recommendation
B. Which company and model produced the recommendation
C. The prompt and data that were used to produce it
D. That AI was used to produce it
Answer: D
Why: Disclosure of AI use is required; naming the model is not.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-017
Domain: Output Evaluation and Quality Control
Objective: 2.3
Select: 1
Q: Which of these is support work that is not itself a high-risk recommendation?
A. Suggesting a dose to a patient, with a note to see a doctor
B. Sending loan refusals drafted by AI after a sample check
C. Advising a tenant what their legal rights are in an eviction
D. Internal drafting that a qualified person will finalise
Answer: D
Why: Internal drafts and analysis are outside the requirement.
Source: https://www.anthropic.com/legal/aup, section "AI Recommendations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-018
Domain: Output Evaluation and Quality Control
Objective: 2.3
Select: 1
Q: Who should a draft contract clause go to before use?
A. A second AI chat asked to check the first one's clause
B. A person qualified to judge it, given the legal stakes
C. A colleague who has used similar wording in past projects
D. No one, provided the clause follows a standard template
Answer: B
Why: Legal consequence calls for qualified review.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-019
Domain: Output Evaluation and Quality Control
Objective: 2.4
Select: 1
Q: A user wants a working spreadsheet with formulas, not a description of one. What applies?
A. Claude can describe the formulas, but cannot produce the file
B. Claude can create the file only through a spreadsheet connector
C. Claude can create the file when code execution is on
D. Claude can create the file, but only for users on paid plans
Answer: C
Why: File creation is available on all plans once enabled.
Source: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, section "Create and edit files with Claude"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-020
Domain: Output Evaluation and Quality Control
Objective: 2.4
Select: 1
Q: When does Claude tend to make an artifact rather than replying inline?
A. When content is substantial, self-contained and reusable
B. Whenever the user's question runs to more than one paragraph
C. When the answer depends on the earlier turns to make sense
D. Whenever the reply contains any code, however short it is
Answer: A
Why: The criteria are size, self-containment and reuse.
Source: https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them, section "What is an artifact?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-021
Domain: Output Evaluation and Quality Control
Objective: 2.4
Select: 1
Q: An executive needs the gist of a twelve-page analysis before a meeting. What is the best adaptation?
A. The full analysis with the key sentences highlighted
B. A one-page brief with the decision, key figures and risks
C. A slide for each page, keeping all of the detail
D. A short note saying the analysis is attached and worth reading
Answer: B
Why: Format follows the audience and purpose.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 2.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-022
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: A question needs one quick fact that changed recently, such as last night's result. Which capability fits?
A. Web search
B. Research
C. Extended thinking
D. A Project with uploaded results
Answer: A
Why: A quick current fact needs search, not a long research run.
Source: https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research, section "Web search"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-023
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: A team wants Claude to follow the same branded report procedure whenever it is relevant, in any chat. What fits?
A. A saved prompt that members paste in
B. A Project that holds one past report
C. A custom Skill
D. Memory of the last report made
Answer: C
Why: A Skill packages a repeatable procedure that loads when relevant.
Source: https://support.claude.com/en/articles/12512176-what-are-skills, section "What are skills?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-024
Domain: Capability, Model, and Context Selection
Objective: 3.1
Select: 1
Q: Which task calls for code execution rather than a plain reply?
A. Drafting a friendly reply to a customer complaint
B. Summarising the main argument of a short article
C. Explaining how compound interest works in general
D. Cleaning a large spreadsheet and charting the result
Answer: D
Why: Data work benefits from executed code.
Source: https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, section "Create and edit files with Claude"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-025
Domain: Capability, Model, and Context Selection
Objective: 3.2
Select: 1
Q: A hard analysis gets shallow answers at a low setting. What is the first adjustment?
A. Raise the effort level and accept that it takes longer
B. Ask for a longer answer while keeping the effort level low
C. Turn on web search, although the question needs no new facts
D. Start a new chat and send the same request at the same setting
Answer: A
Why: More effort buys thoroughness at the cost of time and usage.
Source: https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings, section "Choose an effort level"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-026
Domain: Capability, Model, and Context Selection
Objective: 3.2
Select: 1
Q: A user selects a small model and then starts a research run. Which model does the research use?
A. The selected model, with a second model checking it
B. A model set by the research feature, whatever was selected
C. The model the user selected, at a higher effort level
D. Whichever model was used for the previous research run
Answer: B
Why: Research runs on its own model, which affects cost and behaviour.
Source: https://support.claude.com/en/articles/11088861-use-research-on-claude, section "Which model does research use?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-027
Domain: Capability, Model, and Context Selection
Objective: 3.2
Select: 1
Q: Which choice makes a user reach the usage limit sooner?
A. Turning off tools that the task does not need
B. Using a smaller model at a low effort level
C. Longer chats, heavier features and higher effort
D. Starting a new chat for each unrelated topic
Answer: C
Why: Length, features, model and effort all consume usage.
Source: https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work, section "What are usage limits?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-028
Domain: Capability, Model, and Context Selection
Objective: 3.3
Select: 1
Q: Which statement about incognito chats is correct?
A. They are kept in history, but hidden from the sidebar
B. They can use existing memory, but do not add to it
C. They are deleted from all systems as soon as they are closed
D. They are still retained for a period despite not being in history
Answer: D
Why: Not saved to history does not mean not retained.
Source: https://support.claude.com/en/articles/12260368-use-incognito-chats, section "What are incognito chats?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-029
Domain: Capability, Model, and Context Selection
Objective: 3.3
Select: 1
Q: Where does memory created inside a Project belong?
A. To that Project, not shared with other projects
B. To the whole account, available equally in every project
C. To the single chat in which it was first mentioned
D. To the project's knowledge base as an editable file
Answer: A
Why: Project memory is scoped to the project.
Source: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, section "Project memory"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-030
Domain: Capability, Model, and Context Selection
Objective: 3.3
Select: 1
Q: What is the difference between usage limits and length limits?
A. One caps the size of a single reply, the other the files per chat
B. One resets every five hours and the other resets every week
C. One applies to chat and the other only to Claude Code
D. One caps how much you use over time, the other one chat's size
Answer: D
Why: Usage is a time budget; length concerns a conversation's size.
Source: https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work, section "What are usage limits?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-031
Domain: Workflow Design and Integration
Objective: 4.1
Select: 1
Q: What should an end-to-end research deliverable begin with?
A. The broadest possible search, narrowing the question afterwards
B. The question, the decision it serves and the sources that count
C. A working conclusion that the searches will then set out to support
D. A full outline of the report, with the sections already filled in
Answer: B
Why: Scope and purpose come before gathering.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-032
Domain: Workflow Design and Integration
Objective: 4.1
Select: 1
Q: A research report is drafted. What completes the run before it is delivered?
A. Shortening it so that there are fewer claims to be challenged
B. Asking Claude to confirm that all of its citations are accurate
C. Checking key claims against sources and stating open gaps
D. Confirming that every section has at least one source link
Answer: C
Why: Verification and stated limits complete the deliverable.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-033
Domain: Workflow Design and Integration
Objective: 4.1
Select: 1
Q: An analysis deliverable rests on a data export. What should be confirmed first?
A. That the export opens without any error message
B. That the export is complete, current and the right one
C. That the chart types for the report have been chosen
D. That Claude says it can read the file format
Answer: B
Why: Inputs are checked before analysis.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-034
Domain: Workflow Design and Integration
Objective: 4.2
Select: 1
Q: Which step is safest to let Claude perform on its own?
A. Sorting incoming feedback into themes for later reading
B. Issuing refunds below a set amount to customers who ask
C. Removing duplicate records from the live customer database
D. Sending first replies to customer complaints by email
Answer: A
Why: Reversible, low-consequence work suits execution; the rest needs people.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-035
Domain: Workflow Design and Integration
Objective: 4.2
Select: 1
Q: A user connects a drive. Can Claude then read a file that the user cannot open?
A. Yes, if a colleague with access has connected the drive
B. Yes, but it may only summarise the file, not quote it
C. Yes, once an administrator has added the connector
D. No, it inherits the user's own permissions
Answer: D
Why: Permissions carry over from the source system.
Source: https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities, section "What are connectors?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-036
Domain: Workflow Design and Integration
Objective: 4.2
Select: 1
Q: In a drafting workflow, which part should a person keep?
A. Gathering the background material for the draft
B. Checking the draft against a supplied style guide
C. The final decision and accountability for what is sent
D. Turning rough notes into a first outline
Answer: C
Why: Judgment and accountability stay with people.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-037
Domain: Workflow Design and Integration
Objective: 4.3
Select: 1
Q: What must a turned-over workflow include so that others can own it?
A. The final prompt, with an example of a good output
B. A link to the chats in which it was first worked out
C. The name of its author, to contact when it fails
D. Its steps, inputs, checks and who handles exceptions
Answer: D
Why: Ownership needs documented steps, checks and escalation.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-038
Domain: Workflow Design and Integration
Objective: 4.3
Select: 1
Q: How can an organisation give every member the same approved skill?
A. Each member recreates it from a written description
B. Pasting the skill's text into organisation instructions
C. An owner provisions it for the organisation
D. A member shares a chat in which the skill was used
Answer: C
Why: Owners provision organisation-wide skills.
Source: https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization, section "Provision and manage skills for your organization"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-039
Domain: Workflow Design and Integration
Objective: 4.3
Select: 1
Q: A repeatable workflow produces a weekly summary. What keeps it dependable over time?
A. Asking Claude to flag its own drift each week
B. A named owner and a periodic check of sample outputs
C. A check of the output whenever someone complains
D. A prompt that is never changed once it has worked
Answer: B
Why: Ownership and sampling catch drift.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-040
Domain: Workflow Design and Integration
Objective: 4.4
Select: 1
Q: A manager asks why Claude gave outdated information. What is a correct explanation?
A. Its training may not include the most recent information
B. Memory overrides newer facts with older ones
C. The effort level was too low to recall recent events
D. The chat was long, so newer facts were pushed out
Answer: A
Why: Training data has a cutoff; search helps with recent facts.
Source: https://support.claude.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on, section "Claude is providing incorrect or misleading responses. What’s going on?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-041
Domain: Workflow Design and Integration
Objective: 4.4
Select: 1
Q: How should reliability be explained for a task Claude has not been tested on?
A. As high, if Claude says that it can do it
B. As similar to its reliability on related tasks
C. As unknown until tried on real examples with review
D. As whatever public model benchmarks suggest
Answer: C
Why: Claims about reliability need evidence from testing.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 4.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-042
Domain: Configuration and Knowledge Management
Objective: 5.1
Select: 1
Q: A user puts key facts in a Project's description and Claude ignores them. Why?
A. Claude has no access to the name or description
B. Descriptions are only read once the project has been shared
C. Project knowledge takes priority and overrides the description
D. The description is read only by the first chat in the project
Answer: A
Why: Facts belong in instructions or knowledge.
Source: https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, section "How to create a project"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-043
Domain: Configuration and Knowledge Management
Objective: 5.1
Select: 1
Q: A member can edit a shared Project. What can they change?
A. Other members' private chats in the project
B. The organisation's memory and data settings
C. The billing and seats of the organisation
D. Its instructions and knowledge
Answer: D
Why: Edit access covers instructions, knowledge and membership.
Source: https://support.claude.com/en/articles/9519189-manage-project-visibility-and-sharing, section "To add members to a private project"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-044
Domain: Configuration and Knowledge Management
Objective: 5.2
Select: 1
Q: A team repeatedly pastes the same manual into new chats. What is better?
A. Save the manual's text in the project's description
B. Upload it once to a Project's knowledge base
C. Ask Claude to memorise the manual from a single paste
D. Keep one long chat that begins with the manual pasted in
Answer: B
Why: Knowledge is reused across the Project's chats.
Source: https://support.claude.com/en/articles/9517075-what-are-projects, section "Project knowledge"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-045
Domain: Configuration and Knowledge Management
Objective: 5.2
Select: 1
Q: Which habit helps Claude find the right material in a large Project?
A. Merge all documents into a single large file
B. Upload scanned images rather than text files
C. Give files clear names that describe their content
D. Name files with a date and number scheme only
Answer: C
Why: Descriptive names aid retrieval.
Source: https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects, section "Use clear, descriptive filenames"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-046
Domain: Configuration and Knowledge Management
Objective: 5.2
Select: 1
Q: An outdated policy file in a Project causes wrong answers. What is the fix?
A. Raise the effort level so that Claude compares the two
B. Upload the new version and keep the old one for reference
C. Add an instruction to prefer whichever file is longer
D. Replace it with the current version and remove the old
Answer: D
Why: Conflicting or stale knowledge must be removed.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-047
Domain: Configuration and Knowledge Management
Objective: 5.3
Select: 1
Q: A user wants every chat, in any Project or none, to use their preferred tone. Where should that go?
A. In their personal preferences or instructions for Claude
B. In the instructions of each project they own
C. In the knowledge base of a shared project
D. In the first message of one long-running chat
Answer: A
Why: Account-wide preferences apply everywhere; project instructions do not.
Source: https://support.claude.com/en/articles/10185728-use-claude-s-personalization-features, section "Choose the right feature"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-048
Domain: Configuration and Knowledge Management
Objective: 5.3
Select: 1
Q: Why can a procedure in a Skill cost less context than the same text in standing instructions?
A. It runs outside the model and uses no context at all
B. It is loaded only when relevant to the task
C. It is cached, so it is never counted a second time
D. It is compressed into fewer tokens than plain text
Answer: B
Why: Progressive disclosure loads what the task needs.
Source: https://support.claude.com/en/articles/12512176-what-are-skills, section "How do skills work?"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-049
Domain: Configuration and Knowledge Management
Objective: 5.4
Select: 1
Q: A Project's answers got worse right after its instructions were rewritten. What should be checked first?
A. Whether the knowledge files have grown past context limits
B. Whether users have started phrasing their questions badly
C. The new instructions, by comparing with the old ones
D. Whether the model was changed in the menu by each user
Answer: C
Why: Change the suspect layer back and compare.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-050
Domain: Configuration and Knowledge Management
Objective: 5.4
Select: 1
Q: Answers cite an old figure although the instructions are correct. Which layer should be inspected?
A. The knowledge files and other sources Claude reads
B. The effort level, which should be raised for accuracy
C. The model setting, which should be made more capable
D. The project instructions, which should be rewritten
Answer: A
Why: The stale data is likely in knowledge, not instructions.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 5.4
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-051
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.1
Select: 1
Q: A public chatbot built on Claude greets customers with a human name. What is required?
A. State it in the website's terms of service
B. Disclose to users that they are talking with AI
C. Disclose it only if a customer asks about it
D. Nothing, as long as its answers are accurate
Answer: B
Why: Consumer-facing agents must disclose AI interaction.
Source: https://www.anthropic.com/legal/aup, section "Additional Use Case Guidelines"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-052
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.1
Select: 1
Q: Claude helps summarise general public health guidance for internal reading. How should it be seen?
A. Inappropriate, because Claude may not discuss health topics
B. Appropriate only if published with a disclosure to patients
C. High-risk, needing a clinician to sign off each summary
D. Appropriate, with normal checking of the content
Answer: D
Why: Internal summarising is not a high-risk recommendation.
Source: https://www.anthropic.com/legal/aup, section "AI Recommendations"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-053
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.1
Select: 1
Q: A use case is legitimate but handles personal data. How should it be classified?
A. Appropriate with safeguards such as minimisation
B. Appropriate as it stands, since the purpose is legitimate
C. Appropriate, once the user accepts responsibility for it
D. Inappropriate, since personal data should never be used
Answer: A
Why: Legitimate purposes with sensitive data need safeguards.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.1
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-054
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: Which item should a user be careful about sharing in a chat?
A. A question about a tax term
B. A public job advertisement
C. Passwords and login credentials
D. A press release already published
Answer: C
Why: Credentials are listed as highly sensitive.
Source: https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations, section "Be mindful about sensitive information"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-055
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: By default, what happens to sensitive topics such as health in Claude's memory?
A. They are stored unless the user turns memory off
B. They are not stored unless the user turns that on
C. They are stored only if mentioned more than once
D. They are stored, but never used in later chats
Answer: B
Why: Sensitive topics are opt-in.
Source: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context, section "Sensitive topics in memory"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-056
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: A user turns on model training. What happens to incognito chats?
A. They are used after identifiers have been removed
B. They are used unless memory is also turned off
C. They are used once the retention period has passed
D. They are still not used to improve Claude
Answer: D
Why: Incognito chats are excluded from training.
Source: https://support.claude.com/en/articles/8325621-i-would-like-to-input-sensitive-data-into-my-chats-with-claude-who-can-view-my-conversations, section "Privacy protections we provide"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-057
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.2
Select: 1
Q: A team shares a chat that contains a client's account details. What should have happened first?
A. The link should have been set to expire after a week
B. The chat should have been shared with a view-only link
C. The details should have been redacted or left out
D. Claude should have been asked to keep it confidential
Answer: C
Why: Redact before sharing.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.2
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-058
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: A reviewer approves every high-risk recommendation in seconds without authority to change any. What is missing?
A. A second approval by someone with the same limits
B. Meaningful review by someone who can modify it
C. A confidence score shown next to each recommendation
D. A record of how long each review actually took
Answer: B
Why: Rubber-stamping is not meaningful review.
Source: https://www.anthropic.com/legal/aup, section "Requirements"
Support: direct
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-059
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: Staff use personal accounts for confidential client work because it is quicker. What is the fix?
A. Provide an approved route and clear data rules
B. Ask staff to remove client names before using personal accounts
C. Ask staff to use incognito chats on their personal accounts
D. Ban all AI use until staff stop asking for it
Answer: A
Why: Fix the practice with an approved tool and policy.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked

### CCAOF-R-060
Domain: Responsible Use, Data Protection, and Governance
Objective: 6.3
Select: 1
Q: Nobody can say who is accountable for decisions informed by Claude. What should be fixed?
A. Make the whole team jointly accountable for all of them
B. Require Claude to explain its reasoning each time
C. Record Claude as the decision maker in the log
D. Name an accountable person for each decision
Answer: D
Why: Accountability must rest with a named person.
Source: https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1798161305/Claude_Certified_Associate_-_Foundations_Exam_Guide_Updated_Dec_7.pdf, exam guide task statement 6.3
Support: exam-guide
Checked: 2026-12-26
Status: ai-checked
