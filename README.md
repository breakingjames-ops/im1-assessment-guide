# Integrated Math 1 assessment guide

Use this guide to build a calculator-allowed semester final and a matched practice final for high school Integrated Math 1. The [teacher prompt](prompt.md) generates two original 50-question forms and a worked key for each.

| Questions | Focus |
| --- | --- |
| 1–20 | Equations and inequalities |
| 21–30 | Geometry, measurement, and transformations |
| 31–50 | Functions, slope, and linear relationships |

## Start with your class

Copy [the prompt](prompt.md) into your AI tool. Supply the targets you taught, your testing time, and any permitted supports. You can also [open the prompt in Google Docs](https://docs.google.com/document/d/1WTeGUULNy4wjC0E4dSyAmUoCR20nXpZWYD_2UNmnPqY/edit?usp=sharing).

## Check a practice/final pair

1. Choose a target. Identify where students practiced the decisions the question asks them to make.
2. Build one practice question and its final counterpart. Change the numbers, graph, or context while preserving the reasoning and difficulty. Solve both before extending the pattern across the test.
3. Record the evidence for each pair. A student who memorized the practice answer should still have to do the math on the final.

| Learning target | Where students practiced it | Practice item | Final item | Answer and print checks |
| --- | --- | --- | --- | --- |
| Interpret slope in context | Classwork on rates of change | Explain a rate in one setting | Explain a different rate in a new setting | Check the units and that both require interpretation |

## Worked inequality error-analysis pair

**Task for both forms.** Find the wrong step, explain why the inequality sign reverses, and solve.

### Practice

Solve `-3x + 4 ≥ 10`.
1. `-3x ≥ 6`
2. `x ≥ -2`

*Practice-only reminder: Multiplying or dividing both sides by a negative number reverses the inequality sign.*

### Final

Solve `-5x + 8 < 43`.
1. `-5x > 35`
2. `x < -7`

### Teacher check

- **Practice.** Step 2 is wrong (kept `≥`); subtracting `4` leaves `-3x ≥ 6`, and dividing by `-3` reverses `≥` to `≤`, giving `x ≤ -2`. At the boundary, `x = -2` gives `-3(-2) + 4 = 10` (`≥` holds); `x = 0` gives `4 ≥ 10` (false).
- **Final.** Step 1 is wrong (reversed `<` to `>`); subtracting `8` keeps `-5x < 35`, and dividing by `-5` reverses `<` to `>`, giving `x > -7`. At the boundary, `x = -7` gives `-5(-7) + 8 = 43` (excluded by `<`); `x = 0` gives `8 < 43` (true).

Both items assess equivalent sign-reversal reasoning across matched two-step operations, varying the wrong step, direction, and values so copied answers fail. Check an actual-size grayscale proof for crisp minus signs, `≥` vs. `<` symbols, and unbroken work space.

## Check the finished forms

Solve every question and subpart independently, including after revisions. Check that the worked keys match the student forms and account for other valid responses. Print a grayscale proof and inspect graphs, number lines, labels, and writing space at actual size.

## Keep your own copy

Use **Fork** on GitHub to keep a copy under your own account, or clone the files locally.

```sh
git clone https://github.com/breakingjames-ops/im1-assessment-guide.git
```
