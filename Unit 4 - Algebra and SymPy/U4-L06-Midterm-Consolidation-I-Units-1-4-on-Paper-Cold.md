# U4 L06 — Midterm Consolidation I: Units 1–4 on Paper, Cold (Full Period)

**LO:** find your own gaps across Units 1–3 before the midterm, and confirm that your four-day-old Unit 4 skills hold up on paper, in writing, with no machine to hide behind.

**No laptop today. Pencil, notebook, and your own brain.** This is the first
half of a two-day consolidation block. Today's job is not to learn anything. It
is to find out what you have been carrying without checking.

**Midterms are Jan 18–21.** That is six days from today, and today is the last
scheduled lesson before you start studying. Treat this as the diagnostic that
tells you how to spend those six days.

**Scope of the midterm.** The midterm paper covers Units 1, 2 and 3 only:
30 multiple-choice items, then written sections on Unit 1, Unit 2, Unit 3 and a
short code item. Section D today is a Unit 4 check. It is here because those
skills are four days old and because they carry straight into L07 to L09, not
because Unit 4 is on the exam. A poor Section D score sends you back to the
Unit 4 lessons, not to midterm review.

## PART 1 — SET THE CLOCK (3 min, at the start)

Write down the time you start. Write down the time you stop. The total at the
bottom of your paper is part of what you turn in.

**Rules for the next 50 minutes:**

- ☐  Pencil only. No phone, no laptop, no notes except the ones listed below.
- ☐  Show work. A bare answer is an answer I cannot give credit for, because I
     cannot tell a correct guess from a correct method.
- ☐  If you cannot do a question, write `SKIP` and move on. Coming back to it
     costs more than skipping cleanly.
- ☐  Mark every question where you were **guessing** with a `?`. Those are the
     most valuable marks on the page.

## PART 2 — THE PAPER CHECK (50 min)

### Section A — Working with Numbers (Unit 1) — 6 questions, ~10 min

A1. What does `7 / 2` evaluate to in Python 3, and what did it evaluate to in
Python 2? ______

A2. Why is `input()` always a string, and what single function would you wrap it
in to get a number back? ______

A3. What does this print, and why?

```python
total = 0
for i in range(1, 5):
    total += i
print(total)
```

______

A4. Give one input that would make this raise a `ValueError`, and say what
`int()` did. ______

A5. A program counts login attempts and should stop after 10,000. Which Python
type would you use, and what is the exact failure mode of the wrong one?
______

A6. Write the loop that prints the first 5 multiples of 7. ______

### Section B — Visualizing Data (Unit 2) — 4 questions, ~6 min

B1. Give the two reasons from L09 that a chart can be misleading. ______

B2. Why must `plt.savefig()` come **before** `plt.show()`? ______

B3. You have a chart of login success rate where the y-axis runs from 94% to
100%. Is that chart lying? Answer precisely. ______

B4. List the three checks a chart must pass before you show it to anyone.
______

### Section C — Describing Data with Statistics (Unit 3) — 6 questions, ~10 min

C1. Write the `k` you compute for `q1` when `n = 10` and `p = 0.25`, under the
`k = (n-1) x p` convention. ______

C2. For a sorted list of 10 values, which two indices does `k = 2.25` straddle,
and what is `q1`? ______

C3. Mean = 71, median = 79. What does that tell you about the shape, and in
which direction? ______

C4. Write the IQR fences, and state the rule for calling a point an outlier.
______

C5. A dataset of 500 rows is published in full. Name two specific things that
makes it identifying even with the names removed. ______

C6. Explain in one sentence what **generalization** does, and why it costs you
accuracy. ______

### Section D — Algebra and SymPy (Unit 4) — 8 questions, ~16 min (Unit 4 check, not on the midterm)

D1. What is the difference between `3*x` and `3*x*` in Python, and what does it
mean that Python accepts the first? ______

D2. Expand and factor `(x - 4)(x + 4)`, and name the identity you used. ______

