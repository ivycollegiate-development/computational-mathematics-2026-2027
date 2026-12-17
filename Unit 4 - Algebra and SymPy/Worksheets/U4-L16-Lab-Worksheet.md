# U4 L16 — CNY Break Build Days: Daily Commits, No Silent Weeks

Name: ___________________________  Repo URL: ______________________________

No class meeting. Feb 3 to Feb 14, and this sheet is the record. One row per session, filled on the day the session happens and never at the end of the break. A row with no commit hash in it is a session that did not happen. The fresh-clone sequence at the end of every session is the test of whether the session counted.

## 1: The rules I am working under

- ☐  Read the five rules in the lesson before the first session

| rule | what it means in my repo |
| --- | --- |
| 1. one session = one commit | |
| 2. no silent days | |
| 3. no new features after Feb 10 | |
| 4. push every commit | |
| 5. Feb 14 Session 2 is the final integration test | |

1. A silent day is ______________________________. The rule for the day after a silent day: ______________________________. What counts as plan failed: ______________________________

2. Last date for a new feature: ______________________________. What is allowed on Feb 11 to Feb 14: ______________________________

3. A commit that sits on my laptop and was never pushed (counts / does not count): __________, because ______________________________

4. Feb 14 Session 2 runs in ______________________________, not in my working folder.

## 2: Daily verification sequence

Run at the end of every session, in a fresh directory each time.

| # | check | command | first session result | later failure (date and what) |
| --- | --- | --- | --- | --- |
| 1 | clone | `git clone <url>` | | |
| 2 | shift encrypt | `toolkit.py --cipher shift --key 7 --text "hello"` | | |
| 3 | affine encrypt | `toolkit.py --cipher affine --key 5 --b 8 --text "hello"` | | |
| 4 | brute | `toolkit.py --cipher brute --text "nkrru"` | | |
| 5 | tests | `python3 test_toolkit.py` | | |
| 6 | tamper demo | `python3 demo_tamper.py` | | |

5. My repo URL, exactly as I will type it: ______________________________

6. Which check failed during the break, on which date, and what I fixed: ______________________________

7. Why a directory I already used does not count as a fresh clone: ______________________________

## 3: Session log

Fill one row per session on the day it happens. The target comes from my `CNY_BUILD_PLAN.md`.

| date | session | target | commit (short) | min | clone pass | notes |
| --- | --- | --- | --- | --- | --- | --- |
| Feb 3 | 1 | | | | | |
| Feb 4 | 1 | | | | | |
| Feb 4 | 2 | | | | | |
| Feb 5 | 1 | | | | | |
| Feb 5 | 2 | | | | | |
| Feb 6 | 1 | | | | | |
| Feb 6 | 2 | | | | | |
| Feb 7 | 1 | | | | | |
| Feb 7 | 2 | | | | | |
| Feb 8 | 1 | | | | | |
| Feb 8 | 2 | | | | | |
| Feb 9 | 1 | | | | | |
| Feb 9 | 2 | | | | | |
| Feb 10 | 1 | | | | | |
| Feb 10 | 2 | | | | | |
| Feb 11 | 1 | | | | | |
| Feb 11 | 2 | | | | | |
| Feb 12 | 1 | | | | | |
| Feb 12 | 2 | | | | | |
| Feb 13 | 1 | | | | | |
| Feb 13 | 2 | | | | | |
| Feb 14 | 1 | Final integration test | | | | |
| Feb 14 | 2 | Final push | | | | |

8. Sessions logged: ______ of 23. Sessions missing: ______

9. Dates of the missing sessions: ______________________________. My catch-up session was on ______________________________.

10. Longest gap with no commit: from ______________________________ to ______________________________, ______ days.

11. A session that ran over 60 minutes: date ______________________________, why ______________________________.

12. Commit count for the break, from `git log --since=2027-02-03 --until=2027-02-15 --oneline | wc -l`: ______

13. One session where what I did differed from the target in `CNY_BUILD_PLAN.md`: date ______________________________, the difference, and the note I added to `CNY_BUILD_LOG.md`: ______________________________

## 4: Feb 14 Session 2, final integration test

Run in a completely fresh directory. Tick each step as it passes.

- ☐  `git clone <url>`, `cd compmath-u4-cipher-toolkit`
- ☐  `--cipher shift --key 7 --text "hello"`
- ☐  `--cipher shift --key 7 --text "olssv"`
- ☐  `--cipher affine --key 5 --b 8 --text "hello"`
- ☐  `--cipher affine --key 5 --b 8 --text "<ciphertext printed by the affine line above>"`
- ☐  `--cipher brute --text "nkrru"`
- ☐  `python3 test_toolkit.py`
- ☐  `python3 demo_tamper.py`
- ☐  `python3 test_toolkit.py` again
- ☐  `cat README.md` shows four defense answers

| step | what I saw | PASS/FAIL |
| --- | --- | --- |
| shift hello | | |
| shift olssv | | |
| affine hello | | |
| affine ciphertext back through the same key | | |
| brute nkrru | | |
| test_toolkit | | |
| demo_tamper | | |
| test_toolkit again | | |
| README four answers | | |

14. Fresh directory I used: ______________________________

15. The affine ciphertext for `hello` at key 5, `b` 8 is ______________. Passing that ciphertext back through the same key gives ______________, which is `hello` only if the toolkit decrypts.

16. Number of the four README defense answers present: ______

17. A step that failed here, and what I did about it before 11:59 PM on Feb 15: ______________________________

## 5: Handing in on Feb 15

- ☐  Laptop with the repo, working copy, and `CNY_BUILD_LOG.md` complete
- ☐  Repo public, default branch `main`
- ☐  Log has one entry per session, with gaps explained

18. Log entries: ______. Gaps and the reason for each: ______________________________

19. Timed tamper demo, run in front of a classmate: ______ seconds (target is under 30).

20. The one full day I came closest to skipping, and what made me sit down anyway: ______________________________

21. One paragraph: what maintaining daily commits over a break taught me, and what I would do differently next time.

   _____________________________________________________________________

   _____________________________________________________________________

   _____________________________________________________________________

   _____________________________________________________________________
