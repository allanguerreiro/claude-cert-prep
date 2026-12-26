---
name: cert-mock
description: Claude exam mock and diagnostic. Use for a mock exam (simulado, mock) or a first assessment (diagnóstico).
---

Read `../../content/coach.md` first.

1. Read `study-data/profile.md` (missing: run cert-setup), the active exam's `exam.md` and `log.md`. An exam in preparation has no mock: say so and offer cert-study.
2. Choose:
   - Diagnostic: 20 study-bank questions split by domain weight, 30 minutes.
   - Mock: the 60 reserved questions in two parts of 30, one per 60-minute session, or both in one sitting if the learner chooses. Resume a pending part first. Replace revealed questions with variations.
3. Ask one question at a time and record the choice without saying whether it is right. When the learner says time is up or wants to stop, unanswered questions count as wrong in a mock and are skipped in the diagnostic.
4. After part 1 of a split mock, save the choices in `exam.md` as the pending part and stop, with no results.
5. At the end, show the score overall and per domain, then explain every missed question.
6. Record. Done when `results.md` has one row per question, `log.md` has the session and the revealed ids, `cards.md` has the missed points, the pending part is cleared and, if this was the planned mock, `next_session` is advanced. After a diagnostic, offer cert-plan.
