# U3 L19 — Project Lab 4: Fix the Review Findings

> **RETIRED for this week (2026-12-14).** Nothing is scheduled here. The job of this
> lesson — fixing what the review found — is covered by L17 PART 5's failure proof,
> which will not draw when the gate refuses. The two Classroom drafts were deleted in
> both sections on 2026-12-14 and a snapshot is kept at
> `~/.hermes/cache/scratch/cm_cw_snapshot_gate0_pre.json`. The lesson returns if the
> fix sprint does; it is not deleted from the repo. No `u3-dashboard-fix` branch
> is created this year: students stay on `u3-dashboard`. See
> `U3-Branch-Recovery.md`.

**LO:** turn a critique into correct code, and prove the fix with before-and-after evidence.

You received a review. Some of it was right. Today you fix it, and the
standard is not "I changed it" — it is **"here is the number that was wrong,
and here it is now."**

> **You have 45 minutes, and you fix one finding properly.** Two findings at
> most if the first one goes fast, and the second one is a judgement call, not
> another bug. PART 3 is reference — read only the fix your partner's finding
> points at. PART 5 is the table you hand in.

## PART 0 — SET UP (4 min)

```bash
cd ~/compmath-u3-stats-lab
git branch --show-current
```

That must print `u3-dashboard`, not `main`. Then make the fix branch **on top of it**:

```bash
git checkout -b u3-dashboard-fix
```

If the first command printed `main`, do not branch from there — you would be making a fix branch out of an empty project. Get back to the project first:

```bash
git checkout u3-dashboard
git checkout -b u3-dashboard-fix
```

And if `u3-dashboard` itself does not exist (`did not match any file(s)`), you have no project on this clone: work U3 L14, L15 and L17 to build `stats_engine.py`, `privacy_filter.py` and `dashboard.py` before starting today. Branching over an empty folder produces a "fixed" dashboard that never existed. The full branch map, with the commands for every case, is in `U3-Branch-Recovery.md`.

If you are on a branch name from L17, use that. Either way, confirm the state
you are about to change:

```bash
git log --oneline | head -3
python3 dashboard.py   # does it still run?
git branch before-fixes
```

`git branch before-fixes` is the whole point of this step: you now have a named
point to compare against. Skipping it is how you end up unable to prove your
own fixes worked.

## PART 1 — PEER SWAP, THEN TRIAGE (12 min)

There is no review issue to open today: the review happens in the room.

Swap screens with your partner and run their `python3 dashboard.py`. Check the
four things on your L13 specification sheet, in this order:

| # | Check | Pass looks like |
|---|---|---|
| 1 | Both charts render | histogram of spend, median spend by city |
| 2 | The filter blocks an unsafe dataset | `PUBLISHED_FIELDS = ["Age","City"]` prints FAILED and writes no PNG |
| 3 | It prints *why* | the reason names the column and the k it got, not just "blocked" |
| 4 | Bar axes start at zero | the city chart's y floor is at 0 |

Hand back two findings and no more: **one** that fails a row above, and **one**
that is a judgement call — a title that hides the method, a missing blind-spot
note. Write each one as a number, not an adjective. If all four rows pass, say
so and name the strongest row of evidence for it.

Take only the findings that fail.

For each finding, write down **the specific assertion that will change when it
is fixed.** Not "improve the chart." A number or a string:

```text
Finding:  city chart title says "Spend by city" but plots the median
Now:      title = "Spend by city"
After:    title = "Median spend by city"
Evidence: the reader cannot tell a mean from a median from the title alone

Finding:  gate passes but k = 1 over ["Age","City"]
Now:      privacy_gate(...) returns (True, [], [...])
After:    returns (False, ["k=1 over ['Age','City'] ..."], [])
```

**A finding with no measurable "after" is a wish, not a finding.** If you
cannot write the "After" line, the finding was not specific enough, and you
should say so to your partner rather than inventing a change.

Count how many you are fixing. **One is the target, two is a good day.**

## PART 2 — FIX IT, ONE COMMIT (15 min)

For each finding, in this order:

1. **Make the change.** Smallest edit that fixes the actual problem.
2. **Commit it separately** with a message naming the finding, not the file:
   ```bash
   git add -A
   git commit -m "fix: city chart title now names the median (review finding 1)"
   ```
   One commit per finding. Two small commits beat one giant one, because your
   partner can verify each fix independently and you can revert one without
   losing the rest.
3. **Record the evidence.** Paste the before and after in your notes.

Do **not** do a stylistic rewrite while you are in there. If you spot
something unrelated, add it to a `### Minor` list and move on. Mixing a
refactor into a correctness fix means nobody can tell which change solved the
problem.

## PART 3 — REFERENCE: THE THREE FIXES YOU WILL PROBABLY NEED

Read only the fix your finding points at. These are the findings that come up
most often in this project; if one does not apply, say why in your notes.

### Fix A — the histogram that shows nothing

The 20-bin histogram of `Spend_USD` puts ~115 of 120 members in the first
bar. The fix that actually works is a log x-axis:

