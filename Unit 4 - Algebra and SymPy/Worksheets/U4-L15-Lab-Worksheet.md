# U4 L15 — Build Day 5: Defense Finalized, Peer Review, CNY Plan Locked

Name: ___________________________  Date: ____  Period: ____

Last in-class build day before the break. Work top to bottom and tick each box as that step is finished. Two halves of the period belong to two people: my own README and plan, then a partner's laptop on my desk with my hands off it. Everything I write here is what I actually saw or actually pushed.

## 0: Before I start

- ☐  `cd ~/compmath-u4-cipher-toolkit`, `git pull`, `ls`
- ☐  `python3 test_toolkit.py` prints `all tests passed`

1. Last line: ______________________________

## 1: README defense finalized

Rewrite each of the four answers in `README.md` at strong level, then copy the revision into the last column.

| # | question | weak answer I had | technical term I added | my final sentence |
| --- | --- | --- | --- | --- |
| 1 | proof vs exhaustive search | | | |
| 2 | affine error leakage | | | |
| 3 | candidate vs conclusion | | | |
| 4 | frequency analysis decision | | | |

2. Terms my four answers now use. ☐  proof  ☐  exhaustive search  ☐  modular inverse  ☐  bigram  ☐  chi-squared  ☐  heuristic. The one I had to look up, what I thought it meant, and what it means now: ______________________________

3. Three numbers from my own run that my README now cites: weight ______, test result ______ of 10, valid `a` count ______.

4. The limitation I admitted in answer 3 or answer 4 (one line): ______________________________

5. The answer I find hardest to defend honestly: number ______, because ______________________________

6. One sentence from my L13 draft that I deleted or rewrote on L15. Old: ______________________________. New: ______________________________.

7. `git log --oneline -1` after the README commit: ______________________________

## 2: Peer verification

Partner: ______________________________  Their repo URL: ______________________________

I hand over the laptop and say nothing. My partner runs the seven steps; I write down what the screen showed. Then we swap.

| check | what the screen showed | PASS/FAIL | notes |
| --- | --- | --- | --- |
| clone works | | | |
| shift round-trip | | | |
| affine round-trip | | | |
| brute ranks hello top 3 | | | |
| `test_toolkit.py` all pass | | | |
| `demo_tamper.py` completes | | | |
| README defense readable | | | |

8. First check that failed, or `none`: ______________________________. What the screen said: ______________________________

9. Line 1 of my partner's `brute --text "nkrru"` output: ______________________________. Is the top line `hello` (yes/no): __________. Why does a five-letter string make ranking less reliable than a 20-letter sentence? ______________________________

10. One question my partner could not answer from my README alone: ______________________________. The sentence I added so the next reader can: ______________________________

11. Any FAIL fixed in class. What I changed and the check's new result: ______________________________

12. Both directions done. I verified ______________________________'s repo; ______________________________ verified mine.

## 3: CNY break build plan

One session per row, 30 minutes, a commit at the end of every session. No new features after Feb 10: Feb 11 to Feb 14 are polish, test, and documentation only.

| date | session | target | commit message |
| --- | --- | --- | --- |
| Feb 3 | 1 | | |
| Feb 4 | 1 | | |
| Feb 4 | 2 | | |
| Feb 5 | 1 | | |
| Feb 5 | 2 | | |
| Feb 6 | 1 | | |
| Feb 6 | 2 | | |
| Feb 7 | 1 | | |
| Feb 7 | 2 | | |
| Feb 8 | 1 | | |
| Feb 8 | 2 | | |
| Feb 9 | 1 | | |
| Feb 9 | 2 | | |
| Feb 10 | 1 | | |
| Feb 10 | 2 | | |
| Feb 11 | 1 | | |
| Feb 11 | 2 | | |
| Feb 12 | 1 | | |
| Feb 12 | 2 | | |
| Feb 13 | 1 | | |
| Feb 13 | 2 | | |
| Feb 14 | 1 | Final integration test | |
| Feb 14 | 2 | Final push | |

13. Rows in my table: ______. The lesson text says 22. Days from Feb 3 to Feb 14 inclusive: ______. The lesson text says 10. The count I am trusting, and why: ______________________________

14. Sessions in my plan that add a new feature: ______. Sessions after Feb 10 that add a new feature: ______ (this one must be 0).

15. Feb 14 Session 1 target: ______________________________. Session 2 target: ______________________________.

16. The day I will have the least time, and the smaller target I put in that row: ______________________________

17. `CNY_BUILD_PLAN.md` pushed. Last commit: ______________________________

18. Highest-risk item for the Feb 15 checks (not the demo itself), and the mitigation I will use (two lines):

   _____________________________________________________________________

   _____________________________________________________________________

## 4: Turn in

- ☐  Link to the final `README.md` posted
- ☐  Partner's verification table posted (photo or text)
- ☐  `CNY_BUILD_PLAN.md` pushed to the repo
- ☐  `git commit -am "L15: CNY build plan locked" && git push` done

19. The one thing I will do on Feb 3 so the plan starts instead of slipping: ______________________________
