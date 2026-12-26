# Question banks

Per exam: `<exam code>/study.md` and `<exam code>/reserved.md`, 60 questions each, split by domain weight. All five exams have both. None is reviewed by a person yet, and none includes the official sample questions.

- **CCAR-F**: 16, 11, 12, 12 and 9 per domain, covering all 30 task statements. Sources checked by AI one question at a time.
- **CCAO-F, CCDV-F, CCDV-P, CCAR-P**: written by AI on 2026-12-26. Where a question cites a page, a script confirmed that a phrase of that page exists under the cited section; an AI review on 2026-12-26 reread each question next to a short excerpt around that phrase and made the wrong options more plausible; nobody has checked the full page question by question, and no person has reviewed the banks.

```md
### CCARF-S-001
Domain: <name as in the exams file>
Objective: <objective number in the exams file, such as 1.1>
Select: <how many options to mark; absent means 1>
Q: <scenario and question, in English>
A. ...
B. ...
C. ...
D. ...
E. ...   (only when Select is 2)
Answer: B   (or "B, D")
Why: <why the answer holds and each other option fails>
Source: <official URL>, section "<heading>", or the exam guide and task statement
Support: <direct | partial | exam-guide>
Checked: <YYYY-MM-DD>
Status: ai-checked
```

`Support` says how far the source backs the answer: `direct`, the page states it; `partial`, the page states the principle and the answer applies it; `exam-guide`, no documentation page was found for it and it rests on the guide's task statement. `Status` becomes `verified` when a person rechecks.

Questions are original, written from the domain objectives. None is copied from an exam or from another repository. A question has four options with one correct answer, or five with two, its text ending in "(Choose two.)". CCAR-F has only the first kind.
