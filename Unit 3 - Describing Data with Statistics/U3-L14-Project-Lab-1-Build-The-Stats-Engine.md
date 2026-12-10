# U3 L14 — Project Lab 1: Build the Stats Engine

**LO:** build a reusable module that loads, validates, and summarises a dataset, so the dashboard never computes statistics ad hoc.

This is the first of five project labs. Today you build the **engine**. It
has no charts and no privacy logic — tomorrow's lab adds the gate, and the
day after adds the charts. The point of doing it this way is that every
number your dashboard shows comes from **one** tested function, not from
something you typed into a chart call at 11pm.

**Definition of done for today:** `stats_engine.py` imports cleanly, runs on
`data/u3_project_dataset.csv`, prints a summary block, and every number in that
block is checked by an assertion.

> **You have 45 minutes.** Five parts, one test block, one push. The outlier
> fence and the skew label that used to sit in this lab are not here any more —
> they moved to L21, where the whole hour is about what a fence does to a
> skewed dataset. Nothing in the dashboard needs them.

## PART 0 — SET UP (4 min)

```bash
cd ~/compmath-u3-stats-lab
git pull
git checkout -b u3-dashboard
pwd
ls data/u3_project_dataset.csv
```

`git pull` first — the starter files and the dataset comment line change between lessons, and a stale clone gives you stale numbers.

`pwd` must end in `/compmath-u3-stats-lab`, and `ls` must print the dataset path rather than `No such file or directory`. If either one fails you are in the wrong folder, and nothing below will work from there. `git checkout -b` creates the branch the first time; if it answers `fatal: a branch named 'u3-dashboard' already exists`, you made it on an earlier attempt — run `git checkout u3-dashboard` without the `-b`.

**Create the file — at the repo root, never inside `data/`:**

```bash
touch stats_engine.py
code stats_engine.py
```

`touch` makes the empty file so the editor has something to open; `code` opens it in the editor pane. Everything today goes in that one file.

Two checks before you type a line: the editor tab reads `stats_engine.py`, and the Explorer on the left shows it beside `data/`, not inside it. A tab reading `data/stats_engine.py` means you are standing in `data/` — run `rm data/stats_engine.py`, then `cd ..`, `pwd`, and create it again from the repo root.

`code` not found? Use `code-server stats_engine.py`. No editor pane either way? In the Explorer, right-click a blank area → **New File** → `stats_engine.py`, at the same level as `data/`.

The file is empty on purpose — PART 1 fills it. Every run today is `python3 stats_engine.py` from this folder, or `python stats_engine.py` if `python3` is not found.

## PART 1 — THE LOADER (8 min)

You have written this parsing pattern three times now. This time it becomes a
function, and it gets a guard.

```python
import csv

COMMENT = "#"

def load(path):
    """Load a data file that has a comment preamble, then a real header.
    Returns a list of dicts. Raises on a file with no data rows."""
    with open(path) as f:
        lines = [ln for ln in f.read().splitlines()
                 if ln.strip() and not ln.strip().startswith(COMMENT)]
    if len(lines) < 2:
        raise ValueError(f"{path}: need a header and at least one data row")
    rows = list(csv.DictReader(lines))
    if not rows:
        raise ValueError(f"{path}: header present but no data rows")
    return rows
```

One question before you move on, because it is the guard's whole logic: why is
the check `len(lines) < 2` and not `== 0`?

## PART 2 — THE STATISTICS (12 min)

Five functions. Every one takes a list of numbers and returns a number — none
of them touches a file or prints anything. That is what makes them testable.

```python
def mean(values):
    if not values:
        raise ValueError("mean of empty list")
    return sum(values) / len(values)

def median(values):
    s = sorted(values)
    if not s:
        raise ValueError("median of empty list")
    mid = len(s) // 2
    if len(s) % 2:
        return s[mid]
    return (s[mid - 1] + s[mid]) / 2

def percentile(values, p):
    """Linear interpolation at position (n-1) x p — the 'inclusive' method,
    same as the L08 lab. (statistics.quantiles defaults to 'exclusive' and
    returns different numbers on the same data.)"""
    s = sorted(values)
    if not s:
        raise ValueError("percentile of empty list")
    k = (len(s) - 1) * p
    lo = int(k)
    hi = min(lo + 1, len(s) - 1)
    if lo == hi:
        return s[lo]
    return s[lo] + (s[hi] - s[lo]) * (k - lo)

def stdev(values):
    """Population standard deviation."""
    if not values:
        raise ValueError("stdev of empty list")
    m = mean(values)
    return (sum((x - m) ** 2 for x in values) / len(values)) ** 0.5

def five_number(values):
    """(min, Q1, median, Q3, max) — the five numbers, in that order."""
    s = sorted(values)
    if not s:
        raise ValueError("five_number of empty list")
    return (s[0], percentile(s, 0.25), percentile(s, 0.50),
            percentile(s, 0.75), s[-1])
```

