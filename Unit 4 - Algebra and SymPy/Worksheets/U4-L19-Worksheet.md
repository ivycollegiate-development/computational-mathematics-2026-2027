# U4 L19 — Unit 4 Assessment

Name: ___________________________  Date: ____   Period: ______   Score: ______ / 50

Closed book, no laptop, no phone, no notes. 35 minutes. Show your arithmetic on every item that asks for it: a bare answer earns no credit. Method is marked over result. Do not erase; cross out and continue. Write your name on every page. Total 50 points: Section A 10, Section B 20, Section C 15, Section D 5.

## Section A: SymPy Verbs (10 points)

1. (A1, 3 pts) Write the SymPy code to:
   - declare a symbol `x`
   - expand `(x + 3)(x - 2)`
   - factor the result back
   - simplify `2*x/2`

_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________

2. (A2, 3 pts) What does `solve(x**2 - 4, x)` return? What does `solve(x**2 + 4, x)` return? Explain the difference in one sentence.

`solve(x**2 - 4, x)` returns: ______________________________________________

`solve(x**2 + 4, x)` returns: ______________________________________________

Difference: ______________________________________________________________

_____________________________________________________________________

3. (A3, 4 pts) A student writes:

```python
from sympy import expand
print(expand((x + 2)(x + 3)))
```

and it fails. Why does it fail? Write the corrected line.

Why: ____________________________________________________________________

_____________________________________________________________________

Corrected line: __________________________________________________________

## Section B: Modular Arithmetic & Ciphers (20 points)

4. (B1, 4 pts) List all values of `a` in `{1, 2, ..., 25}` that have a modular inverse modulo 26. (Hint: `gcd(a, 26) = 1`.)

_____________________________________________________________________
_____________________________________________________________________

5. (B2, 4 pts) Affine cipher: `encrypt(p) = (a*p + b) mod 26`. If `a = 5, b = 8`, what is the encryption of `h` (`p = 7`)? Show the arithmetic.

p = ______   arithmetic: ______________________________________________

result: ______________________________________

6. (B3, 4 pts) For the same cipher (`a = 5, b = 8`), what is the decryption formula? Compute `a_inv` and write the full decrypt function.

a_inv = ______   check: ________________________________________________

Decrypt formula: ______________________________________________________

Decrypt function:
_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________

7. (B4, 4 pts) Why does `a = 4` fail for affine cipher modulo 26? What does the ciphertext look like when you encrypt `hello` with `a = 4, b = 0`? (Conceptual answer, no code needed.)

_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________

8. (B5, 4 pts) Brute-force shift cipher on ciphertext `khoor` (5 letters). The top candidate is `hello` at shift 3. Name **two reasons** why this might be the wrong key even though `hello` is a valid English word.

Reason 1: ______________________________________________________________

_____________________________________________________________________

Reason 2: ______________________________________________________________

_____________________________________________________________________

## Section C: Hashing & Integrity (15 points)

9. (C1, 3 pts) You change one character in a 10 MB file. How many of the 64 hex characters in its SHA-256 digest change? Why does this matter?

_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________

10. (C2, 4 pts) A manifest contains:

```
a1b2c3  data/log_1.csv
d4e5f6  data/log_2.csv
```

You tamper with `log_2.csv`. The manifest check reports `CHANGED  data/log_2.csv`. What two things does this tell you, and what one thing does it NOT tell you?

It tells me (1): ________________________________________________________

(2): ___________________________________________________________________

It does NOT tell me: ___________________________________________________

_____________________________________________________________________

11. (C3, 4 pts) Hash chain vs. flat manifest. An attacker can edit files AND the manifest. Explain in two sentences:
   - how a flat manifest fails against this attacker
   - how a hash chain improves the situation
   - what a hash chain still cannot prevent

_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________
_____________________________________________________________________

12. (C4, 4 pts) Difference between integrity and authenticity. Complete:
   - A hash proves the data has not changed since ______________________________________________________.
   - A signature proves ______________________________________________________ wrote the data.
   - Why can't a hash alone establish authenticity?

_____________________________________________________________________

## Section D: Design Reasoning (5 points)

13. (D1, 5 pts) Your Cipher Toolkit's brute-force mode outputs a ranked list of candidates. A user asks: "Which one is the right key?" Write a **two-sentence** answer that is honest, technically accurate, and useful.

_____________________________________________________________________
_____________________________________________________________________

___

TURN IN: staple the pages in order, with your name on every page.
