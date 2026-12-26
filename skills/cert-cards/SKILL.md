---
name: cert-cards
description: Claude exam flashcards. Use for spaced-repetition review (cartões, cards) or Anki export.
---

Read `../../content/coach.md` first.

1. Read `study-data/profile.md` (missing: run cert-setup). Take from the active exam's `cards.md` the cards due today or earlier, lowest box first, at most 20. With none due, say so.
2. Show one front and wait for the answer; then show the back.
3. Correct: box +1 (max 5). Wrong: box 1.
4. Set due from the new box: 1 = +1 day, 2 = +3, 3 = +7, 4 = +14, 5 = +30.
5. Save the table after the last card, or when the learner stops, and report correct/total.

On "export to Anki", write `anki.txt` in the exam's folder, one card per line: front, TAB, back.
