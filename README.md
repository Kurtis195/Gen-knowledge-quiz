# The Knowledge — Gen Knowledge Quiz

A general knowledge practice game: GCSE, A-Level and pub quiz questions across science, history, geography, English & literature, maths & money, body & health, UK government & law, and arts & sport. Ten questions a round, an explanation after every answer, and missed questions come back for review.

Built in the Poker Timer design system.

**Play:** https://kurtis195.github.io/Gen-knowledge-quiz/

**Install on Android:** open the link in Chrome → ⋮ menu → *Add to Home screen* → *Install*. It works offline once installed.

Progress is saved on the device (localStorage).

## Adding questions

All questions live in `questions.json`, grouped by topic. Each one has a `level` (G = GCSE, A = A-Level, P = Pub quiz), the question `q`, the answer `a`, three `wrong` options and a `why` line. Add new questions at the **end** of a topic's list, so saved progress keeps pointing at the right questions. The app and the Home screen widget both read this file.
