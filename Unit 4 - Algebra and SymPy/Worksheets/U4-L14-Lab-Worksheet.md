# U4 L14 — Build Day 4: Manifest on Every Run, Tamper Demo, Final Sweep

Name: ___________________________  Date: ____  Period: ____

Machine day. Work top to bottom at the terminal and tick each box as that step is finished. Every line I copy onto this sheet comes off my own screen: output copied exactly, exit codes as printed. Keep the sheet beside the laptop; a blank I cannot fill is a step I did not run.

## 0: Before I start

- ☐  `cd ~/compmath-u4-cipher-toolkit`, then `git pull`, then `ls`
- ☐  Six files listed: `toolkit.py`, `symkit.py`, `modkit.py`, `integrity.py`, `test_toolkit.py`, `README.md`
- ☐  `python3 test_toolkit.py` prints `all tests passed` before I edit anything

1. Last line of `python3 test_toolkit.py` before any edit: ______________________________

## 1: Manifest on every run

- ☐  `verify_manifest_or_die()` is defined in `toolkit.py`
- ☐  It is the first call in `main()`, above the `argparse` lines
- ☐  `integrity.build_manifest(MANIFEST_FILES, "manifest.sha256")` runs after a successful cipher
- ☐  `MANIFEST_FILES` lists all six files, `README.md` included

| run | what I did first | exit code | first line on stderr, or the output |
| --- | --- | --- | --- |
| A | nothing, normal run | | |
| B | added one comment line to `toolkit.py` | | |
| C | `git checkout toolkit.py` | | |

2. Run B exited with code ______ and stderr began ______________________________________

3. Run B printed no ciphertext. Name the function and the line inside it that stopped the run, and say why that call has to sit before the parser does any work.

   _____________________________________________________________________

4. Run C printed: ______________

5. Prediction first: what does `python3 toolkit.py --cipher shift --key 7 --text "hello"` do in a fresh clone where `manifest.sha256` was never committed? My prediction: ______________________________. Then test it: `mv manifest.sha256 manifest.sha256.bak`, run the same command, and record the exit code ______ and the last line on screen ______________________________________. Restore with `mv manifest.sha256.bak manifest.sha256`.

6. From the lesson's point of view this case is not on any checklist. In one sentence: is a missing manifest handled the way a user would want, and what is the smallest change that would fix it?

   _____________________________________________________________________

## 2: One-command tamper demo

- ☐  `demo_tamper.py` created in the repo root
- ☐  `python3 demo_tamper.py` finishes and prints `DEMO COMPLETE`
- ☐  All five numbered stages appear in the output

| stage | what the demo printed (exact) | exit code shown |
| --- | --- | --- |
| 1. Fresh run | | |
| 2. Manifest exists | | |
| 3. Tampering | | |
| 4. Run after tamper | | |
| 5. Restore | | |

7. Stage 2 prints `First line: ...`. Write its two fields in order: field 1 ______________________________ (______ characters long), field 2 ______________________________.

8. The demo asserts `"CHANGED: toolkit.py" in err`. Which line inside `verify_manifest_or_die()` puts the word CHANGED on screen, and why does the path read `toolkit.py` rather than the full path of the file?

   _____________________________________________________________________

9. The comment above stage 3 says "change ONE character", but the code appends a whole line. Instead, add one space to the end of `toolkit.py`, run the toolkit, and record the first line on stderr: ______________________________. Then `git checkout toolkit.py`. So the number of characters changed (matters / does not matter): __________

10. After the demo finishes, `git status --short` prints: ______________________________. Why is `toolkit.py` not listed as modified? ______________________________

11. Run `python3 demo_tamper.py` a second time. Exit code ______. Why the second run starts from the same state as the first: ______________________________

## 3: Final edge-case sweep

- ☐  `python3 test_toolkit.py` prints `all tests passed`
- ☐  `python3 demo_tamper.py` prints `DEMO COMPLETE`
- ☐  `python3 test_toolkit.py` again prints `all tests passed`

| # | check | how I verified it (command or test name) | PASS/FAIL |
| --- | --- | --- | --- |
| 1 | `test_toolkit.py` passes | | |
| 2 | `demo_tamper.py` completes | | |
| 3 | `test_toolkit.py` passes again after the demo | | |
| 4 | shift round-trips for keys -10 to 35 | | |
| 5 | affine round-trips for all 12 valid `a` | | |
| 6 | affine rejects every invalid `a` with a clear message | | |
| 7 | brute ranks the true key top 3 on 8 of 10 test strings | | |
| 8 | manifest updates on every successful run | | |
| 9 | manifest catches a change to any of the six files | | |
| 10 | no traceback reaches the user for any input | | |

12. Of the ten rows, the one that was red when I first ran the sweep: __________. What I changed: ______________________________

13. `--key -10` gave __________ and `--key 35` gave __________ for `--text "hello"`.

14. `python3 toolkit.py --cipher affine --key 4 --b 7 --text "hello"`: exit code ______, and the message on screen was ______________________________

15. If the traceback from question 5 is still there, row 10 cannot be ticked honestly. Did I fix it (what change) or leave it (what I wrote in the row 10 note)?

   _____________________________________________________________________

## 4: Turn in

- ☐  Full output of `python3 demo_tamper.py` pasted to the Classroom assignment
- ☐  Full output of `python3 test_toolkit.py` pasted to the Classroom assignment
- ☐  `git commit -am "L14: final sweep green" && git push`
- ☐  `git log --oneline -1` copied below

16. My final commit (short hash and message): ______________________________

17. One sentence for the Classroom box: the one thing I would still fix if I had one more build day.

   _____________________________________________________________________
