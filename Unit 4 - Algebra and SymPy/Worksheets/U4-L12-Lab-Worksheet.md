# U4 L12 — Lab: Brute-Force Scoring and Edge Cases — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Build day. Work top to bottom in your terminal. Tick each ☐ as you finish that step. Write what your screen actually prints, not what the lesson predicts. Keep this sheet on the desk all period.

## 1: English scoring for brute force (20 min)

Add `ENGLISH_BIGRAMS`, `bigram_score` and the updated `brute_force_shift` to `modkit.py`. Update the `brute` branch of `toolkit.py` to print scores.

☐  `ENGLISH_BIGRAMS` added to `modkit.py` (50 pairs)

☐  `bigram_score` added; higher means more English-like

☐  `brute_force_shift` returns `(key, plaintext, score)` sorted by score, highest first

☐  **`python3 toolkit.py --cipher brute --text "khear"`** prints scored, sorted output:

    First three lines:

    _____________________________________________________________________

    _____________________________________________________________________

    _____________________________________________________________________

☐  Lesson checkpoint: top result should be `k=6 score=2 -> hello`.

    What my program actually printed on top: ______________________________

☐  **`git commit -am "L12: bigram scoring for brute force" && git push`**

1. `bigram_score("hello")` counts two pairs. Which two, and what score does that give?

pairs: ______________  score: ______

2. `bigram_score("khear")` = ______. List the pairs you counted as English.

_____________________________________________________________________

3. `ENGLISH_BIGRAMS` is a set, not a list. Why does that make the lookup fast and stop duplicates?

_____________________________________________________________________

4. The lesson says a raw frequency count is too noisy under 50 characters. What does a bigram use that a single-letter count throws away?

_____________________________________________________________________

5. The lesson says the top line for `khear` should be `k=6 score=2 -> hello`. What printed on top, and what is the `k=6` line for `khear`? Write both lines.

top: ______________________________   `k=6`: ______________________________

6. Is a top-scoring candidate a proof of the key? One sentence.

_____________________________________________________________________

## 2: Edge case hardening (20 min)

Every cipher must handle these without a traceback. Write the test first, then make it pass.

| case | input | expected behavior | actual output | exit code | traceback? yes/no |
|---|---|---|---|---|---|
| empty string | `--text ""` | prints empty line, exit 0 |  |  |  |
| no letters | `--text "1234!@#$"` | prints input unchanged, exit 0 |  |  |  |
| shift key 0 | `--key 0` | identity, no change |  |  |  |
| shift key 26 | `--key 26` | identity (mod 26) |  |  |  |
| shift key -1 | `--key -1` | same as key 25 |  |  |  |
| affine a=4 | `--key 4 --b 7` | clear error: `a=4 not invertible mod 26` |  |  |  |
| affine a=13 | `--key 13 --b 0` | clear error: `a=13 not invertible mod 26` |  |  |  |
| affine n=1 | not user-facing | internal: degenerate modulus handled |  |  |  |

☐  All eight rows tested

☐  No traceback reaches the user for any row

☐  Error messages name the invalid value and the valid set

☐  **`git commit -am "L12: edge cases hardened" && git push`**

7. For the `a=4` row, what printed **before** you added a check? On which operation, encrypt or decrypt, did the error appear?

_____________________________________________________________________

8. Quote the message your toolkit now prints for `a=4`. Does it name the invalid value and the valid set?

_____________________________________________________________________

9. Write the message your toolkit now prints for `a=13`.

_____________________________________________________________________

10. The `n=1` row says "not user-facing". How did you test it, and what did the message say?

_____________________________________________________________________

11. Key `-1` and key `25` give the same result. Ciphertext with `-1`: ______________  with `25`: ______________

Why are they the same?

_____________________________________________________________________

12. Keys `0` and `26` both return the input unchanged. What does that tell you about a shift key as a member of Z_26?

_____________________________________________________________________

13. Empty input prints an empty line and exits 0. What would a "helpful" fix break if it raised an error on empty input instead?

_____________________________________________________________________

14. Which of the eight rows took the most code to make clean, and why?

_____________________________________________________________________

## 3: Expand test driver (5 min)

Add `test_brute_ranks_correctly` and `test_edge_cases` to `test_toolkit.py`.

☐  Both tests added

☐  **`python3 test_toolkit.py`** still prints `all tests passed`

☐  **`git commit -am "L12: expanded test driver" && git push`**

15. Run `test_brute_ranks_correctly`. What is `top`, and does `"k=6" in top and "hello" in top` pass?

top: ______________________________   passes?  yes / no

16. The print uses `f"k={k:2d}"`. For `k=6` that produces `k= 6`, with a space. Could the substring `"k=6"` ever be found? What should the assertion test instead?

_____________________________________________________________________

17. `test_edge_cases` checks `code != 0 and "invertible" in err.lower()` for `a=4`. Does your message from question 8 pass that check? Which of the eight rows does the test not cover?

_____________________________________________________________________

18. List the tests in the driver, in order.

_____________________________________________________________________

19. If `test_brute_ranks_correctly` fails, what does the driver print, and what exit code does it return?

_____________________________________________________________________

## Turn in

- Output of `toolkit.py --cipher brute --text "khear"` showing the top 5 lines with scores. In a fresh clone the top is whichever line your scorer ranks first; paste five.
- Output of each edge case (8 rows) showing actual behavior.
- Output of `python3 test_toolkit.py` showing `all tests passed`.
- One sentence: which edge case was hardest to handle cleanly, and why?

- Which edge case was hardest to handle cleanly, and why?

_____________________________________________________________________
