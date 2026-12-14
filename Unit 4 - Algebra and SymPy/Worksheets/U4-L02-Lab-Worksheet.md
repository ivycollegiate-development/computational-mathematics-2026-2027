# U4 L02 — Lab: SymPy First Contact — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Work top to bottom in your terminal. Change each ☐ to ☑ as you finish that step. Every number you write here comes off your own screen — write your prediction **before** you press Enter, because the before column is the graded one. Keep this sheet on the desk all period.

## 0: Set up

☐  Open the terminal and go to the lab repo:  **`cd ~/compmath-u4-sympy-lab`**

☐  **`git pull`**  then **`ls`** — the file `sympy_check.py` from L01 is there.

☐  Run the guard:  **`python3 sympy_check.py`**

    Printed confirmation: ______________________________________________

☐  If it printed the "not installed" message, stop and tell me. Do not pip install anything.

☐  Which Python is this, and which SymPy:  **`python3 -c "import sympy, sys; print(sys.executable); print(sympy.__version__)"`**

    Interpreter: ______________________________________________

    SymPy version: ______________

## 1: The four verbs — predict, then run

Type the six expressions into `l02_lab.py`, one at a time. Fill the prediction column first.

| expression | I predict the output will be | actually printed | surprise? why? |
| --- | --- | --- | --- |
| `expand((x + 2) * (x + 5))` |  |  |  |
| `factor(x**2 + 7*x + 10)` |  |  |  |
| `simplify(2 * x / 2)` |  |  |  |
| `simplify((x**2 - 4) / (x - 2))` |  |  |  |
| `cancel((x**2 - 4) / (x - 2))` |  |  |  |
| `together(x/3 + y/4)` |  |  |  |

1. Which row did you get wrong, and what did you expect instead?

_____________________________________________________________________

2. `cancel` and `simplify` both handed back the same thing for `(x**2 - 4) / (x - 2)`. What is `cancel` for, then?

_____________________________________________________________________

## 2: The identity that is only true sometimes

☐  **`print(simplify((x**2 - 4) / (x - 2)).subs(x, 2))`**

    Printed: ______________

☐  **`print((x**2 - 4).subs(x, 2) / (x - 2).subs(x, 2))`**

    Printed: ______________

3. Which of those two numbers is the right answer to the original question, and how would you know which one to trust without reading the docs?

_____________________________________________________________________

4. The cancelled form is correct for every `x` except one. Name the exception and say what happens there.

x = ______________ , where the original is ______________

## 3: Round-tripping as a self-check

Run the five trials. Write what actually came back.

| original | `factor(expand(...))` printed | OK or MISMATCH |
| --- | --- | --- |
| `(x + 2) * (x + 5)` |  |  |
| `(x - 1)**3` |  |  |
| `x**4 - 1` |  |  |
| `(x**2 + 1) * (x**2 - 1)` |  |  |
| `x**2 - 2` |  |  |

5. All five round-trip? ______________

6. If any failed, do not delete the failing case — paste it here and write the explanation into the file as a comment.

_____________________________________________________________________

7. `x**4 - 1` and `(x**2 + 1) * (x**2 - 1)` came back as the same expression. What does that tell you about the two originals?

_____________________________________________________________________

## 4: Build `symkit.py`

☐  `symkit.py` exists with `expand_str`, `factor_str` and `roundtrips`.

☐  `test_symkit.py` runs:  **`python3 test_symkit.py`**  →  `all tests passed`

☐  No failing test was deleted to get there.

☐  Bad inputs (`x +`, `2 **`, `((x`) raise `ValueError`, not a traceback.

The module docstring answers five questions. Write your short answers here too — same words are fine.

Q1 — what is the one thing SymPy will not do for you automatically?

_____________________________________________________________________

Q2 — why does `cancel()` exist separately from `simplify()`?

_____________________________________________________________________

Q3 — what does `factor(expand(f)) == f` actually prove? Be careful.

_____________________________________________________________________

Q4 — what breaks if a user passes a string instead of an expression?

_____________________________________________________________________

Q5 — which of these functions would be worst to ship broken, and why?

_____________________________________________________________________

## 5: Close-out

☐  Commit and push:  **`git add .`**  **`git commit -m "L02 symkit"`**  **`git push`**

☐  **`git status`** — clean.

8. One line: the SymPy behaviour that surprised you most today.

_____________________________________________________________________

9. Was that a **correct** surprise (the tool was right, you assumed wrong) or an **incorrect** one (you expected something that was never guaranteed)? Say which, and why.

_____________________________________________________________________

## Turn in

1. `symkit.py` and `test_symkit.py`, pushed.
2. This sheet — the prediction table in Part 1 and both Part 1 outputs are checked.
3. One paragraph in your notebook: which Part 1 row surprised you, and did the library surprise you correctly or incorrectly?
