# U4 L11 — Lab: Repo Structure and Round Trips — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Build day. Work top to bottom in your terminal. Tick each ☐ as you finish that step. Every number you write comes off your own screen. Keep this sheet on the desk all period.

## 1: Repo skeleton (10 min)

☐  **`mkdir compmath-u4-cipher-toolkit`**

☐  **`cd compmath-u4-cipher-toolkit`**

☐  **`git init`**   then   **`git branch -M main`**

☐  Copy your three modules in:

    **`cp /path/to/symkit.py .`**   **`cp /path/to/modkit.py .`**   **`cp /path/to/integrity.py .`**

☐  Create the minimal `toolkit.py` from the lesson listing and save it in the repo root.

☐  Repo created, public, default branch `main`. What **`git branch`** printed: ______________

☐  Three modules copied in, plus `toolkit.py`. What **`ls`** printed: ______________________________

☐  **`python3 toolkit.py --cipher shift --key 7 --text "hello"`** runs.

    Printed: ______________   Exit code: ______

☐  **`python3 toolkit.py --cipher affine --key 5 --b 8 --text "hello"`** runs.

    Printed: ______________   Exit code: ______

☐  **`python3 toolkit.py --cipher brute --text "khear"`** runs.

    Printed: ______________________________________________

☐  First mode that failed, and the last line it printed:

_____________________________________________________________________

☐  **`git add . && git commit -m "L11: initial structure" && git push`**

1. The lesson says "do not code anything until the structure exists and is pushed". Why does the order matter to a classmate?

_____________________________________________________________________

2. Run **`git status`** after the push. What does it say, and why does that matter to a classmate?

_____________________________________________________________________

3. Which command in this part guarantees the default branch is `main`? What breaks for a grader if the branch is `master`?

_____________________________________________________________________

4. `git init` and `git clone` both create a repository. Which one do you use in Part 1, which one in Part 2, and which directory are you in for each?

_____________________________________________________________________

## 2: Round-trip checklist (20 min)

The only definition of "working" that matters: a fresh clone passes.

☐  In a **DIFFERENT** directory: **`git clone <your-repo-url>`**   then   **`cd compmath-u4-cipher-toolkit`**

☐  **`python3 toolkit.py --cipher shift --key 7 --text "hello"`**

☐  **`python3 toolkit.py --cipher affine --key 5 --b 8 --text "hello"`**

☐  **`python3 toolkit.py --cipher brute --text "khear"`**

☐  **`python3 test_toolkit.py`**

Fill in the actual output for each command in the clone.

| command | actual output | PASS/FAIL |
|---|---|---|
| `shift --key 7 --text "hello"` |  |  |
| `shift --key 7 --text "olssv"` (decrypt) |  |  |
| `affine --key 5 --b 8 --text "hello"` |  |  |
| `affine --key 5 --b 8 --text "<ciphertext>"` (decrypt) |  |  |
| `brute --text "khear"` |  |  |
| `python3 test_toolkit.py` |  |  |

☐  All six rows show PASS

☐  `manifest.sha256` exists after each run. File that actually exists after a run: ______________

☐  Editing one character in `toolkit.py` makes `integrity.check_manifest()` report CHANGED.

5. Which row was the first FAIL, and what did the error line say?

_____________________________________________________________________

6. Two rows say "(decrypt)". What did you have to add or change in `toolkit.py` to make those rows PASS? If nothing: what did the row actually print?

_____________________________________________________________________

7. Why must the clone be in a DIFFERENT directory? What does that rule out?

_____________________________________________________________________

8. After the tamper test, how did you restore the file, and what did `check_manifest()` report then?

_____________________________________________________________________

9. `manifest.sha256` is checked with `integrity.check_manifest()`. Why is the manifest committed instead of kept on your laptop?

_____________________________________________________________________

## 3: Brute force stub (10 min)

Add `brute_force_shift(text)` to `modkit.py`. It returns `[(k, plaintext), ...]` for all 26 shifts.

☐  `brute_force_shift` added to `modkit.py`

☐  **`python3 toolkit.py --cipher brute --text "khear"`** prints 26 lines. Number of lines printed: ______

☐  One of them is recognizably English. Most readable line and its `k`: ______________________________

10. The function returns all 26 pairs instead of just the best one. Why?

_____________________________________________________________________

11. Look down the 26 lines for `khear`. Does any line read as English? Which `k` gives the most readable output, and is it `hello`?

k = ______   is it `hello`?  yes / no

_____________________________________________________________________

12. A classmate says "the line that looks like English is the answer". Give one reason that is not a proof.

_____________________________________________________________________

## 4: Test driver skeleton (5 min)

☐  `test_toolkit.py` created from the lesson listing

☐  **`python3 test_toolkit.py`** prints `all tests passed`. What actually printed: ______________________________

☐  Pushed to the repo: **`git add . && git commit -m "L11: test driver" && git push`**

13. List the four test names in the driver. Which one only checks that a file exists?

_____________________________________________________________________

14. `run()` uses `sys.executable` instead of the word `python3`. Why does that matter on a lab machine?

_____________________________________________________________________

15. Delete one file that the manifest lists, then run `toolkit.py`. What error came out? Put the file back before you continue.

_____________________________________________________________________

16. Copy the four result lines the driver printed here:

_____________________________________________________________________

## Turn in

- Repo URL (public, default branch `main`).
- Screenshot or paste of the six-row round-trip table with all PASS.
- Output of `python3 test_toolkit.py` showing `all tests passed`.
- One sentence: what is the one thing you are most worried about breaking before the Feb 15 deadline?

- Repo URL: ______________________________

- One sentence, the thing you are most worried about breaking before the Feb 15 deadline:

_____________________________________________________________________
