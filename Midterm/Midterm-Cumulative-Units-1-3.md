# Midterm Cumulative Assessment, Units 1-3 (Paper)

**Unit:** cumulative, Units 1, 2 and 3: Working with Numbers, Visualizing Data, Describing Data with Statistics
**Type:** Paper, closed-book, no computer
**Time:** 90 minutes
**Points:** 100 (Part A 30 points, Part B 70 points)
**Weight:** 10% of the term grade (Syllabus, Midterm and Final Exam)
**Version:** v1, 17 December 2026

---

## COVERSHEET

Name: ______________________________

One thing from Units 1-3 you feel confident about: ______________________________

One thing you hope is NOT on this test: ______________________________

(This does not change the test. It tells me where to spend review time.)

---

## TODAY'S PURPOSE

100 points, 90 minutes. Part A is 30 multiple-choice items worth 1 point each. Part B is 70 points of short written items in four sections: Unit 1, Unit 2, Unit 3, and one code item. Everything on this paper is something we built, broke or debugged together in Units 1, 2 and 3.

Put everything away except a pen or pencil. Show your work on every Part B item: a bare answer loses the method points named in the item. If an item stops you, write `SKIP` and move on. Answer the verb: a "why" wants a sentence, a "what" wants a value. Answer every multiple-choice item; there is no penalty for a wrong answer.

---

## PART A: MULTIPLE CHOICE (30 items, 1 point each = 30 points)

Circle one letter per item. The items cover Units 1, 2 and 3.

**1.** What does `7 // 2` evaluate to?
A. `3.5`
B. `3`
C. `4`
D. `3.0`

**2.** In Python 3, what type is the result of `7 / 2`?
A. `float`
B. `int`
C. `str`
D. `Fraction`

**3.** What type does `input()` always return?
A. `int`
B. `float`
C. `str`
D. `bool`

**4.** What exception does `int("banana")` raise?
A. `TypeError`
B. `NameError`
C. `IndexError`
D. `ValueError`

**5.** What does `17 % 5` evaluate to?
A. `3`
B. `0`
C. `2`
D. `3.4`

**6.** Which statement about `Fraction(1, 3)` and `1 / 3` is correct?
A. `Fraction(1, 3)` stores a float rounded to about 16 digits.
B. `1 / 3` is exact because Python 3 uses true division.
C. `Fraction(1, 3)` keeps a numerator and a denominator, so no rounding occurs.
D. `1 / 3` and `Fraction(1, 3)` are the same value, stored the same way.

**7.** Why does the calculator impose an explicit `10**15` ceiling when Python integers are unlimited?
A. Python integers overflow at `10**15` and raise `OverflowError`.
B. `int()` refuses input that large and raises `ValueError`.
C. The ceiling makes the arithmetic faster.
D. A `float` cannot represent every integer exactly past about `2**53`, so above the ceiling a value can change silently, and the ceiling makes the program refuse instead.

**8.** With `x = 0`, which expression evaluates to `False`?
A. `x == 0`
B. `x >= 0`
C. `x > 0 or x < 0`
D. `x <= 0`

**9.** A function begins `if c < -273.15: return "Below absolute zero. Refusing."` Which test value is refused?
A. `-273.15`
B. `-273.16`
C. `-273`
D. `0`

**10.** Which of these is a quietly wrong answer rather than a crash?
A. `7 / 0` stops with `ZeroDivisionError`.
B. `int("banana")` stops with `ValueError`.
C. A function prints a warning and returns `None`.
D. A temperature converter returns `85.78` where the correct answer is `100.0`.

**11.** Which chart type fits failed login counts for each of 30 consecutive days, when you want to show the trend over time?
A. scatter plot
B. histogram
C. line plot
D. bar chart

**12.** Which chart type fits the average GPA of each of four school districts, when you want to compare the four?
A. line plot
B. bar chart
C. histogram
D. scatter plot

**13.** Which chart type fits 500 `login_success_rate` values when you want the shape of the distribution?
A. line plot
B. scatter plot
C. bar chart
D. histogram

**14.** What are the three labels every chart must have?
A. legend, gridlines, source
B. title, x-axis label, y-axis label
C. title, legend, caption
D. x-axis label, y-axis label, color key

