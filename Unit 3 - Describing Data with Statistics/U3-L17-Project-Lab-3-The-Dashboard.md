# U3 L17 — Project Lab 3: The Dashboard

**LO:** render charts from the stats engine, gated by the privacy filter, with each chart labelling its statistic and its blind spot.

You have the engine (L14) and the gate (L15). Today you draw. This is the
day the whole unit becomes something a person can look at.

> **Two charts, across two periods.** The unit plan used to carry four; the two
> that survived are the two that teach something the other two could not: the
> histogram, where the mean lies about the data, and median spend by city, where
> the mean lies about a city. A dashboard that is honest with two charts is worth
> more than one that is decorative with four.

**Day 1 (Mon 14 Dec) is PARTs 0-2** — set up, the gate, chart 1 — and ends at the
Day 1 checkpoint before you leave. **Day 2 (Tue 15 Dec) is PARTs 3-5** — chart 2,
assemble and save, the failure proof, then the push — followed in the same period
by the L20 README, the written defense and the final submission.

**Definition of done for the lab:** `dashboard.py` runs, calls the gate before
any plotting, renders **two** charts into one figure, and each chart carries a
title, axis labels with units, and a note naming what it hides.

## PART 0 — SET UP (6 min)

```bash
cd ~/compmath-u3-stats-lab
git fetch origin
git checkout u3-dashboard
git push -u origin u3-dashboard
git pull
ls stats_engine.py privacy_filter.py
```

`git push -u origin u3-dashboard` comes *before* `git pull`, the same order as
U3 L15. A branch that lives only on your machine is invisible to me, invisible
from the lab machine, and gone if the machine dies; the `-u` is what lets the
`git pull` below work at all. It prints `Everything up-to-date` today, because
GitHub already has the branch at the same commit — that line is the proof your
push path works, not a mistake. It says nothing about whether you have written
anything, though: a push with no new commit prints the same two words, so a
screenshot of that line is not evidence of work. Your turn-in is the pushed
commit with the dashboard in it. If the push instead answers `rejected` or
`non-fast-forward`, your local branch has commits GitHub does not; run
`git pull --rebase origin u3-dashboard` and repeat the push once before saying
anything. If the push asks for a password or refuses with `403`, your access to
the repo is broken and no command in this file fixes it — say so out loud and
keep going.

`git pull` after the push — the starter files and the dataset comment line
change between lessons, and a stale clone gives you stale numbers. From this
lesson on the pull also carries `stats_engine.py` and `privacy_filter.py`: both
are supplied modules, handed to you here, because `dashboard.py` calls both and
a clone that was behind has no engine to call and no gate to run.

**`git checkout u3-dashboard` answered `did not match any file(s)`?** You
skipped `git fetch origin` above, so your local Git still thinks the branch does
not exist. Run the block again from the top. If it survives a fetch, you did
this lab in a different folder on a different clone — take the branch here and
pull the supplied files into it:

```bash
git checkout -b u3-dashboard
git push -u origin u3-dashboard
git pull
ls stats_engine.py privacy_filter.py
```

Both names listed means today runs normally. A name still missing after the
pull means the pull did not apply — read its output before you do anything else;
it prints `Already up to date.` when your clone is level with GitHub, and that
line next to two files on `ls` is the answer you want. The full branch map, with
the commands for every case, is in `U3-Branch-Recovery.md`.

**`git pull` refused with `untracked working tree files would be overwritten`?**
You wrote your own `stats_engine.py` or `privacy_filter.py` in this folder and
never committed it. Do not delete it — move it aside and pull:

```bash
mv stats_engine.py stats_engine_mine.py        # only the name git complained about
git pull
ls stats_engine.py privacy_filter.py
```

Commit your own copy later if you want it in your history. Today's two charts
call the supplied module, and the turn-in judges your dashboard, not the engine.

Read both supplied files before PART 1. You did not write them and you are not
asked to rewrite them, but you will be asked what `median()` returns at even
`n` and why `k_value()` is the smallest group size, and the Unit 3 assessment
covers this code as well as your charts.

