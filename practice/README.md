# Python Adventures — Practice missions

These are companions to the original lessons, not replacements. Complete a lesson,
then open its matching practice notebook. Use Colab or VS Code.

## Start here

| Practice | Topics | Status | Open |
|---|---|---|---|
| 01 | Printing, arithmetic, variables | Ready | [GitHub](01_first_steps_practice.ipynb) · [Colab](https://colab.research.google.com/github/srisriSVM/python-adventures/blob/main/practice/01_first_steps_practice.ipynb) |
| 02 | Strings, numbers, input | Planned | — |
| 03 | Decisions and comparisons | Planned | — |
| 04 | Loops and repetition | Planned | — |
| 05 | Lists and collections | Planned | — |
| 06 | Functions and tests | Planned | — |
| 07 | Dictionaries and quizzes | Planned | — |
| 08 | Robot maze and integration | Planned | — |

Open a notebook and run the setup cell. In Colab, save your own copy in Drive
before working. The starter notebooks are public; keep personal progress and
completed work private.

## Learning and evaluation plan

Each lesson's practice will have approximately 12 short puzzles across one or two
20–30 minute sessions, adjusted based on the learner's experience. Start with
predicting, then investigate, debug, modify, and make. Include only concepts
already taught in the corresponding lesson; any grading scaffolding is provided.

| Companion | Misconceptions and skills to practice | Independent project and checks |
|---|---|---|
| 01 — First steps | Order of execution, expression precedence, quotes, variable updates vs copied values | LEGO and robot calculations; value checks and multi-input tests |
| 02 — Words and numbers | Concatenation vs addition, int conversion, string formatting, input returns text | Fictional player card; exact strings and numeric conversions |
| 03 — Decisions | Equality vs assignment, indentation, inclusive boundaries, condition ordering, and/or | Game referee; tests for wins, losses, draws and boundary values |
| 04 — Loops | Range endpoint, counter updates, accumulation, while termination, off-by-one | Training points or guessing robot; predicted traces and varied loop bounds |
| 05 — Lists | Zero-based indexing, indexing vs length, append/remove, empty lists | Tournament tracker; test collections, totals and averages (including explicit empty-list behavior) |
| 06 — Functions | Parameters, arguments, local variables, print vs return, reusing logic | Arcade score engine; normal, zero and varied inputs |
| 07 — Dictionaries | Keys vs values, lookup, updating, missing keys, answer normalization | Geography quiz; known/unknown keys and score cases |
| 08 — Robot maze | Row/column coordinates, boundaries, walls, valid paths, combining functions | Original maze game; movement rule checks and an independently designed level |

## Evaluation design

- **Predict:** compare the submitted value or text with the expected answer.
- **Debug / modify:** check a repaired calculation or output; show a hint on failure.
- **Make:** test the same student calculation on several inputs, including boundary
  cases where appropriate. A simple provided recipe wrapper lets early learners
  change just one expression; functions are taught formally in lesson 6.
- **Progress:** show the latest checked state (passed, try again, not started),
  totals by topic and which numbered exercises to revisit.
- **Transfer:** the independent project and explanation are reviewed by the learner
  and a parent or tutor. A passing test is evidence of correctness, not proof
  of independent understanding. The test code remains visible, so don't peek.

The current prototype runs entirely in standard Python. No API calls, special
services, timers, or grades stored in a separate system. Saved notebook cells
contain the learner's work; rerun check cells after restarting a kernel. Future
companions will revisit some earlier skills and provide optional harder variants.

## Tutor approach

Ask one question at a time. Offer a hint, then a smaller example with different
values if needed. Don't reveal the solution unless a learner has attempted it and
needs an explanation. If an exercise exposes a misconception, generate a few
fresh exercises targeting the same concept. Test all generated answers and
checks against reference solutions and common incorrect answers before publishing.

Pilot practice 01 before creating 02–08, and adapt exercise count and difficulty
to how the learner actually responds.
