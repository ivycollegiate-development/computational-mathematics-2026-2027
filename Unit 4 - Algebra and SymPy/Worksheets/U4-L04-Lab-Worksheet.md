# U4 L04 — Lab: Solving Systems and Reading the Whole Answer — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Work top to bottom; change each ☐ to ☑ as you finish that step. Do not rewrite a prediction after you see the truth — the wrong prediction is the evidence I want.

## 1: Check the L03 predictions (10 min)

☐  L03 paper on the desk, predictions unchanged.

☐  **`cd ~/compmath-u4-sympy-lab`** → **`git pull`** → **`python3 l03_check.py`**

Fill the *real* columns, then compute the verdict for each section.

| section | value right | form right | form I actually got | verdict |
| --- | --- | --- | --- | --- |
| linear (1–8) | /8 | /8 |  |  |
| quadratic (9–16) | /8 | /8 |  |  |
| two-symbol (17–20) | /4 | /4 |  |  |

1. Worst section: ______________  The mistake was:

_____________________________________________________________________

2. Which did you get wrong more often — the *value* or the *form*? Say which, and give one example.

_____________________________________________________________________

## 2: Three shapes, not one (20 min)

Run all four and record the exact output and its `type`.

```python
from sympy import Symbol, solve, symbols
x, y = symbols('x y')

r1 = solve([2*x + 3*y - 12, 5*x - 2*y - 4], [x, y])
r2 = solve([x + y - 1, x + y - 2], [x, y])
r3 = solve([x - y - 1, 2*x - 2*y - 2], [x, y])
r4 = solve([x - y - 1], [x, y])
print(r1, type(r1))
print(r2, type(r2))
print(r3, type(r3))
print(r4, type(r4))
```

| case | output (exact) | type | what the free symbol `y` means | how would a person miss this? |
| --- | --- | --- | --- | --- |
| unique |  |  |  |  |
| none |  |  |  |  |
| infinite (2 eqs) |  |  |  |  |
| underdetermined |  |  |  |  |

3. Rows 3 and 4 print the same shape. What is different about the *mathematics*, in one sentence?

_____________________________________________________________________

4. How could a program tell row 2 from row 3 without being told what to expect?

_____________________________________________________________________

5. Which of the four cases is the most dangerous in a program that stores results, and why?

_____________________________________________________________________

## 3: The falsy trap

☐  **`sol = solve([x + y - 1, x + y - 2], [x, y])`** then **`print(bool(sol))`** and **`print(len(sol))`**

| call | printed | what it would make `if sol:` do |
| --- | --- | --- |
| `bool(sol)` |  |  |
| `len(sol)` |  |  |

6. Why is `len(sol)` the honest test and `bool(sol)` the trap?

_____________________________________________________________________

7. Write the test you would use to handle all three shapes safely. One line.

_____________________________________________________________________

## 4: Build `solve_system` (25 min)

☐  `solve_system` added to `symkit.py`, returning the labelled dict.

☐  **`python3 test_symkit.py`** → `all tests passed`

☐  The three system cases added to the test file — none removed.

☐  A caller that asks for `unique` on a family case gets a `ValueError` naming the situation.

8. Paste the exact error message your code raises for that case:

_____________________________________________________________________

9. Was there a case that failed at first? What did it get wrong?

_____________________________________________________________________

## 5: Verify your own solution (10 min)

```python
from sympy import symbols, sympify, simplify, Rational
x, y = symbols('x y')

def verify(eq_strs, solution):
    return all(simplify(sympify(e).subs(solution)) == 0 for e in eq_strs)

good_float = {x: 36/19, y: 52/19}
good_exact = {x: Rational(36, 19), y: Rational(52, 19)}
```

| call | printed |
| --- | --- |
| `repr(good_float[x])` |  |
| `verify([...], good_float)` |  |
| `repr(good_exact[x])` |  |
| `verify([...], good_exact)` |  |
| `verify([...], {x: 1, y: 1})` |  |

10. The float solution is arithmetically correct. Why did `verify` reject it?

_____________________________________________________________________

11. `0.1 + 0.2 == 0.3` in Python: ______________ . What does that tell you about checks built on exact comparison?

_____________________________________________________________________

12. In a program that checks a password or verifies a signature, why is an approximate answer that *sometimes* fails an exactness check worse than one that always fails?

_____________________________________________________________________

## Turn in

1. `symkit.py` and `test_symkit.py` pushed, with the three system cases in.
2. This sheet — the Part 2 table with both "how would a person miss this" cells, and the Part 1 audit unchanged.
3. A screenshot of the `False` from the float version **and** the `True` from the `Rational` version.
4. One paragraph, in your notebook: why an approximate answer that fails a correctness check is more dangerous than one that fails loudly.

The graded part is the float/`Rational` analysis. Anyone can call `solve`; knowing that `36/19` is not `36/19` until you say so is the content.
