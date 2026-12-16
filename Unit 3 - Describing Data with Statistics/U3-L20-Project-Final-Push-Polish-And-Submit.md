# U3 L20 — Project Final Push: Polish and Submit

> **SUPERSEDED FOR THE 16 DECEMBER RUN.** This year the submission period runs
> the merged lesson **U3 L17 Day 2 + L20 — Dashboard Final Submission**
> (`U3-Dashboard-Final-Submission.md`): README, written defense, final push, no
> fresh-clone test, no polish pass, no self-audit. Keep this file as the full
> L20 reference. The Classroom item closes 23:59 Dec 17, which remains the
> project's hard deadline.

**LO:** finish, document, and defend a dashboard that a stranger can trust.

Last project day. Everything after this is the wrap-up (L22's paper check), so
what you leave behind is what gets graded. Today is about the unglamorous
work that separates a working program from something you would be willing to
put your name on.

> **You have about 25 minutes for this part.** The README skeleton is written for
> you: you fill the blanks. The defense is **four to six sentences answering
> three questions**, not an essay on five. What is not cut: the README's honest
> section and the numbers.

## PART 0 — THE HONEST STARTING CHECK (6 min)

```bash
cd ~/compmath-u3-stats-lab
git checkout u3-dashboard-fix
python3 dashboard.py
```

**No `u3-dashboard-fix` branch?** If `git checkout u3-dashboard-fix` answers `did not match any file(s)`, check what you do have:

```bash
git branch --list "u3-dashboard*"
```

`u3-dashboard` listed means L19 was missed — make the fix branch now, on top of it, and you keep every file:

```bash
git checkout -b u3-dashboard-fix
python3 dashboard.py
```

Nothing listed means there is no project on this clone: work U3 L14, L15, L17 and L19 before today. Submitting a repo whose only branch is `main` scores zero on every criterion below. The full branch map, with the commands for every case, is in `U3-Branch-Recovery.md`.

Then the test that actually matters — does it run **without you**?

```bash
cd /tmp && rm -rf clone-test
git clone -b u3-dashboard-fix <your-repo-url> clone-test
cd clone-test && ls data/ && python3 dashboard.py
```

Answer in your notes:

1. Did the fresh clone print the gate result and write `dashboard.png`?
2. Does `git status` in your real repo show anything uncommitted? ______

If the clone failed, **fix that before anything else today.** A project that
only runs on your laptop is not finished, it is merely finished on your laptop.

## PART 1 — THE README (14 min)

The skeleton below is the file. Copy it into `README.md` and replace every
`<...>` — the structure is not the work, the answers are.

```markdown
# Privacy-Aware Member Statistics Dashboard

## What this shows
<two sentences: the two charts, and the one question the dashboard exists
to answer>

## Data
`data/u3_project_dataset.csv` — 120 members, 10 columns.
<where it comes from, and whether it is real or synthetic>

## How to run
    python3 dashboard.py

Outputs `dashboard.png`. Requires Python 3.10+ and matplotlib.

## The privacy filter
| Setting | Value | Why |
|---|---|---|
| `MIN_K` | 5 | <reason> |
| `PUBLISHED_FIELDS` | ["Age"] | Age and City cannot be published together: k = 1 at every band width from 5 to 30 years. |
| Dropped columns | First_Name, Last_Name, Member_ID, Zip_Code, Signup_Date | direct identifiers / near-identifiers |
| `GROUP_COLS` | City, Membership_Tier | the columns the charts split by |

**Achieved k: ____ .** `k_value(rows, PUBLISHED_FIELDS)` returns it; the gate reports pass or fail, not the number.

**Known limits of this anonymization:**
<be specific. "Age banded to 15 years, city retained for grouping only.
Location within a city is not protected. The dataset is synthetic.">

## What the charts hide
- **Spend distribution:** <...>
- **Median spend by city:** <...>

## Known problems
<the findings you did NOT fix, and why. An empty section here reads as
"nothing to declare", which is never true.>
```

**The "Known problems" section is the part that matters.** A dashboard with an
honest list of its weaknesses is more trustworthy than one claiming perfection,
and a section you left empty is a claim of perfection.

## PART 2 — THE VISUAL POLISH (6 min)

Four things, no redesign:

1. **Title case consistency.** Every axis, title, and label follows the same
   convention. Pick one.
2. **Units on every numeric axis.** "Spend (USD)", "Median spend (USD)". A
   number without a unit is a number nobody can use.
3. **Readable fonts** at 100% zoom. If anything is tiny, change the figure
   size — do not shrink the font.
4. **One honest subtitle** on the figure:
   ```python
   fig.suptitle("Member statistics — anonymized, k≥5, no direct identifiers",
                fontsize=13)
   ```
   If your actual k is not ≥5, this text is a lie. Fix the text or fix the
   filter.

Then regenerate and **look at it**. Open `dashboard.png` and read it as someone
who has never seen your data. Does anything look like a mistake?

## PART 3 — THE FINAL SELF-AUDIT (8 min)

Run every check and record the actual result. No boxes ticked by assumption.

**Privacy**

- [ ] `python3 dashboard.py` prints a gate result **before** any chart
- [ ] The gate says PASSED, and its k is ≥ `MIN_K`
- [ ] No `First_Name`, `Last_Name`, `Member_ID`, or `Zip_Code` appears in the
      PNG, in a title, in a legend, or in the printed output; ages appear only
      as bands
- [ ] The `Age + City` failure still blocks (your L19 Part 4 evidence)

**Statistics**

- [ ] Every chart's title names the statistic it plots
- [ ] Every numeric axis has a label and a unit
- [ ] No bar chart's y-axis starts above zero
- [ ] The log-axis chart, if you have one, says "log" on its axis label

**Honesty and reproducibility**

- [ ] Each chart carries a statistic note and a blind-spot note
- [ ] The README's "Known problems" is non-empty and specific
- [ ] The README's "Known limits" names what is still exposed
- [ ] A fresh clone runs and produces the same PNG, and `git status` is clean

For each box you cannot tick, write the reason. A completed audit with six
honest failures is worth more than a ticked list with a broken program.

## PART 4 — THE DEFENSE (6 min)

You will present this dashboard to someone who does not care about your
project. Prepare these three answers in your notes — they become the written
defense.

1. **"What is the one thing this dashboard is for?"** One sentence, no
   hedging. And then: **"your mean spend is 379.56 and your median is 94.71 —
   which is the real number?"** (Neither. The median describes the typical
   member; the mean describes the total divided by 120. Ask which question you
   are answering before you pick one.)
