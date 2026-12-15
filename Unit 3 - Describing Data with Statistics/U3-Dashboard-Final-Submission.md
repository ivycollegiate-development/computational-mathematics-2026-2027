# U3 L17 Day 2 + L20 — Dashboard Final Submission

> **RUNS ON 16 DECEMBER, IN THE SECOND HALF OF THE MERGED PERIOD, STRAIGHT AFTER
> L17 PARTs 3-5.** This is the whole of the final lesson: the README, the written
> defense, then the final push. It replaces *U3 L20 — Project Final Push* for
> this year's run, so there is no fresh-clone test, no visual polish pass and no
> self-audit today. The Classroom item closes 23:59, 17 December, which remains
> the project's hard deadline.

**LO:** finish, document and defend a dashboard that a stranger can trust.

You pushed `dashboard.py` and `dashboard.png` on `u3-dashboard` at the end of
L17 Day 2. Everything after today is the wrap-up, so what you leave behind now is
what gets graded. Today is the unglamorous work that separates a working program
from something you would be willing to put your name on.

> **You have about 25 minutes for this part** (14 min README, 6 min defense,
> 5 min push). The README skeleton is written for you: you fill the blanks. The
> defense is **four to six sentences answering three questions**, not an essay
> on five. What is not cut: the README's honest section and the numbers.

## PART 1 — THE README (14 min)

First make sure you are on the right branch and it still runs:

```bash
cd ~/compmath-u3-stats-lab
git checkout u3-dashboard
python3 dashboard.py
```

The gate must print its result and `dashboard.png` must be rewritten. If the
branch is missing, or the run fails, fix that before you write a word: the full
branch map with the commands for every case is in `U3-Branch-Recovery.md`.

The skeleton below is the file. Copy it into `README.md` and replace every
`<...>`. The structure is not the work, the answers are.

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

**Achieved k: ____ .** `k_value(rows, PUBLISHED_FIELDS)` returns it. The gate
reports pass or fail, not the number, so print it yourself in `dashboard.py`.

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

## PART 2 — THE DEFENSE (6 min)

You will present this dashboard to someone who does not care about your
project. Prepare these three answers in your notes. They become the written
defense.

1. **"What is the one thing this dashboard is for?"** One sentence, no hedging.
   And then: **"your mean spend is 379.56 and your median is 94.71 — which is
   the real number?"** (Neither. The median describes the typical member; the
   mean describes the total divided by 120. Ask which question you are
   answering before you pick one.)
2. **"Why can't you show the city and the age together?"** (k = 1 at every band
   width from 5 to 30 years. One member is alone in their age-and-city cell no
   matter how coarsely you band, and k-anonymity forbids k = 1.)
3. **"What is the worst thing someone could do with this data, and what would
   you do differently with two more days?"** One real risk (combining with an
   external list, differencing against a previous version, or noting that
   membership in a 15-person band in one city is itself identifying for a small
   group) and one real improvement. "I would try harder" is not an answer;
   "ship the charts as an HTML report so the numbers are selectable" is.

## PART 3 — FINAL PUSH (5 min)

```bash
git add -A
git commit -m "U3 L17 Day 2: README with k, anonymization limits and known problems"
git push
git log --oneline -1
git status          # must be clean
```

The gate result and both numbers (median 94.71, mean 379.56) go in the commit
message, the same rule as the L17 push.

**If you finish early:** the fresh-clone test is not running this year, so a
repo that only works on your machine will not be caught before you submit.
Clone into a fresh folder and run it once:

```bash
cd /tmp && rm -rf clone-test
git clone -b u3-dashboard <your-repo-url> clone-test
cd clone-test && ls data/ && python3 dashboard.py
```

## TURN IN — FINAL SUBMISSION (submit in class 16 December; due 23:59, 17 December)

**Three things to this assignment on Google Classroom:**

1. **Your repository link.**
2. **`dashboard.png`** — attached directly, not just linked. I want to see the
   image in the assignment stream, not go hunting for it.
3. **A written defense, four to six sentences**, answering the three questions
   from Part 2. Plain prose, not a list. This is the piece I read most closely,
   because it is the only part that shows whether you understood what you built
   or just assembled it.

**Required in the defense, by name:**

- your achieved **k** and your **`MIN_K`**
- the **median** and **mean** of `Spend_USD` (94.71 and 379.56)
- the number of members still individually identifiable under your published
  fields (should be **0** at k ≥ 5)
- one thing your anonymization does **not** protect against

Submissions without those four numbers are returned ungraded. Not harsh, just
not gradable, because the numbers are the work.

## AND THEN

The U3 L22 paper check runs on 6 January, the first week back, and covers
everything the unit touched: centres, spread, distribution shape, PII,
anonymization and k-anonymity. Your dashboard is one of the things that check
is asking about, so the numbers you defend now are the numbers you defend on
paper then. The winter-break field notes (L24) go out on 17 December.