You have `stats_engine.py` and `privacy_filter.py`; you are adding
`dashboard.py`. No new libraries — matplotlib and `csv`, same as Unit 2.

## PART 1 — THE GATE COMES FIRST (9 min)

Write this before you write a single plotting call. This is the
non-negotiable part of the lab, and it is the wiring L15 deliberately left
out: the gate exists, today it gets a caller.

**Where this code goes, before you type it.** All of it, verbatim, at the top of
`dashboard.py` in the root of `~/compmath-u3-stats-lab` — the folder that holds
`stats_engine.py`, `privacy_filter.py` and `data/`. The first sixteen lines of
the file, in this order: imports, then the four constants, then the function.
Nothing above it, not even a docstring. Every snippet after this one goes below
it.

Not the Python prompt. Code typed at `>>>` lives in that one terminal session,
is gone when the window closes, and never reaches the file you commit. Not a
scratch file in another folder either: there line 102 stops with
`ModuleNotFoundError: No module named 'stats_engine'`, which looks like a broken
repo and is really a wrong directory.

Write the constants exactly as shown — `PUBLISHED_FIELDS = ["Age"]` on one line,
double quotes, one space each side of the `=`. L19 changes that line with a
`sed` built on that exact text; a reflowed or retyped line turns the L19 command
into a silent no-op.

```python
from stats_engine import load, summarise, group_summary, numeric
from privacy_filter import privacy_gate, describe_result, anonymize, k_value

DATA = "data/u3_project_dataset.csv"
PUBLISHED_FIELDS = ["Age"]          # the lesson from L15: NOT Age + City
GROUP_COLS = ["City", "Membership_Tier"]
MIN_K = 5

def load_publishable(path):
    """Load, anonymize, gate. Returns rows only if the gate passed."""
    rows = anonymize(load(path))
    ok, problems, warnings = privacy_gate(rows, PUBLISHED_FIELDS, GROUP_COLS, MIN_K)
    print(describe_result(ok, problems, warnings))
    if not ok:
        raise SystemExit("refusing to draw: privacy gate failed")
    return rows
```

- Read the control flow. Is there **any** path in this function that returns
  rows while `ok` is False?
- Why `SystemExit` rather than returning `None` or printing a warning and
  continuing?
- `PUBLISHED_FIELDS` is `["Age"]` and not `["Age", "City"]` because of the
  L15 finding. Write in your notes what changes if you add `"City"` back, and
  what the gate will say.

**It will not run by itself yet.** The block above defines `load_publishable`
and never calls it, so `python3 dashboard.py` on its own exits in silence. Add
this at the bottom of the file — until PART 4 it is the only executable line
`dashboard.py` has:

```python
if __name__ == "__main__":
    rows = load_publishable(DATA)
    print(f"{len(rows)} rows cleared the gate")
```

Run it from the repo root, not from `data/`:

```bash
cd ~/compmath-u3-stats-lab
python3 dashboard.py
```

Print the gate output and paste it in your notes. **Do not start Part 2
until you have seen it pass.** PART 4 deletes that temporary block and puts its
own `if __name__ == "__main__"` in its place: replace it, do not stack a second
one under it. Two guards in one file means the first runs, the gate passes, and
no dashboard is ever drawn.

## PART 2 — CHART 1: THE SPREAD OF SPEND (12 min)

The most important chart in the dashboard, because it is the one the
misleading version gets wrong.

**Design rule from U3 L09: bar charts start at zero.** A histogram is not a
bar chart in that sense, but a bar chart of tier *averages* certainly is.