**15.** Why must `plt.savefig()` come before `plt.show()`?
A. `plt.show()` displays the figure and then clears it, so a `savefig` after it writes a blank image.
B. `savefig` can only write a file while the figure is still on screen.
C. `plt.show()` deletes the file if it already exists.
D. There is no difference; either order writes the same image.

**16.** A script draws a second chart without calling `plt.figure()` first. What goes wrong?
A. Both charts are drawn on the same axes, so the second overlaps the first.
B. Python raises `ValueError`.
C. A new window opens automatically for each chart.
D. Only the last chart is kept, but its axes and labels are correct.

**17.** What does `bins=20` do in `plt.hist(data, bins=20)`?
A. Draws 20 bars centred on each data point.
B. Drops values outside the first and last 20 points.
C. Uses 20 colors in the order given.
D. Divides the range of the data into 20 equal-width buckets.

**18.** In `plt.scatter(x, y, s=10, alpha=0.4)`, what does `alpha=0.4` change?
A. The marker size.
B. The transparency of each point, so overlapping points show density.
C. The number of points plotted.
D. The smoothing of the line between points.

**19.** What does `assert rows_in == rows_out + rows_dropped` catch that a plain `print` would not?
A. A cleaning logic bug such as a row dropped twice or lost, because the assertion halts the script on a mismatch.
B. Blank cells in the CSV.
C. The number of lines in the file.
D. The speed of the load step.

**20.** A histogram of `login_success_rate` by class period would show a bar for a period with only two reports. The privacy filter refuses groups smaller than 5. What do you do?
A. Publish it; period labels are not names.
B. Delete those two rows and publish the rest.
C. Publish it with a footnote that the period is small.
D. Combine that period with a neighboring period or suppress the bar.

**21.** Dataset, n = 11: `9, 12, 11, 10, 13, 11, 12, 11, 10, 11, 240`. Which measure of centre is most honest for this dataset?
A. mean
B. median
C. range
D. variance

**22.** Under `k = (n - 1) * p`, what is `k` for n = 10 and p = 0.25?
A. `2.25`
B. `2.5`
C. `2.75`
D. `1.5`

**23.** For a sorted list of 10 values, `k = 2.25`. Where does q1 sit?
A. Between `v[1]` and `v[2]`, one quarter of the way from `v[1]`.
B. Between `v[2]` and `v[3]`, one quarter of the way from `v[2]`.
C. Between `v[2]` and `v[3]`, three quarters of the way from `v[2]`.
D. Exactly at `v[2]`.

**24.** What is the lower fence for calling a point an outlier?
A. `q3 + 1.5 * IQR`
B. `q1 - IQR`
C. `q1 - 1.5 * IQR`
D. `median - 1.5 * IQR`

**25.** A dataset has mean 71 and median 79. What does that say about the shape?
A. Skewed left: the low values pull the mean below the median.
B. Skewed right: the high values pull the mean above the median.
C. Symmetric: the two measures would be equal.
D. Nothing; a mean and a median cannot differ.

**26.** A table has columns `student_id`, `birthdate`, `gender`, `grade` and `zipcode`. Which column is a direct identifier?
A. `birthdate`
B. `gender`
C. `grade`
D. `student_id`

**27.** What does it mean for a table to be k-anonymous?
A. Every row has at least k columns.
B. Every column has at least k distinct values.
C. Every combination of quasi-identifier values appears in at least k rows.
D. The table has at least k rows.

**28.** What does generalization do to a column such as `zipcode`?
A. Deletes the rows that hold rare values.
B. Adds random noise to every value.
C. Encrypts the value so only the analyst can read it.
D. Replaces the value with a less specific one, such as the first three digits, and costs accuracy.

**29.** A report states "Average response time = 1.2 seconds." The data: `0.8, 0.9, 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 50.0`. Which statement is correct?
A. The mean is 1.2, so the report is accurate.
B. The mean is 6.08 and the median is 1.25, so 1.2 is neither: it is one of the data values.
C. The mean is 1.2 and the median is 1.25, so the report is nearly right.
D. The mean and the median are both 6.08.

**30.** Your privacy filter refuses to publish any group smaller than 5. A table has one district-grade cell with 2 students. What is the correct action?
A. Suppress that cell or collapse the grades, because any published group must contain at least 5 people.
B. Publish the cell with a caveat that explains the small group.
C. Publish the cell, because absence counts are not sensitive.
D. Average the cell with another district's cell and report it as that district's value.