```python
import math

# No numpy in this course. Here is the same transformation, written out:
values = [v for v in numeric(rows, "Spend_USD") if v > 0]
log_values = [math.log10(v) for v in values]
ax.hist(log_values, bins=20, color="#3b5b8c", edgecolor="white")
ax.set_xlabel("Spend (USD, log10 scale — each bar is a 10x range)")
```

- The x-axis label **must** say it is a log scale. An unlabelled log axis is
  worse than a bad linear one, because a reader who does not notice will
  misread the distances.
- A log axis cannot show **0**, which is why the `v > 0` filter exists. Count
  how many values you dropped. On this data it is exactly **1** — a single
  `Spend_USD` of 0.00 — so your caption must say "119 of 120 members; one
  zero-spend member cannot be shown on a log scale." Dropping a value
  silently is the L09 truncated-axis mistake wearing a better hat.
- **Check the fix worked** rather than assuming. The linear version put ~115
  of 120 in one bin; after the log transform the busiest bin holds **17**.
  On a log axis the 94.71 median and the 18,500.00 outlier sit at log10 =
  **1.98** and **4.27**, more than two decades apart, so both are visible as
  distinct features. If your version cannot show that, the log scale is not
  doing its job.
- Count the bars yourself. There is no numpy in this course, so bin the values
  by hand — this is the same arithmetic `ax.hist` did, and it is the only way
  to check the fix instead of hoping:

  ```python
  lo, hi = min(log_values), max(log_values)
  width = (hi - lo) / 20
  counts = [0] * 20
  for v in log_values:
      counts[min(int((v - lo) / width), 19)] += 1
  print(max(counts))                    # 17 — the busiest bar after the log
  print(counts.index(max(counts)) + 1)  # which bar it is, 1-based
  ```

### Fix B — the title that hides the method

If your chart plots medians and the title says "Spend by City", rename it.

```python
ax.set_title("Median spend by city (mean not shown)")
```

Adding the parenthetical is not decoration. It tells the reader two things at
once: which statistic to trust, and that another one exists and was omitted
**on purpose**. A reader who knows a choice was made cannot mistake it for an
oversight.

Check **both** of your titles. Each must name its statistic.

### Fix C — the gate that passes something it should not

If your partner found that your gate returns PASSED while k is below your own
`MIN_K`, the bug is in `check_k`, not in the data. Read it again:

```python
def check_k(rows, published_fields, min_k=MIN_K):
    if not published_fields:
        return []          # <-- suspect this line
    k = k_value(rows, published_fields)
    if k >= min_k:
        return []
    ...
```

That early return means "if you publish nothing identifying, we pass." For a
dashboard that shows *nothing* per person that is arguably correct — but for
one that groups by a small column, `published_fields` may be empty while the
**chart** still splits people into tiny cells. The small-cell check has to
catch that case, and it only does so if you passed the right `group_cols`.

Check: does your gate's `group_cols` list every column your charts actually
group by? Count them. A chart that groups by something the gate never heard of
is an unsupervised split.

## PART 4 — RE-RUN THE FAILURE PROOF (6 min)

Your gate must still block. A fix to the charts must never have quietly
weakened the filter.

```bash
sed -i.bak 's/PUBLISHED_FIELDS = \["Age"\]/PUBLISHED_FIELDS = ["Age", "City"]/' dashboard.py
python3 dashboard.py
```

`-i.bak` works on macOS and Linux alike and leaves `dashboard.py.bak` — that
backup is your rollback. Then:

```bash
sed -i.bak 's/PUBLISHED_FIELDS = \["Age", "City"\]/PUBLISHED_FIELDS = ["Age"]/' dashboard.py
python3 dashboard.py
```

It must pass and write the PNG. Record both outputs.

**If your fixes made the gate pass on `Age + City`, stop and undo the last
commit.** You have traded a broken chart for a privacy hole, and that is a
strictly worse outcome than an ugly picture.

## PART 5 — YOUR BEFORE-AND-AFTER TABLE (4 min)

This is the deliverable that proves the work. One row per fix, two rows max:

| # | Finding | Before | After | Evidence |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |

If you fixed nothing because your partner found nothing blocking, say so and
show the evidence that made that the right conclusion — the gate output, the
k, and both chart titles. "Nothing to fix" is a legitimate result when you can
defend it.

## PART 6 — SAVE + PUSH (4 min)

```bash
git add -A
git commit -m "U3 L19: addressed N review findings with before/after evidence"
git push
```

## TURN IN — PUSH CONFIRMATION (due 11:59 PM tonight)

Push confirmation screenshot, to this assignment on Google Classroom.

Your push message must contain:

1. the number of findings you fixed, and the before/after line for each
2. both gate outputs — the failing run and the passing one
3. your final k and your `MIN_K`
4. one thing you chose to **trade off**: either a finding you pushed back on
   (with the number that justifies it) or a fix you deliberately skipped and
   why

Item 4 is the one I am most interested in. A dashboard that fixes everything
criticised is often a dashboard that has given away its most interesting
finding. If you traded something away on purpose, say what and why — that is a
judgement, and I want to see you make one.

Keep the terminal open — spot-checks.