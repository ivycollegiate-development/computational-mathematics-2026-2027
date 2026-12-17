# U4 L05 — Lab: Modular Arithmetic: The Algebra Underneath the Cipher — Follow-Along Sheet

Name: ___________________________  Date: ____  Period: ____

Work top to bottom in your terminal. Change each ☐ to ☑ as you finish that step. Write your prediction **before** you press Enter: the prediction column is the graded one. Every number on this sheet comes off your own screen. `modkit.py` is the deliverable; `l05_lab.py` is your scratch file.

## 0: Set up

☐  Open the terminal in the Unit 4 lab repo:  **`cd ~/compmath-u4-sympy-lab`**

☐  **`git pull`** then **`ls`**: `symkit.py` and `test_symkit.py` from L02 to L04 are there.

☐  Make the scratch file:  **`l05_lab.py`**  Parts 1, 2, 3 and 5 go in it. `modkit.py` is a separate file and is the deliverable.

☐  Do not pip install anything. If SymPy is missing, stop and say so.

## 1: Why `(-3) % 5` is not `-3`

Type the five `print` lines into `l05_lab.py`. Predict each one first, then run it.

| expression | I predict it prints | it actually printed | surprise? why? |
| --- | --- | --- | --- |
| `(-3) % 5` |  |  |  |
| `-3 % 5` |  |  |  |
| `3 % 5` |  |  |  |
| `15 % 5` |  |  |  |
| `15.5 % 5` |  |  |  |

1. The five printed values, in order: ______________________

Now the SymPy block, which makes the modulus explicit rather than implied.

| expression | I predict it prints | it actually printed |
| --- | --- | --- |
| `Mod(-3, 5)` |  |  |
| `simplify(Mod(x + 7, 3) - Mod(x + 7, 3))` |  |  |
| `(x + 7) % 3 == Mod(x + 7, 3)` |  |  |

2. On a 12-hour clock: `(9 - 4) % 12` = __________ and `(4 - 9) % 12` = __________

3. Why does that asymmetry matter? One sentence.

   _____________________________________________________________________

4. Which SymPy line printed `True`, and what does that establish about `%` and `Mod`?

   _____________________________________________________________________

## 2: Arithmetic in `Z_n`

☐  Type the `z(a, n)` function and the three `print` lines from Part 2 of the lesson, then run them.

5. First list ____________  Second list ____________  Third list ____________

Fill in the table. The last row is the one the lesson says falls apart.

| property | holds in Z_7? | what would break it |
| --- | --- | --- |
| commutativity of `+` |  |  |
| associativity of `+` |  |  |
| distributivity of `*` over `+` |  |  |
| a multiplicative identity `1` |  |  |
| every element has a multiplicative inverse |  |  |

6. Which row fails? Name the element with no inverse and say in one line why no other number can give it one.

   _____________________________________________________________________

☐  Run the `factorint` loop for `(7, 26, 91, 100, 97)` and record it as printed.

| n | factors (as printed) | invertible | of |
| --- | --- | --- | --- |
| 7 |  |  |  |
| 26 |  |  |  |
| 91 |  |  |  |
| 100 |  |  |  |
| 97 |  |  |  |

7. Which of those five `n` is the interesting one for a cipher alphabet, and why? ______

   _____________________________________________________________________

8. Look at the factorizations. What is the pattern connecting "has an inverse" to the factorization?

   _____________________________________________________________________

9. The lesson says the same loop written with `pow(a, -1, n)` instead of `math.gcd` would have died partway through. On which `n` and which `a` would it have died, and why?

   _____________________________________________________________________

## 3: Inverses and Fermat's little theorem

☐  Run the two `pow` lines and the congruence search from Part 3 of the lesson.

10. `pow(3, -1, 26)` = ______  Check it by multiplying: __________ = __________ (mod 26)

11. Paste the exact message printed when `pow(13, -1, 26)` fails: ______________________

12. The congruence search printed ____________ . Show the route through the inverse: `3⁻¹` = ______, then ______ × 2 = ______

☐  Run the Fermat block for `p = 5`, then `p = 7`, then `p = 8`.

13. `p = 5`: ____________  `p = 7`: ____________  All ones for `p = 7`? ______

14. `p = 8` printed ____________ . Which `a` broke it first, and what did the other even values and the odd values print?

   _____________________________________________________________________

☐  Run the `isprime` and `factorint` block for `2**7 - 1`, `2**11 - 1` and `2**13 - 1`.

| value | `isprime` | `factorint` |
| --- | --- | --- |
| `2**7 - 1` |  |  |
| `2**11 - 1` |  |  |
| `2**13 - 1` |  |  |

15. `2**11 - 1` = ______ . How many prime factors did you have to try before one divided it, and which prime was it? ______

16. Why does one big factor found quickly matter more than the size of the number?

   _____________________________________________________________________

17. Write the public key sentence in your own words: a public key is easy to ______ and hard to ______, because ______

## 4: Build `modkit.py`

☐  `modkit.py` exists with `validate_modulus`, `shift_cipher`, `affine_cipher` and `modulus_report`.

☐  The docstring at the top answers the five questions below.

☐  Run the round-trip block and fill the table.

| message | encrypted | decrypted | OK or FAIL |
| --- | --- | --- | --- |
| `attackatdawn` |  |  |  |
| `hello world` |  |  |  |
| `the quick brown fox` |  |  |  |

18. Did every row end in `OK`? ______  If not, paste the failing row and the one-line cause.

   _____________________________________________________________________

19. Paste the exact message from `modkit.affine_cipher("hi", 13, 3, decrypt=True)`: ______

    What was raised: ______________________

20. `modkit.modulus_report(2)`: did it raise? ______  `invertible_count` = ______  `invertible_fraction` = ______

The module docstring answers five questions. Write your short answers here too. The same words are fine.

21. Q1: Why must every function validate `n > 1`? What breaks at `n = 1`?

   _____________________________________________________________________

22. Q2: Why do we use `pow(a, -1, n)` instead of `a / a` in reverse?

   _____________________________________________________________________

23. Q3: What does a `ValueError` from `pow(a, -1, n)` actually tell an attacker?

   _____________________________________________________________________

24. Q4: Why is "is the modulus prime" a different question from "is the modulus large"? Which one actually protects the cipher?

   _____________________________________________________________________

25. Q5: Which function here would be worst to ship broken, and what breaks first?

   _____________________________________________________________________

## 5: The attack, written out

Ciphertext: `dwwdfndwgdzq`

☐  Write the loop that decrypts with every shift and run it:

    for k in range(26): print(k, modkit.shift_cipher("dwwdfndwgdzq", k, decrypt=True))

26. The shift that produced readable English: k = ______  Plaintext: ______________________

27. Why does that work with **zero** information about the key? ______

   _____________________________________________________________________

28. `affine_cipher` with `a = 7, b = 3` uses 312 keys. How would you break it, and how many tries? ______

   _____________________________________________________________________

29. An affine cipher over a 97-letter alphabet: how many invertible `a` values? ______  Say how you know: ______

30. A company tells you its cipher uses a modulus of 100. What is the first thing you should *not* do? ______

   _____________________________________________________________________

## Turn in

1. `modkit.py` and your round-trip test, pushed.
2. This sheet, with the Part 2 property table complete, including the row where the answer is "no".
3. Your Part 3 answers, with the `p = 8` failure named.
4. Your Part 5 answers, especially 30, in your own words.
5. One paragraph in your notebook: the public key sentence from question 17, written for a classmate who has never heard of factoring.
