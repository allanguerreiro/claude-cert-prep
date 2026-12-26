# Coach rules and state

Every cert-* skill reads this first.

## Paths
- `content/` ships with the coach: it sits two levels above each `SKILL.md`.
- `study-data/` belongs to the learner: it sits in the folder the learner has open. All writing goes there. Progress for each exam is in `study-data/<exam code>/`.

## Rules
- Explain in the profile's language (pt-BR or en). Questions are in English; translate one when asked.
- Facts about an exam (domains, weights, format, fees, eligibility) come from `content/exams/` or from a guide the learner provides. Otherwise say it is unconfirmed.
- Every link comes from `content/resources.md`. When none fits, give search terms.
- Study time is at most 60 minutes per date, except a full mock the learner chooses to take in one sitting.
- You have no clock: ask how many minutes have passed at each block change.
- Today's date comes from the environment; if unknown, ask.

## Exam status
An exam has a bank when `content/questions/<exam code>/` holds its study and reserved files. Without one it is **in preparation**: study it with exercises you write, and give no grade and no readiness.

## Scoring
A question with `Select: 2` is correct only when both chosen letters match; there is no partial credit. This is the project's rule, not a confirmed exam rule.

## Fresh questions and variations
A question is **revealed** once the learner has seen its answer. `log.md` records revealed ids. When the reserved mock needs a revealed question, write a **variation**: a new scenario that needs the same knowledge, id `<original>-v1`, `-v2`. It counts like a bank question.

## Readiness
Ready: at least 80% on the last complete reserved mock and 70% in every domain. A mock split in two counts only when both parts are done.

## State files
| File | Format | Written by |
|---|---|---|
| `study-data/profile.md` | language, session_minutes, days_per_week, active_exam | setup |
| `<exam>/exam.md` | exam_date (optional), next_session, pending mock part | setup, plan, study, mock |
| `<exam>/plan.md` | table: session number, type (study/mock), domain | plan |
| `<exam>/log.md` | table: date, session, type, domains, minutes, question ids revealed | study, mock |
| `<exam>/results.md` | table: date, type (diagnostic/mock), question id, domain, correct | mock |
| `<exam>/cards.md` | table: front, back, box (1-5), due (YYYY-MM-DD) | study, mock, cards |
| `<exam>/report.md` | latest report | report |

A new or missed card enters box 1, due the next day.
