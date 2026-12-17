# U4 L17 — Final Checks and Final Push

Name: ___________________________  Date: ____  Period: ____

Deadline: 11:59 PM tonight. The clone in Part 1 is made in a new directory, not in my working copy, because the only result that counts is the one a stranger gets. Work top to bottom, tick each box, and record exit codes and output exactly as printed. A FAIL row is fixed, committed, pushed, and the sequence restarts from the first row.

## 1: Full verification sequence

- ☐  `mkdir -p /tmp/verify-u4 && cd /tmp/verify-u4`
- ☐  `git clone <your-repo-url> && cd compmath-u4-cipher-toolkit`

| # | command (after the clone) | exit code | output, or first line of stderr | PASS/FAIL |
| --- | --- | --- | --- | --- |
| 1 | `--cipher shift --key 7 --text "hello"` | | | |
| 2 | `--cipher shift --key 7 --text "olssv"` | | | |
| 3 | `--cipher affine --key 5 --b 8 --text "hello"` | | | |
| 4 | `--cipher affine --key 5 --b 8 --text "<row 3 output>"` | | | |
| 5 | `--cipher brute --text "khear"` | | | |
| 6 | `python3 test_toolkit.py` | | | |
| 7 | `python3 demo_tamper.py` | | | |
| 8 | `python3 test_toolkit.py` again | | | |
| 9 | `--cipher shift --key 0 --text "hello"` | | | |
| 10 | `--cipher shift --key 26 --text "hello"` | | | |
| 11 | `--cipher shift --key -1 --text "hello"` | | | |
| 12 | `--cipher shift --key 5 --text ""` | | | |
| 13 | `--cipher shift --key 5 --text "123!@#"` | | | |
| 14 | `--cipher affine --key 4 --b 7 --text "hello"` | | | |
| 15 | `--cipher affine --key 13 --b 0 --text "hello"` | | | |

1. The fresh clone directory I used: ______________________________

2. Rows 1 and 2 printed ______________ and ______________.

3. Row 3 printed ______________, and row 4 printed ______________. Is row 4 the word `hello` (yes/no): __________. The route I used to decrypt, if not: ______________________________

4. Row 5, top three lines:

   ______________________________________________

   ______________________________________________

   ______________________________________________

5. Rows 9, 10, 11 printed ______________, ______________, ______________.

6. Row 12 exit code ______, and what printed: ______________________________. Row 13 printed: ______________.

7. Row 14 exit code ______, message ______________________________. Row 15 exit code ______, message ______________________________. No traceback on either (yes/no): __________

8. Why the sequence runs `test_toolkit.py` twice, once at row 6 and again at row 8: ______________________________

9. The first row that was red when I started the period: __________. The cause and the fix: ______________________________

## 2: Deliverables checklist

- ☐  Every box below has a "how I checked" entry, not just a tick

| item | verified | how I checked it |
| --- | --- | --- |
| Repo public, default branch `main` | ☐  | |
| All 6 manifest files tracked | ☐  | |
| `toolkit.py` has verify-on-startup | ☐  | |
| `modkit.py` has bigram and chi-squared scoring | ☐  | |
| `integrity.py` has build, check, and chain | ☐  | |
| `symkit.py` has expand, factor, simplify, solve | ☐  | |
| `test_toolkit.py` prints `all tests passed` | ☐  | |
| `demo_tamper.py` completes | ☐  | |
| `README.md` has all 4 defense answers at strong level | ☐  | |
| `CNY_BUILD_LOG.md` has one entry per session, gaps explained | ☐  | |
| No traceback reaches the user for any input | ☐  | |

10. The items I could not tick at the start of the period: ______________________________. What I did about them: ______________________________

11. The item that took the longest, and why: ______________________________

## 3: Final push

- ☐  `git add .`
- ☐  `git commit -m "L17: final push - all verification green"`
- ☐  `git push`

12. `git log --oneline -1` printed: ______________________________

13. The same hash is on GitHub, on `main` (yes/no): __________

14. `git status --short` printed: ______________________________

15. If Part 1 ran on a clone older than my last push, what I did: ______________________________

## 4: Turn in

- ☐  Repo URL posted (public, default branch `main`)
- ☐  Full output from Part 1 posted
- ☐  `CNY_BUILD_LOG.md` posted
- ☐  One sentence posted

16. Repo URL: ______________________________

17. One sentence: the one thing I would still improve with one more week.

   _____________________________________________________________________

18. The five demo steps for Feb 16, in my own words:

   1 ______________________________

   2 ______________________________

   3 ______________________________

   4 ______________________________

   5 ______________________________
