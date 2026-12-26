---
name: cert-study
description: Claude exam study session. Use to study (estudar, study).
---

Read `../../content/coach.md` first.

1. Read `study-data/profile.md` and the active exam's `plan.md` (missing: run cert-setup or cert-plan). Take the planned domain, or the one asked for. If `next_session` is past the plan, run cert-plan; if the planned session is a mock, offer cert-mock. If today's limit is reached, say so and stop.
2. Run the blocks in order (minutes), going to step 4 when the session time is used up:

| Block | 30 | 60 |
|---|---|---|
| Due cards, as in cert-cards | 5 | 10 |
| Explain one or two objectives | 10 | 20 |
| Practice questions | 12 | 25 |
| Record | 3 | 5 |

3. Explain with a short example and one trade-off, and give the domain's link. Practise with study-bank questions, or with questions you write when there is none. Ask one, wait, then give the answer and why. Offer a hands-on lab only as optional, warning that API use can cost money.
4. Record. Done when `log.md` has the new row with the domains studied, the minutes as the learner reports them and every revealed id, `cards.md` has the missed points and, if this was the planned session, `next_session` is advanced.