`five_number` is on the unit assessment, so it has to come from your own
fingers today — not from a copy-paste you cannot explain on paper.

## PART 3 — THE SUMMARY (8 min)

Now the function the dashboard will actually call. It takes **rows and a
column name**, so it can summarise any column without being rewritten.

```python
def numeric(rows, col):
    """Extract a column as floats, skipping anything non-numeric."""
    out = []
    for r in rows:
        try:
            out.append(float(r[col]))
        except (ValueError, TypeError):
            continue
    return out

def summarise(rows, col):
    """n, centre, spread and the five numbers for one numeric column."""
    values = numeric(rows, col)
    if not values:
        raise ValueError(f"no numeric values in {col}")
    lo_v, q1, med, q3, hi_v = five_number(values)
    return {
        "column": col,
        "n": len(values),
        "mean": mean(values),
        "median": med,
        "min": lo_v,
        "max": hi_v,
        "stdev": stdev(values),
        "iqr": q3 - q1,
    }

def group_summary(rows, col, by):
    """Summarise col for each value of by, in a stable order."""
    groups = {}
    for r in rows:
        groups.setdefault(r[by], []).append(r)
    return {key: summarise(grp, col) for key, grp in sorted(groups.items())}
```

Run it on the project data and **write the output in your notes**:

```python
rows = load("data/u3_project_dataset.csv")
print(f"{len(rows)} members, {len(rows[0])} columns\n")

for col in ("Age", "Monthly_Visits", "Spend_USD"):
    s = summarise(rows, col)
    print(f"== {col} ==  n={s['n']}")
    print(f"   mean={s['mean']:.2f} median={s['median']:.2f}")
    print(f"   min={s['min']:.2f} max={s['max']:.2f}")
    print(f"   stdev={s['stdev']:.2f} IQR={s['iqr']:.2f}")
```

Two numbers in that output matter more than the rest: the **mean** and the
**median** of `Spend_USD`. They sit far apart, and that gap is the reason the
dashboard shows a histogram instead of one average. On Dec 16 you will be
asked to name both in the defense, so write them down now.

## PART 4 — ASSERT YOUR ENGINE (8 min)

This is the part that separates a working program from a *reliable* one. A
test that asserts is a claim you can check.

```python
def test_engine():
    # known-answer tests on tiny inputs you can verify by eye
    assert mean([1, 2, 3, 4]) == 2.5
    assert median([1, 2, 3, 4]) == 2.5
    assert median([1, 2, 3]) == 2
    assert percentile([1, 2, 3, 4], 0.5) == 2.5
    assert stdev([2, 4, 4, 4, 5, 5, 7, 9]) == 2.0   # the classic worked example
    assert five_number([4, 7, 9, 12, 15, 19, 22, 26, 31, 38, 44, 55]) == (4, 11.25, 20.5, 32.75, 55)

    # error path: the engine must complain, not return None silently
    for bad in ([], ["x", "y"]):
        try:
            mean(numeric([{"c": v} for v in bad], "c"))
        except ValueError:
            pass
        else:
            raise AssertionError("mean() should have raised on no numeric values")

    # a mixed column keeps the numbers and drops the junk
    assert numeric([{"c": 1}, {"c": "x"}, {"c": 3}], "c") == [1.0, 3.0]

    print("all engine tests passed")


if __name__ == "__main__":
    test_engine()
```

Note the `if __name__ == "__main__":` guard. It looks fussy and it is
load-bearing. Without it, **importing** `stats_engine` from your dashboard
also *runs* the tests — and if one assertion fails, your dashboard dies with
a traceback about a test, not about a chart. A module should do its job when
imported and only do its demo when run directly. This bites everyone exactly
once.

Then add **one** assertion of your own against the real data: pin the median of
`Spend_USD` from your run.

**Answer in your notes:** why is `median([1,2,3,4])` returning `2.5` correct
even though `2.5` is not in the list?

## PART 5 — SAVE + PUSH (5 min)

```bash
git add stats_engine.py
git commit -m "U3 L14 stats engine: load, summarise, group, with assertions"
git push -u origin u3-dashboard
```

Then prove the branch landed on GitHub, not just on your laptop:

```bash
git ls-remote --heads origin u3-dashboard
```

One line with a commit hash means the branch is on GitHub and every later lab can find it. No line means the push did not land — run it again before you leave. An unpushed branch is how a week of project work disappears at the next clone, and `u3-dashboard` is the branch L15, L17, L19 and L20 all start from.

## TURN IN — PUSH CONFIRMATION SCREENSHOT (due 11:59 PM tonight)

Your `stats_engine.py`, pushed above, is the turn-in. Submit the **push
confirmation line** as a screenshot to this assignment on Google Classroom.

Your push message must include:

1. `n` and the mean of `Spend_USD` (two decimals each)
2. the median of `Spend_USD` and its IQR
3. confirmation that `test_engine()` printed "all engine tests passed"

If your push message does not contain all three, your submission is
incomplete. Keep the terminal open — spot-checks.