```python
import matplotlib.pyplot as plt
import statistics as st

def chart_spend_distribution(rows, ax):
    """Histogram of Spend_USD -- shows the skew the mean hides."""
    values = numeric(rows, "Spend_USD")
    ax.hist(values, bins=20, color="#3b5b8c", edgecolor="white")
    ax.set_xlabel("Spend (USD)")
    ax.set_ylabel("Number of members")
    ax.set_title("Spend per member is right-skewed")
    ax.text(0.98, 0.95,
            f"median ${st.median(values):,.2f}\n"
            f"mean   ${st.mean(values):,.2f}\n"
            "the mean is pulled by a few very large values",
            transform=ax.transAxes, ha="right", va="top", fontsize=8,
            bbox=dict(boxstyle="round", facecolor="#fff8e1", edgecolor="#d0a000"))
```

**The code above is right — the first draft of it was not.** That text box
first computed the median as `sorted(values)[len(values)//2]`. That
is wrong, and it is wrong in a way worth understanding: with 120 values,
`len(values)//2` is 60, which is the **61st** value, not the middle. A true
median averages the 60th and 61st. The text box would have printed **96.42**
while the real median is **94.71**.

This is why `stats_engine.median()` exists. Always call it. Never reach for
`sorted(...)[n//2]` — you will get it wrong exactly when *n* is even, which
is half the time, and the error is invisible because the number looks
perfectly plausible.

Run it on the real data and record in your notes:

1. The median of `Spend_USD` and the mean. The mean is far higher.
2. How many members are in the tallest bar? (Most of them, or a handful?)
3. The `ax.text` box states what the chart hides. Is the statement *true* of
   your data? Check the two numbers in it against `summarise`.

**Now look at what you actually drew.** Render it and study it honestly. With
20 bins spanning 0 to 18,500, roughly **115 of the 120 members land in the
very first bar**, and the rest are near-invisible slivers. You have drawn a
chart that is technically accurate and practically useless — it says "almost
everyone is cheap" in one lump and shows you nothing about the 116th person.

Two moves fix it, and you do **both**:

- **Cap the axis** at, say, 500 and annotate what you cut off. That is the U3
  L09 truncated-axis move — legitimate *only* if the annotation says how many
  values are excluded and why.
- **Use a log x-axis.** The right answer for this data. It shows both the
  94.71 median and the 18,500.00 outlier in one picture, because a log scale
  is the one place where "one bar per equal *ratio*" is the honest encoding.

Put both images in your notes. The skill is recognising that **"the code ran
and produced a chart" is not the same as "the chart communicates something."**

**The statistic question:** why is a histogram the right chart here, and why
is a bar chart of tier *averages* actively wrong? (U3 L09: average spend by
tier makes the **Basic** tier look like the biggest spenders, at 648.02,
when dropping one 18,500.00 member drops that to 32.44.)

## DAY 1 ENDS HERE — CHECKPOINT, COLLECTED IN CLASS

Before you leave today, show me two things:

1. the gate pass line on screen in your terminal
2. chart 1 saved, with its title, unit labels, statistic note and blind-spot note

Nothing is uploaded. Tomorrow you start at PART 3, in the same period as the
project submission.

## PART 3 — CHART 2: SPEND BY CITY (10 min)

The chart most likely to hide something, which is why it is the one that gets
the labels.

```python
def chart_spend_by_city(rows, ax):
    """Median spend by city -- NOT the mean, and the title says so."""
    groups = group_summary(rows, "Spend_USD", "City")
    cities = list(groups.keys())
    medians = [groups[c]["median"] for c in cities]
    ax.bar(cities, medians, width=0.6, color="#00695c")
    ax.set_ylim(0, max(medians) * 1.3)
    ax.set_ylabel("Median spend (USD)")
    ax.set_title("Median spend by city")
    for i, c in enumerate(cities):
        s = groups[c]
        ax.text(i, s["median"], f"n={s['n']}", ha="center", va="bottom", fontsize=7)
```

Answer in your notes, from a run:

1. Why is this the **median** and not the mean? Check both for every city:

   | City | n | median | mean | gap |
   |---|---|---|---|---|
   | Hsinchu | 20 | 55.36 | 103.53 | 48.17 |
   | Kaohsiung | 20 | 120.91 | 196.86 | 75.95 |
   | Taichung | 40 | 137.97 | 186.13 | 48.15 |
   | Tainan | 20 | 70.20 | **1,277.75** | **1,207.55** |
   | Taoyuan | 20 | 129.78 | 326.98 | 197.19 |

   **Tainan** is the one to understand. Its median is 70.20 — the fourth
   lowest — while its mean is 1,277.75, the highest of all five by an order
   of magnitude. A mean-by-city chart would make Tainan look like the
   heaviest-spending city in the country. The median chart shows the truth
   and the mean never appears.
2. The `n=` labels under each bar: is any city small enough to worry about?
   Compare against `MIN_K` and against the small-cell check from L15.
3. The y-axis starts at **0** even though the entire story is in the bar
   heights. Why is that non-negotiable? (U3 L09: bar **length** encodes the
   value. A bar from 0 to 70 and one from 0 to 130 look like roughly 1:2; if
   you started the axis at 50 the same bars could be made to look like 1:4.
   A line or dot plot may truncate; a bar may not.)
4. Your title says "Median spend by city." Could someone still be misled?
   Name one thing this chart does not show. (A median tells you nothing about
   the 18,500.00 member, and nothing about how many members are in each
   city's tail — the chart never says so.)

## PART 4 — ASSEMBLE, LABEL, SAVE (4 min)

```python
def draw_all_charts(rows):
    fig, axes = plt.subplots(1, 2, figsize=(14, 5.5))
    chart_spend_distribution(rows, axes[0])
    chart_spend_by_city(rows, axes[1])
    fig.suptitle("Member statistics — anonymized, k>=5, no direct identifiers", fontsize=13)
    fig.tight_layout()
    fig.savefig("dashboard.png", dpi=110)
    print("wrote dashboard.png")

if __name__ == "__main__":
    publishable = load_publishable(DATA)
    draw_all_charts(publishable)
```

For **each** of the two charts, add the same pair of lines somewhere visible
on the chart:

- **Statistic used:** which one, computed from which column.
- **What it hides:** one honest sentence.

A chart with no such note scores zero for that chart, even if the picture is
beautiful.

**Checklist before you commit — verify each, do not assume:**

- [ ] `load_publishable` is called, and `draw_all_charts` is *not* reachable
      without it
- [ ] Running `python3 dashboard.py` prints the gate result before any chart
- [ ] `dashboard.png` exists and both panels are populated
- [ ] Every axis has a label and a unit
- [ ] No y-axis on a bar chart starts above zero
- [ ] No exact age, name, member ID, or zip appears anywhere in the image or
      in the printed output
- [ ] Both charts carry a statistic note and a blind-spot note

## PART 5 — THE FAILURE PROOF, THEN PUSH (4 min)

A dashboard that only works on good data is not tested. Temporarily set
`PUBLISHED_FIELDS = ["Age", "City"]` and run it again:

```bash
python3 dashboard.py
```

It must **refuse** and write no chart. Paste the failure message in your
notes, then set it back. **Answer in your notes:** what is the k of `Age +
City` on your filtered data, and how many members does that put at risk? (U3
L15: k = 1, two members still alone.)

```bash
git add dashboard.py dashboard.png
git commit -m "U3 L17 dashboard: two gated charts, each labelled with its statistic and blind spot"
git push -u origin u3-dashboard
```

## TURN IN — PUSH CONFIRMATION SCREENSHOT (due 11:59 PM TUESDAY, 15 December)

Your `dashboard.py` and `dashboard.png`, pushed above, are the turn-in.
Submit the **push confirmation line** as a screenshot to this assignment on
Google Classroom.

Your push message must include:

1. the gate output line showing the pass
2. the **median** and **mean** of `Spend_USD`
3. the k of your published data, and the number of members still individually
   identifiable
4. one sentence: the blind spot of your weakest chart

If the gate output is not in the push message, I will assume you did not run
it. Keep the terminal open — spot-checks.