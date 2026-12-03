# Optimization Interactive Lessons

Interactive lessons on formulating optimization models. Each example first teaches how its objective function and every constraint come out of the problem statement, then asks the student to write the model.

**Live site:** https://rakeshmallipeddi.github.io/optimization-lessons/

## Pages

| Page | What it is |
|---|---|
| `index.html` | Home page |
| `linear-programming.html` | Lesson 1: five linear programming examples (3-4 variables) |
| `integer-optimization.html` | Lesson 2: five integer and mixed-integer examples (easy, medium, hard) |
| `quiz.html` | Adaptive 10-question quiz |
| `sensitivity-analysis-challenge.html` | Timed sensitivity analysis challenge with leaderboard |

## How a lesson works

1. **Learn**: build the model one piece at a time (read the sentence, turn it into terms, choose the symbol, check it).
2. **Test**: type any plan and see which constraints it satisfies and what it scores.
3. **Write**: formulate the whole model. Any equivalent form is accepted.
4. **Fix**: feedback says what is off (a coefficient, the symbol, a missing variable) and links back to the matching step.

A switch on each lesson's title slide hides the guided steps for students who only want practice.

## Notes

- Every page is a single self-contained HTML file with no build step and no external dependencies.
- The optimal solutions shown in Lessons 1 and 2 were verified with a solver (SciPy/HiGHS).