---

## PART B: SHORT WRITTEN ITEMS (70 points)

Show your work on every item. Where an item names a point value for a part, that part is marked on its own.

---

### SECTION A: UNIT 1, WORKING WITH NUMBERS (17 points)

**B1. (4 pts)** Give the value and the type Python produces for each expression.

- `7 / 2`: value ______ type ______
- `7 // 2`: value ______ type ______
- `7 % 2`: value ______ type ______
- Name one real use for `%` from this course: ______________________________

**B2. (3 pts)** `name = input("Age: ")` and the user types `12`.

- (a) What type is `name`? ______
- (b) Write the single wrapper call that turns `name` into a number you can add 1 to: ______
- (c) The user types `banana` instead. Name the exact exception that `int(name)` raises: ______

**B3. (3 pts)**

```python
try:
    age = int(input("Age: "))
except ________:
    print("That is not a number. Try again.")
```

- (a) Write the exception name that fills the blank: ______
- (b) A classmate suggests writing `except:` with no exception name instead. Give one thing a bare `except:` can hide. (2 pts)

______________________________________________________________

______________________________________________________________

**B4. (4 pts)**

```python
def c_to_k(c):
    if c < -273.15:
        return "Below absolute zero. Refusing."
    return c + 273.15
```

You test it with `-273.15`, `-273.16` and `-273`.

- (a) Which of the three test values is refused? ______
- (b) What does `c_to_k(-273.15)` return, and what is its type? value ______ type ______
- (c) A classmate writes the guard as `if c <= -273.15:`. What does their version get wrong? ______________________________________________________________
- (d) Python integers are unlimited, yet this calculator has an explicit `10**15` ceiling. In one sentence, why does the ceiling exist? ______________________________________________________________

**B5. (3 pts)** Read this code. You do not run it.

```python
total = 0.0
for price in ["3.50", "4", "1.25", "oops"]:
    try:
        total = total + float(price)
    except ValueError:
        print("Skipped:", price)
print("Total:", total)
```

- (a) What is the last line printed? ______
- (b) Which exception does the `"oops"` iteration raise before the `except` catches it? ______
- (c) Remove the `try` and `except` and run the same loop. What does the program do instead? ______________________________________________________________

---

### SECTION B: UNIT 2, VISUALIZING DATA (14 points)

**B6. (3 pts)** For each question name the chart type that fits: line, bar, scatter or histogram. One word each.

- (a) failed login counts for each of 30 consecutive days, showing the trend over time: ______
- (b) average GPA for each of four school districts, comparing the four: ______
- (c) 500 `login_success_rate` values, showing the shape of the distribution: ______

**B7. (3 pts)**

- (a) Name the three labels every chart must have: ______, ______, ______ (1 pt)
- (b) A classmate's bar chart of average GPA starts its y-axis at 2.0 instead of 0. Is the chart lying? Answer precisely. ______________________________________________________________ (1 pt)
- (c) What must they write about the axis in `analysis.md`? ______________________________________________________________ (1 pt)

**B8. (4 pts)** `clean_threats.py` loads 1,000 rows and keeps 947. The 53 dropped rows are mostly days with a blank `login_success_rate`.

- (a) Write the one-sentence provenance statement for `analysis.md`. (2 pts)

______________________________________________________________

______________________________________________________________

- (b) The blank-rate rows are mostly low-success days. In one sentence, why does dropping them push the average `login_success_rate` up? (1 pt)

______________________________________________________________

- (c) The script ends with `assert rows_in == rows_out + rows_dropped`. Name one bug that this assertion catches and a plain `print` would not. (1 pt)

______________________________________________________________

**B9. (2 pts)** Your project team plots a histogram of `login_success_rate` by class period. One period has only two reports.

- (a) Name the rule that makes plotting that period a problem, and say why. (1 pt)

______________________________________________________________

- (b) What is the fix? (1 pt) ______________________________________________________________

**B10. (2 pts)** Two lines in the same script:

```python
plt.figure()
plt.savefig("chart.png", dpi=150, bbox_inches="tight")
plt.show()
```

