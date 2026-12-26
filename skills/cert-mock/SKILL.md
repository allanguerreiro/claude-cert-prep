---
name: cert-mock
description: Claude exam mock and diagnostic. Use for a mock exam (simulado, mock) or a first assessment (diagnóstico).
---

Read `../../content/coach.md` first.

1. Read `study-data/profile.md` (missing: run cert-setup), the active exam's `exam.md` and `log.md`. An exam in preparation has no mock: say so and offer cert-study.
2. Choose:
   - Diagnostic: 20 study-bank questions split by domain weight, 30 minutes.
   - Mock: the 60 reserved questions in two parts of 30, one per 60-minute session, or both in one sitting if the learner chooses. Resume a pending part first. Replace revealed questions with variations.
   If this session would pass the daily limit, say so and stop.
3. Ask one question at a time, saying how many options to mark when it is more than one, and record the choice without saying whether it is right. When the learner says time is up or wants to stop, unanswered questions count as wrong in a mock and are skipped in the diagnostic.
4. After part 1 of a split mock, save the question ids and choices in `exam.md` as the pending part, add the log row with the minutes and no revealed ids, advance `next_session` if this was the planned session, and stop with no results.
5. At the end, show the score overall and per domain, then explain every missed question. Every counted question is now revealed, since the learner can tell which choices were right.
6. Record, asking how many minutes it took. Done when `results.md` has one row per counted question, `log.md` has the session with its domains, minutes and revealed ids, `cards.md` has the missed points, the pending part is cleared and, if this was the planned mock, `next_session` is advanced. After a diagnostic, offer cert-plan.