2. **"Why can't you show the city and the age together?"** (k = 1 at every
   band width from 5 to 30 years. One member is alone in their age-and-city
   cell no matter how coarsely you band, and k-anonymity forbids k = 1.)
3. **"What is the worst thing someone could do with this data, and what would
   you do differently with two more days?"** One real risk — combining with an
   external list, differencing against a previous version, or noting that
   membership in a 15-person band in one city is itself identifying for a small
   group — and one real improvement. "I would try harder" is not an answer;
   "ship the charts as an HTML report so the numbers are selectable" is.

## PART 5 — FINAL PUSH (5 min)

```bash
git add -A
git commit -m "U3 L20: README with k, anonymization limits, and known problems; visual polish; final audit"
git push
git log --oneline -1
git status          # must be clean
```

## TURN IN — FINAL SUBMISSION (submit in class 16 December; due 23:59, 17 December)

**Three things to this assignment on Google Classroom:**

1. **Your repository link.**
2. **`dashboard.png`** — attached directly, not just linked. I want to see the
   image in the assignment stream, not go hunting for it.
3. **A written defense, four to six sentences**, answering the three questions
   from Part 4. Plain prose, not a list. This is the piece I read most closely,
   because it is the only part that shows whether you understood what you built
   or just assembled it.

**Required in the defense, by name:**

- your achieved **k** and your **`MIN_K`**
- the **median** and **mean** of `Spend_USD` (94.71 and 379.56)
- the number of members still individually identifiable under your published
  fields (should be **0** at k ≥ 5)
- one thing your anonymization does **not** protect against

Submissions without those four numbers are returned ungraded. Not harsh — just
not gradable, because the numbers are the work.

## AND THEN

The U3 L22 paper check runs on 6 January, the first week back, and covers
everything the unit touched: centres, spread, distribution shape, PII,
anonymization and k-anonymity. Your dashboard is one of the things that check
is asking about, so the numbers you defend now are the numbers you defend on
paper then. The winter-break field notes (L24) go out on 17 December.