- (a) Why must `savefig` come before `show`? (1 pt) ______________________________________________________________
- (b) A second chart is drawn later in the same script with no `plt.figure()` call before it. What goes wrong? (1 pt) ______________________________________________________________

---

### SECTION C: UNIT 3, DESCRIBING DATA WITH STATISTICS (29 points)

**B11. (4 pts)** Dataset, n = 11: `9, 12, 11, 10, 13, 11, 12, 11, 10, 11, 240`

- Mean = ______
- Median = ______
- Mode = ______
- Which measure of centre is most honest for this dataset, and why? ______________________________________________________________

**B12. (3 pts)** Same dataset.

- Range = ______
- Variance = ______
- Standard deviation = ______

Use the sample convention (divide by n - 1) and state it on your paper.

**B13. (4 pts)** Your `percentile(v, p)` uses `k = (n - 1) * p` with linear interpolation. For n = 16 and p = 0.25:

- `k` = ______
- `lo` = ______
- `hi` = ______
- If `v[3] = 5` and `v[4] = 9`, the 25th percentile = ______

**B14. (4 pts)** Dataset, n = 11, sorted:

`3, 4, 5, 7, 8, 9, 10, 12, 14, 15, 40`

- Five-number summary = ______
- IQR = ______
- Lower fence = ______
- Upper fence = ______
- Outliers = ______

**B15. (3 pts)** A report states: "Average response time = 1.2 seconds." The data:

`0.8, 0.9, 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 50.0`

- (a) Is the mean 1.2? ______
- (b) What is the median? ______
- (c) In one sentence, what should the report have said? ______________________________________________________________

**B16. (4 pts)** A table has columns `student_id, birthdate, gender, grade, zipcode`.

- (a) Which column is a direct identifier? ______
- (b) Which columns are quasi-identifiers? ______
- (c) You generalize `zipcode` to its first three digits and `birthdate` to year only. Is the resulting table k-anonymous for k = 5? Answer yes or no, then explain in one sentence. ______________________________________________________________

**B17. (4 pts)** This table has already been generalized to two quasi-identifiers. Each row is one person.

| zip3 | birth decade |
|---|---|
| 404 | 1980s |
| 404 | 1980s |
| 404 | 1990s |
| 404 | 1990s |
| 404 | 1990s |
| 406 | 1980s |
| 406 | 1990s |
| 406 | 1990s |
| 406 | 1990s |
| 406 | 1990s |
| 407 | 1980s |
| 407 | 1980s |

- (a) List every equivalence class and its size. (2 pts)

______________________________________________________________

______________________________________________________________

- (b) Is this table k-anonymous for k = 3? ______ (1 pt)
- (c) Name the smallest generalization that would make it k = 5, and give the new class sizes. (1 pt)

______________________________________________________________

**B18. (3 pts)** The principal asks you to publish, on the school website, average absence days by grade and by home district. Your privacy filter refuses to publish any group smaller than 5. There are 12 students in all; district 407 has 11 of them spread across three grades.

- (a) What will you actually publish? ______ (1 pt)
- (b) Which rule are you applying, and where did it come from? ______ (1 pt)
- (c) Write the two-sentence reply to the principal. It must state plainly what you will not publish and offer an alternative. (1 pt)

______________________________________________________________

______________________________________________________________

---

### SECTION D: WRITE CODE (10 points)

**B19. (10 pts)** Write `five_number(v)`. It takes a list of numbers and returns the tuple `(min, q1, median, q3, max)` using the `(n - 1) * p` linear interpolation convention. No imports except `math` if needed. It must not modify the caller's list, and it must not crash on a single-element list.

```python
def five_number(v):
    pass  # your code here
```

Show the index arithmetic you use for `lo`, `hi` and the weight.

---

## WORK SPACE

The remaining pages are your scratch paper. Label every calculation with the item number it belongs to (B11, B14, and so on) so you can find it again. Scratch work is not marked, but the method points in Part B are awarded from what you write beside the item, not from what you work out here.

If you finish early, recheck the items where you wrote `SKIP`, then check Part A for any item left blank.

Before you hand in:

☐  My name is on every page.
☐  Every Part A item has one letter circled.
☐  Every `SKIP` item has been attempted a second time.

## TURN IN

The paper, handed in before you leave. Name on every page.
