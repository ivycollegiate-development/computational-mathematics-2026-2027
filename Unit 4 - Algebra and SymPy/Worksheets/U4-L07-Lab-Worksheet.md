# U4 L07 — Lab: Hashing for Integrity: Detecting Change — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Work top to bottom in your terminal. Change each ☐ to ☑ as you finish that step. `hashlib` is part of the standard library, so there is nothing to install and no SymPy in this lesson. Record what your own screen prints.

## 0: Set up

☐  Open the terminal in the Unit 4 lab repo:  **`cd ~/compmath-u4-sympy-lab`**

☐  **`git pull`** then **`ls`**. `modkit.py` from L05 is there.

☐  Make the file **`integrity.py`** in the repo. It is today's deliverable.

## 1: What a hash is

Type the `digest` function and the three `print` lines from Part 1 of the lesson into `integrity.py` and run them.

| call | I predict it prints | it actually printed |
| --- | --- | --- |
| `len(digest("hello"))` |  |  |
| `digest("hello")` |  |  |
| `digest("hello") == digest("hello")` |  |  |

1. `len(digest("hello"))` = ______   First 16 characters of `digest("hello")`: ______________________   The equality printed: ______

2. Run it on `"hello"` and `"Hello"`. One character of case changed. How many of the 64 characters changed? ______

3. Change one character in the middle of a 500-character string. How many of the 64 output characters changed? ______

4. What would it mean if a change to the input changed only a few of the output characters? What attack does that enable?

   _____________________________________________________________________

Now the four nearly identical strings. Compute each `sha256(s)[:8]` yourself and record it.

| string | `sha256(...)[:8]` |
| --- | --- |
| `"0"` |  |
| `"1"` |  |
| `"2"` |  |
| `"3"` |  |

5. One digit changes in, eight hex characters come out. What is the property called, and what is it for? ______

## 2: Build the integrity checker

☐  `integrity.py` exists with `file_digest`, `build_manifest` and `check_manifest`.

☐  The docstring at the top answers the five questions at the end of this sheet.

☐  Run the block that creates `data/log_1.csv`, `data/log_2.csv`, `data/log_3.csv` and builds the manifest.

6. Paste the three manifest lines as printed (the digest is 64 characters; record the first 12 of each):

   `log_1.csv` ____________  `log_2.csv` ____________  `log_3.csv` ____________

7. Status of each file at this point: `log_1.csv` ______  `log_2.csv` ______  `log_3.csv` ______

Now **tamper**: change exactly one character in `data/log_2.csv`, the `f` in `fail` to an `F`. Run `check_manifest()` again and fill the table.

| file | digest before (first 12) | status before | digest after (first 12) | status after |
| --- | --- | --- | --- | --- |
| `log_1.csv` |  |  |  |  |
| `log_2.csv` |  |  |  |  |
| `log_3.csv` |  |  |  |  |

8. Which file changed status, and what is its new digest prefix? ______

9. Compare the old and new digest of `log_2.csv`. **How many of the 64 hex characters stayed the same?** ______

10. The other two files stayed `OK`. Why does that matter for real triage? ______

    _____________________________________________________________________

## 3: The hash chain

☐  Add `chain(records)` to `integrity.py` and run the two calls.

11. `chain(["a", "b", "c"])` = ______  `chain(["a", "x", "c"])` = ______

12. Both are 16 hex characters. How many possibilities for the second record does that leave an attacker who knows the format? ______

    _____________________________________________________________________

13. Chaining protects the order and contents. What does it still not prevent? ______

    _____________________________________________________________________

14. A hash proves the data has not changed since someone wrote the hash down; a signature proves who wrote it. What does the hash on its own fail to establish?

    _____________________________________________________________________

## 4: What a hash does not prove

Three claims people make that are all false. Fill the reason column yourself, then answer below.

| claim | true? | why not |
| --- | --- | --- |
| "the hash is encrypted" |  |  |
| "you can decrypt a hash to get the data back" |  |  |
| "matching hashes mean the data is correct" |  |  |

15. Claim 1, why not: ______________________________________________________

    _____________________________________________________________________

16. Claim 2, why not: ______________________________________________________

    _____________________________________________________________________

17. Claim 3: the hash proves the bytes are unchanged, not correct. What happens if the data was wrong *before* it was hashed?

    _____________________________________________________________________

18. A log file where an attacker has both write access and the manifest. Can you detect the tampering with hashing alone?  Yes / No, because ______

    _____________________________________________________________________

The five docstring questions. Write your short answers here too; the same words are fine.

19. Q1: What does a matching hash prove, and what does it NOT prove?

    _____________________________________________________________________

20. Q2: Why must the file be read in binary mode, not text mode?

    _____________________________________________________________________

21. Q3: What is the difference between a manifest and a signature?

    _____________________________________________________________________

22. Q4: Why can an attacker who can WRITE a file also change the manifest?

    _____________________________________________________________________

23. Q5: What does a hash chain add over a plain list of hashes?

    _____________________________________________________________________

## Turn in

1. `integrity.py` pushed, with its five-question docstring answered.
2. This sheet, with your Part 2 output before tampering and after tampering in the table.
3. The Part 4 table, all three claims answered with a reason.
4. One paragraph in your notebook: the difference between integrity and authenticity, written for someone who has never heard the word "signature".
