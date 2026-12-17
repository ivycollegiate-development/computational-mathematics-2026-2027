# U4 L13 — Lab: Frequency Analysis and Defense Draft — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Build day. Two deliverables: a smarter brute force and a draft README. Tick each ☐ as you finish that step. Record what your screen actually prints. Keep this sheet on the desk all period.

## 1: Chi-squared frequency analysis (20 min)

Add `ENGLISH_FREQ`, `chi_squared` and `combined_score` to `modkit.py`. Update `brute_force_shift` to return the combined score and sort ascending.

☐  `ENGLISH_FREQ` added to `modkit.py`

☐  `chi_squared` added; lower means more English-like

☐  `combined_score` added; lower is better

☐  `brute_force_shift` sorts by combined score, ascending

☐  **`python3 toolkit.py --cipher brute --text "nkrru"`** runs. Top line: ______________________________

☐  Lesson checkpoint: top is still `hello` at k=6. My top line is: ______________________________

☐  **Long text test.** Encrypt a paragraph of about 100 letters with shift 13, then run brute on the ciphertext. Top `k`: ______

    The paragraph I encrypted (or its first line): ______________________________

☐  **`git commit -am "L13: chi-squared frequency analysis" && git push`**

1. In your own words: what does `chi_squared` measure, and is a lower or a higher number better?

_____________________________________________________________________

2. `chi_squared("")` returns `float("inf")`. Why must it not return 0?

_____________________________________________________________________

3. `chi_squared("hello")` = ______________   `bigram_score("hello")` = ______   `combined_score("hello")` = ______________

4. `combined_score("nkrru")` = ______________. What does the positive number mean here?

_____________________________________________________________________

5. Look at your top line for `nkrru`. Copy the top three lines. How far ahead of second place is first place?

_____________________________________________________________________

6. Paste the top three lines of your 100-letter run. Which `k` is first, and how far ahead of second place is it?

_____________________________________________________________________

7. Chi-squared already scores English-ness. Why add a bigram term at all?

_____________________________________________________________________

8. Run brute after updating the print format. Record the top line. Why must the score use `:8.2f` and not `:2d`?

_____________________________________________________________________

## 2: Combined score tuning (10 min)

The weight `50` in `combined_score` is a guess. Write a throwaway script (run once, not in `modkit.py`) that tries weights 10, 25, 50, 75, 100 and 150 on ten known ciphertexts.

☐  Weight chosen and documented in a comment in `modkit.py`: ______

☐  Best top-3 count across the six weights: ______ / 10 at weight ______ (tie: pick 50 and say so)

☐  **`git commit -am "L13: tuned combined score weight" && git push`**

| # | plaintext I used | letters | shift I applied | rank of true key at my weight |
|---|---|---|---|---|
| 1 |  |  |  |  |
| 2 |  |  |  |  |
| 3 |  |  |  |  |
| 4 |  |  |  |  |
| 5 |  |  |  |  |
| 6 |  |  |  |  |
| 7 |  |  |  |  |
| 8 |  |  |  |  |
| 9 |  |  |  |  |
| 10 |  |  |  |  |

9. Which weight won on your ten strings? What was the score for the weight you rejected?

_____________________________________________________________________

10. Why must the tuning script not live in `modkit.py`?

_____________________________________________________________________

11. The target is "top 3", not "top 1". Why is top 3 the right target for a candidate list?

_____________________________________________________________________

12. A 5-letter test string ranks the true key low at every weight. What does that tell you about the method on short inputs?

_____________________________________________________________________

## 3: README defense draft (15 min)

Open `README.md`. Write your answers to the four questions from U4 L10 Part 2 in your own words. This is the draft; you will revise it on U4 L14.

☐  `README.md` exists with all four answers drafted

☐  Answers are in your own words, not copied

☐  **`git commit -am "L13: README defense draft" && git push`**

13. Proof vs exhaustive search: which mode is a proof, which is exhaustive search? One sentence each.

_____________________________________________________________________

14. Affine error leakage: what does the `ValueError` from `pow(a, -1, 26)` tell an attacker? Is your message too chatty?

_____________________________________________________________________

15. Candidate vs conclusion: a wrong key can produce readable text. What makes your output a candidate?

_____________________________________________________________________

16. Frequency analysis decision: did you implement it or not, and why? One sentence.

_____________________________________________________________________

17. The lesson's sample README gives the example key 0 on `bar` gives `bar` and key 13 gives `one`, both English words. Check both: is `one` really the ROT13 of `bar`? And why is a short text with two readable candidates a problem for scoring?

_____________________________________________________________________

18. Which of the four defense questions is hardest to answer honestly, and why?

_____________________________________________________________________

19. One sentence from your README that is a claim you have not tested.

_____________________________________________________________________

## Turn in

- Output of brute force on a 100-char ciphertext: top 5 ranked.
- Your chosen weight for the combined score and the top-3 count for each weight you tried.
- Link to `README.md` in your repo, public so the teacher can read it.
- One sentence: which of the four defense questions is hardest to answer honestly?

- The defense answer you will revise first on U4 L14, and why:

_____________________________________________________________________
