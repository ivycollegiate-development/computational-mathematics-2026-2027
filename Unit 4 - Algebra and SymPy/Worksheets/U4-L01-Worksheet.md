# U4 L01 — Launch: Number Answers vs. Symbol Answers

Name: ___________________________  Date: ____

Paper day — pencil and notebook, no laptop. Work top to bottom and change each ☐ to ☑ as you finish that step. Answer in your own words: a blank you cannot fill tells me more than a sentence you copied.

## 1: What symbolic means

Four lines of the same arithmetic, four different kinds of answer.

| line | what you write | what comes back | kind of answer |
| --- | --- | --- | --- |
| 1 | `2 * 3 + 1` | 7 | numeric — a value, right now |
| 2 | `2 * x + 1` |  |  |
| 3 | `2 * x + 1` with `x = 3` |  |  |
| 4 | `2 * x + 1` for which `x` |  |  |

1. Fill the three empty cells in rows 2, 3 and 4.

2. In your own words: what is the difference between line 2 and line 4? One or two sentences.

_____________________________________________________________________

3. Name one thing you have already done in this course that is really line 3 in disguise.

_____________________________________________________________________

## 2: Four verbs

| verb | what it does | by-hand example | my own example |
| --- | --- | --- | --- |
| expand | multiplies a product out | (x + 2)(x + 3) → x² + 5x + 6 |  |
| factor | reverses that | x² + 5x + 6 → (x + 2)(x + 3) |  |
| simplify | rewrites without changing the value | 2x/2 → x, x + x → 2x |  |
| solve | returns the inputs that make an equation true | 2x + 1 = 7 → x = 3 |  |

4. By hand: expand (x + 2)(x + 5), then factor the result back. Write both.

expanded: ______________________________  factored back: ______________________________

5. (x + 2)(x + 5) and (x + 5)(x + 2) are the same expression. Which piece of Python's bookkeeping makes that true without you thinking about it?

_____________________________________________________________________

6. One equation with no solution: ______________________________

One equation with infinitely many: ______________________________

7. Which of those two is harder to represent in ordinary code, and why?

_____________________________________________________________________

## 3: The four-unit spine

Fill the third column. Keep this table; you will correct it as the weeks go.

| lesson | paper or machine | what you can do after it |
| --- | --- | --- |
| L01 | paper |  |
| L02 | machine |  |
| L03 | paper |  |
| L04 | machine |  |
| L05 | machine |  |
| L06 | paper |  |
| L07 | machine |  |
| L08 | paper |  |
| L09 | paper |  |

8. Which of these nine are you most worried about? Be specific — the lesson says why "everything" is not an answer.

_____________________________________________________________________

9. Which do you expect to be easiest?

_____________________________________________________________________

## 4: Two rules that save the week

Rule 1 — the library is a guest, not a resident. Every script in this unit starts with this guard, before anything else:

```python
try:
    from sympy import Symbol, expand, factor, simplify
    HAVE_SYMPY = True
except ImportError:
    HAVE_SYMPY = False

if not HAVE_SYMPY:
    raise SystemExit("SymPy is not installed here. Tell me — do not pip install anything.")
```

10. Read the guard and say what it buys you over letting the import fail later on line 30.

_____________________________________________________________________

Rule 2 — make the symbol before you use it:

```python
x = Symbol('x')
print(expand((x + 2) * (x + 5)))
print(factor(x**2 + 7*x + 10))
print(simplify(2 * x / 2))
```

11. Why is `x = Symbol('x')` not allowed to happen automatically the way `x = 5` just works? One sentence.

_____________________________________________________________________

## 5: Closing reflection

Yours alone — one paragraph each, no partner, no group chat.

12. One piece of algebra you have done in this course that you now realise was the machine's version of a symbolic step.

_____________________________________________________________________
_____________________________________________________________________

13. Algebra you think a computer does better than a person. Say which, and why.

_____________________________________________________________________
_____________________________________________________________________

14. Algebra you think a person does better than a computer. Say which, and why.

_____________________________________________________________________
_____________________________________________________________________

## Turn in

Turn this sheet in at the end of the period. Part 3, the equations in Part 2, and Part 5 are checked.
