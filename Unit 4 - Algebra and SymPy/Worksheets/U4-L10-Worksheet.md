# U4 L10 — Cipher Toolkit Project Launch

Name: ___________________________  Date: ____  Period: ____

Project launch day. Work top to bottom and tick each ☐ as you finish that step. Part 2 is paper first: no laptop until those four answers are written. Answer in your own words; a copied sentence tells me nothing about what you understand.

## 1: What you are building (10 min)

A **Cipher Toolkit**: one command-line program that encrypts and decrypts with more than one cipher, and proves its own output is intact. Fill the two blank columns.

| # | Component | Comes from | What it does | Graded on |
|---|---|---|---|---|
| 1 | Shift cipher, encrypt + decrypt | `modkit.shift_cipher` |  | correctness |
| 2 | Affine cipher, encrypt + decrypt | `modkit.affine_cipher` |  | correctness, error handling |
| 3 | Brute-force solver for unknown `k` | new, you write it |  | does it distinguish a guess from a proof? |
| 4 | SHA-256 manifest of your source files | `integrity.py` |  | does tamper-detection actually run? |
| 5 | A written defense of your design | new, 1 page |  | reasoning quality |

1. Every cipher in this toolkit is a bijection on a finite set. In one sentence: what does that mean for a cipher when you know the key?

_____________________________________________________________________

2. Which of the five components do you already have working code for, and which one is new?

_____________________________________________________________________

3. The unifying idea says the toolkit must be honest about which of its claims are proofs and which are guesses. Which component is which?

_____________________________________________________________________

## 2: Design before code (12 min)

Paper first, no laptop. You will paste these answers into your `README.md`.

4. Which of your three modes (`shift`, `affine`, `brute`) is a **proof** of correctness, and which is an **exhaustive search**?

proof: ____________________  exhaustive search: ____________________

What is the difference, in one sentence each?

_____________________________________________________________________

5. Affine decryption calls `pow(a, -1, n)`, which raises `ValueError` when `gcd(a, n) != 1`. What does an attacker learn from that exception message?

_____________________________________________________________________

6. Is your error message too chatty? Say yes or no, and why, in one sentence.

_____________________________________________________________________

7. A wrong key can also produce readable text, like the word `ORIGIN` under ROT13. What makes your solver's output a **candidate** rather than a **conclusion**?

_____________________________________________________________________

8. Pick ONE and justify it in a sentence: "I will not implement frequency analysis, because ..." or "I will implement frequency analysis, and it will be wrong on short inputs because ..."

☐  I chose the first      ☐  I chose the second

_____________________________________________________________________

9. Write the first sentence of your 1-page defense here. Rough is fine; you will revise it at the end of the project.

_____________________________________________________________________

## 3: Set up the project (15 min)

Create the repo today so the build is not all crammed into February. Fill the middle column before you push.

| file | what goes in it |
|---|---|
| `README.md` |  |
| `toolkit.py` |  |
| `symkit.py` |  |
| `modkit.py` |  |
| `integrity.py` |  |
| `test_toolkit.py` |  |
| `manifest.sha256` |  |

☐  Repo created, **public**, default branch `main`. Branch on screen: ______________

☐  `symkit.py`, `modkit.py`, `integrity.py` copied in and importing cleanly:

    **`python3 -c "import symkit, modkit, integrity"`** printed: ______________________________

☐  **`python3 toolkit.py --cipher shift --key 7 --text "hello"`** round-trips.

    Printed ciphertext: ______________  Decrypted back: ______________

☐  **`python3 toolkit.py --cipher affine --key 5 --b 8 --text "hello"`** round-trips.

    Printed ciphertext: ______________  Decrypted back: ______________

☐  **`python3 toolkit.py --cipher brute --text <your 25 letters>`** finds something.

    Top line: ______________________________________________

☐  **`python3 test_toolkit.py`** printed: ______________________________

☐  `manifest.sha256` generated and committed. First line starts: ______________________________

☐  README has your Part 2 defense with the four questions answered.

☐  No pip installs. SymPy and the standard library only.

10. How would a classmate confirm your repo is public rather than private? Name the action, not the feeling.

_____________________________________________________________________

11. `manifest.sha256` is generated, not typed. Which command regenerates it, and why is it committed?

_____________________________________________________________________

12. "Importing cleanly" is one line on the checklist. What would a failure look like on screen?

_____________________________________________________________________

13. If something is missing from your Python, what does the lesson tell you to do instead of `pip install`?

_____________________________________________________________________

## 4: Test the things that will break (5 min)

Run each case. Write what actually printed, not what should print.

| case | input I ran | what actually printed | exit code | traceback? yes/no |
|---|---|---|---|---|
| `a = 4, n = 26` (not invertible) |  |  |  |  |
| `n = 1` (degenerate) |  |  |  |  |
| empty input |  |  |  |  |
| input with no letters at all |  |  |  |  |
| shift key `0` |  |  |  |  |
| shift key `26` |  |  |  |  |

☐  Each case either behaves sanely or raises a **clear** error

☐  No traceback leaks to the user

☐  Your error messages say what is wrong, not just that something broke

14. Run the edge-case rows. Does any case leak a traceback? What does the CLI print for `a=4`, and with what exit code?

_____________________________________________________________________

15. Quote the message for `a=4`. Does it name the invalid value? Does it list the valid keys?

_____________________________________________________________________

16. Which case cannot be reached from the CLI, and which function raises its error?

_____________________________________________________________________

17. The full edge-case table (eight rows) is tested on U4 L12. Which case here do you expect to be hardest to make clean, and why?

_____________________________________________________________________

## 5: What "done" means (3 min)

You are done when a classmate who has never seen your code can clone the repo, run one command, and get correct output on all three ciphers.

| When | What | What I will have finished by then |
|---|---|---|
| Jan 22 | Repo live, three ciphers round-trip, defense drafted |  |
| Jan 28 | Brute-force solver working, test driver green |  |
| Jan 29 | Edge cases handled, manifest generated, defense revised |  |
| CNY Feb 3 to 14 | Build days. Laptop. Short sessions, push often. |  |
| Feb 15 | Everything finished. Final checks, final push |  |
| Feb 16 | Demo. Unit 4 complete |  |

18. Rewrite the "done" standard in your own words. What would code look like if it only worked on your laptop?

_____________________________________________________________________

19. Which milestone is the riskiest for you, and what one thing will you do about it this week?

_____________________________________________________________________

20. Over the break the lesson says: 30-minute blocks, one component per session, commit at the end. Write your first session: which component, when, and what you will commit.

_____________________________________________________________________

21. If you finish early, what does the lesson say is the best use of the time?

_____________________________________________________________________

22. One sentence: which claim in your toolkit so far is a proof, and which is still a guess?

_____________________________________________________________________

## Turn in

- Public repo, default branch `main`, linked in Classroom.
- All three cipher modes round-trip correctly.
- `test_toolkit.py` prints `all tests passed` in a **fresh clone**.
- `manifest.sha256` committed, and you can demonstrate that editing one character of `toolkit.py` makes verification fail.
- The five edge cases from Part 4, each with its real output.
- README with your four-part defense, revised from Part 2.
- Tracker shows the five milestones with dates.

This sheet is checked for Part 2, the Part 4 table, and Part 5.