D3. Solve `5x - 7 = 3x + 9`. Show the rearrangement. ______

D4. `x² + 2x + 5 = 0`. Give the discriminant and state how many real roots
there are. ______

D5. What does `solve` return for `solve([x + y - 1, x + y - 2], [x, y])`, and
what does that answer *mean*? ______

D6. `solve([x - y - 1], [x, y])` returns a dict whose value still contains `y`.
Give the two different mathematical situations that produce this, and say which
one a program cannot distinguish. ______

D7. `(-3) % 5` in Python. What is it, and what rule produces that answer?
______

D8. Why does `0` have no multiplicative inverse in `Z_n`, and what does that
have to do with a modulus of `100`? ______

## PART 3 — THE DIAGNOSTIC (12 min, after the timer stops)

This is the graded part. The paper above tells me what you got right. This
tells me what to do about the rest.

Go back through and build this table. **Be honest in the "why" column — a vague
why is worth nothing and I will say so.**

| section | questions I got right | questions I got wrong | questions I guessed |
|---|---|---|---|
| A (Unit 1) | /6 | | |
| B (Unit 2) | /4 | | |
| C (Unit 3) | /6 | | |
| D (Unit 4) | /8 | | |

Then, in writing:

1. The **weakest section** is ______. Not the lowest score — the one where you
   had the most `?` marks. A section you scored 3/6 with no guesses is in better
   shape than one you scored 4/6 by guessing.
2. Two specific concepts I will not be able to do under exam pressure:
   ______ and ______
3. For each one, the **specific thing** I need to do about it in the next six
   days. Not "review Unit 3" — that is not a plan. An actual action. ______
4. One concept I thought I knew and did not. ______
5. One concept I thought I did not know and did. ______

Number 5 is not a joke question. Everyone has one, and finding it matters,
because it tells you your self-assessment is off in a specific direction that
you can correct.

## PART 4 — BUILD THE SIX-DAY PLAN (10 min)

Six days: Jan 13, Jan 14, Jan 15, weekend, then exams. Fill this
in now, in pencil, and bring it to L09.

| day | what I study | how long | what I will produce as evidence |
|---|---|---|---|
| Jan 13 | | | |
| Jan 14 | | | |
| Jan 15 | | | |
| Jan 16 | | | |
| Jan 17 | | | |

The last column is the part that matters. **"Review statistics" is not evidence.
Re-deriving the `k` formula from scratch with no notes, on paper, and checking
it against L08, is evidence.** I will ask you at L09 what you produced.

- ☐  My two priority concepts from Part 3 #2 are scheduled on which days:
     ______
- ☐  Have I left a full day with nothing scheduled, on purpose, for sleep?
     Yes / No

That last one is a real question and I will not be impressed by a No.

## TURN IN (Google Classroom, due 11:59 PM tonight)

1. One photo of the **complete Part 2 paper**, all sections, work shown, start
   and stop times written
2. One photo of the **Part 3 diagnostic** and the **Part 4 six-day plan**
3. One paragraph: your answer to Part 3 #5 — the thing you thought you did not
   know and did

**The paper is graded on method, not on getting every answer.** A clean,
well-reasoned wrong answer scores higher than a bare correct one, and I will
mark it that way. The diagnostic is graded on whether the six-day plan is
specific enough to actually follow.

## 📋 PREVIEW OF L08

**Next:** L07 is on the machine — hashing for data integrity, the other half of
the Unit 4 story, and the direct application of everything in today's Section D.
Then L08 gives you back your error log, and L09 is the full paper
check under exam conditions.

**Bring to L08:** laptop, your error log, and this paper.

## 🇹🇼 TAIWAN CONTEXT

The midterm week runs Jan 18–21 and Unit 4 continues on Jan 22. Today is the
last lesson before your exam block opens, which is exactly why it is a
diagnostic and not a lesson. If you are going to use a calculator on the exam,
the habit to build tonight is checking SymPy's answers against your own
arithmetic once — as you saw in L04, `36/19` is not always what it looks
like.
