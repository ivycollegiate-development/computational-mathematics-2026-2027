# U3 L15 — Project Lab 2: The Privacy Filter

**LO:** implement the gate that blocks publication, and prove it blocks by feeding it data that must not be published.

You specified the requirements in L10. You measured what anonymization costs
in L12. Yesterday you built the engine. Today you build the thing that
decides whether anything gets published at all.

This is the most important file in the project. The dashboard is disposable —
it can be rewritten. **A filter that fails open leaks every member in the
dataset.**

> **You have 45 minutes.** Seven parts. The wiring — the function that calls
> the gate and then draws — is not here: you write it in L17, on the line
> before the first chart, because that is where it belongs. Today you build
> the gate and you watch it fire.

## PART 0 — SET UP (4 min)

```bash
cd ~/compmath-u3-stats-lab
git fetch origin
git checkout u3-dashboard
git push -u origin u3-dashboard
git pull
```

`git push -u origin u3-dashboard` is not housekeeping. A branch that lives only
on your laptop is invisible to me, invisible from the lab machine, and gone if
the laptop dies. For most of you this is the first time this branch reaches
GitHub at all. It also sets the upstream, which is why `git pull` sits *below*
it — before that line, `git pull` on this branch has nothing to pull from and
stops you on the first command of the period.

If the push asks for a password, or refuses with `403`, your access to the repo
is broken and no command in this file fixes it. Say so out loud and keep going;
everything after this works without it.

**No `u3-dashboard` branch to check out?** `git checkout u3-dashboard` answers `did not match any file(s)` if you missed U3 L14, or did it in a different folder on a different clone. Create it from the same base L14 used, run the push line above, then check what is in it:

```bash
git checkout -b u3-dashboard
ls stats_engine.py
```

If `ls` lists the file, you are on the right branch and today runs normally. If it answers `No such file or directory`, the engine was never built: work U3 L14 PARTS 1–4 now (about 20 minutes) before starting PART 1 below. `privacy_filter.py` imports the engine, so today's file cannot run without it and no amount of today's code fixes that. The full branch map, with the commands for every case, is in `U3-Branch-Recovery.md`.

Create `privacy_filter.py`. It will import from yesterday's file:

```python
from stats_engine import load, summarise, numeric
```

**Definition of done for today:** the filter blocks the unsafe datasets you
will be given, and allows exactly one safe transformation — and you can
demonstrate both with output, not with claims.

> **Where the code goes.** Every `def` and constant below belongs in
> `privacy_filter.py`. Every block that *loads data and prints output* is a
> **demo** — those go in a separate `demo_gate.py`, inside a `if __name__ ==
> "__main__":` guard.
>
> This is not tidiness. If a demo lives inside `privacy_filter.py`, then
> anyone who writes `from privacy_filter import privacy_gate` — which is
> exactly what `dashboard.py` does in L17 — runs your demos as a side
> effect. Their dashboard prints forty lines of your debugging before it
> draws anything, and if a demo raises, their chart never renders and the
> traceback points at the wrong file entirely. Same lesson as yesterday's
> `__main__` guard, one file over.

## PART 1 — THE RULES AND CHECK ONE (7 min)

Start with the vocabulary. These are sets of **column names**, not values, so
they work on any dataset.

```python
DIRECT_IDENTIFIERS = {
    "Member_ID", "First_Name", "Last_Name", "Name", "Patient_ID",
}
QUASI_IDENTIFIERS = {
    "Age", "Zip_Code", "City", "Signup_Date", "Visit_Date",
}
SENSITIVE = {"Membership_Tier", "Condition", "Insurance_Plan"}

MIN_K = 5


def check_identifiers(rows):
    """Return (problems, quasi-identifiers present). Empty problems means pass."""
    present = set(rows[0].keys())
    problems = []
    for col in sorted(DIRECT_IDENTIFIERS & present):
        problems.append(f"direct identifier present: {col!r}")
    quasi = sorted(QUASI_IDENTIFIERS & present)
    return problems, quasi
```

Note what `DIRECT_IDENTIFIERS` is: names, plus **codes**. `Member_ID` is
"M2001", not a name, and it is a perfect identifier. A rule that only
catches names catches nothing.

Two things to notice in the function: it returns **two** lists because
"there is a problem" and "here are the columns to think about" are different
outputs, and it `sorted()`s because a filter whose message order changes run
to run cannot be tested.

Run it on the raw data:

```python
rows = load("data/u3_project_dataset.csv")
problems, quasi = check_identifiers(rows)
print("problems:", problems)
print("quasi-identifiers to handle:", quasi)
```

This reports **`Member_ID`, `First_Name`, and `Last_Name`**, and lists the
quasi-identifiers. All three direct identifiers must be gone before
publication.

## PART 2 — CHECK TWO: K-ANONYMITY (11 min)

This is the heart of the file. From L12 you know that `Age + Zip_Code` is
unique for all 120 members.

```python
from collections import Counter


def k_value(rows, fields):
    """Smallest group size over the given fields. 0 if rows is empty."""
    if not rows:
        return 0
    return min(Counter(tuple(r[f] for f in fields) for r in rows).values())


def check_k(rows, published_fields, min_k=MIN_K):
    if not published_fields:
        return []
    k = k_value(rows, published_fields)
    if k >= min_k:
        return []
    counts = Counter(tuple(r[f] for f in published_fields) for r in rows)
    singles = [key for key, c in counts.items() if c == 1]
    return [f"k={k} over {published_fields} is below k>={min_k}: "
            f"{len(singles)} individually identifiable rows"]
```

Run the five field lists through it:

```python
for fields in (["Age"], ["Age", "Zip_Code"], ["City"], ["Membership_Tier"],
               ["Age", "City", "Membership_Tier"]):
    probs = check_k(rows, fields)
    print(f"{str(fields):<40} {'PASS' if not probs else 'BLOCK'}")
    for p in probs:
        print("    ", p)
```

**Three answers for your notes:**

1. Which of those five pass, and which block?
2. `Age` alone is 45 distinct ages with 13 of them unique to one person. Pass
   or block? (**Blocks** — k = 1. One person alone fails the whole file.)
3. Why does `City` pass while `Age` does not, when both are "just a location
   or a number"? (Group sizes, not semantics. Five cities means twenty-plus
   people each, whatever the column means.)

## PART 3 — CHECK THREE: SMALL CELLS (5 min)

Even a passing k check can leave one chart with a group of one. The k check
asks about *rows*; this asks about the *published groups*.

```python
def check_small_cells(rows, group_col, min_k=MIN_K):
    counts = Counter(r[group_col] for r in rows)
    return [f"small cell: {group_col}={name!r} has only {c} row(s)"
            for name, c in sorted(counts.items()) if c < min_k]
```

Test it against a grouping that must fail — the `Zip_Code` grouping from L12:

```python
print("zip cells:", check_small_cells(rows, "Zip_Code")[:3], "...")
print("city cells:", check_small_cells(rows, "City"))
print("tier cells:", check_small_cells(rows, "Membership_Tier"))
```

`Zip_Code` produces a huge list of problems. `City` and `Membership_Tier`
produce **none**.

**Answer:** the dashboard will group by `City` and `Membership_Tier`. Does
that mean those groupings are safe? (Not by itself — the small-cell check is a
*floor* on the published groups, and the k check is the one that catches
combinations. You need both.)

## PART 4 — THE GATE (8 min)

Now combine. This is the function the dashboard calls **before** drawing
anything.

```python
def privacy_gate(rows, published_fields, group_cols, min_k=MIN_K):
    """Return (ok, problems, warnings).

    ok is False when ANY problem is found -- a warning alone does not block,
    but a warning is still reported so the report can mention it.
    The caller MUST NOT draw a chart when ok is False."""
    problems = []
    warnings = []
    if not rows:
        return False, ["no rows to publish"], []

    id_problems, quasi = check_identifiers(rows)
    problems.extend(id_problems)

    problems.extend(check_k(rows, published_fields, min_k))

    for col in group_cols:
        problems.extend(check_small_cells(rows, col, min_k))

    if quasi:
        warnings.append(
            f"quasi-identifiers still published: {quasi} -- "
            f"state in the report how each is generalised"
        )
    return (not problems), problems, warnings


def describe_result(ok, problems, warnings):
    if ok:
        out = ["Privacy check PASSED. Safe to publish."]
        for w in warnings:
            out.append(f"  note: {w}")
        return "\n".join(out)
    lines = ["Privacy check FAILED. Nothing will be published.", ""]
    lines += [f"  - {p}" for p in problems]
    lines += ["", "Fix the data or the report fields, then try again."]
    return "\n".join(lines)


def anonymize(rows, age_width=15):
    out = []
    for r in rows:
        new = {k: v for k, v in r.items()
               if k not in ("First_Name", "Last_Name", "Member_ID",
                            "Zip_Code", "Signup_Date")}
        a = int(new["Age"]); lo = a // age_width * age_width
        new["Age"] = f"{lo}-{lo + age_width - 1}"
        out.append(new)
    return out
```

**Answer in your notes:** why does `privacy_gate` return three values instead
of just `ok`? What would break if it returned only a boolean?

And the second question, which has a trap: `warnings` does **not** set `ok` to
False. Why not?

Because a quasi-identifier that has been *generalised* is not a failure — it
is the thing you are supposed to be doing. `Age` after banding is a warning
("state how you generalised it"), not a block. If warnings blocked, then **no
anonymized dataset could ever pass your filter**, and the project is dead on
arrival. Knowing which failures are fatal and which are notes is the whole
job.

## PART 5 — PROVE IT BLOCKS (5 min)

A gate nobody has watched block something is a gate nobody trusts. Three
runs, all from `demo_gate.py`.

```python
safe = anonymize(rows)
print("surviving columns:", list(safe[0].keys()))
print("k(Age band) =", k_value(safe, ["Age"]))               # 15
print("k(Age band + City) =", k_value(safe, ["Age", "City"]))  # 1 -- read this
```

**Stop and read before the next block.** `k(Age band)` alone is **15** — the
band passes cleanly. `k(Age band + City)` is **1**. Adding the city back puts
you exactly where you started, and L12 already showed no band width fixes it:
the unique count falls from 17 to 1 as you widen the band, but k = 1 still
means somebody is alone. One stubborn member in a thin corner of the data
defeats every age band you can pick.

This is the central design decision of your project, so do not paper over it.
**You cannot publish `Age` and `City` together at k ≥ 5.** Your filter must
choose: publish the age band and drop the city from the identifying fields
(the chart may still *group* by city — grouping is what the chart draws, not
what identifies a person); or publish the city and drop age; or suppress the
few offending rows and state in the report exactly how many you deleted.

Now the three gate runs.

```python
# 1. the anonymized data, identifying by age band only -- must PASS
ok, probs, warns = privacy_gate(safe, ["Age"], ["City", "Membership_Tier"])
print(describe_result(ok, probs, warns))

# 2. the raw data -- must BLOCK
ok, probs, warns = privacy_gate(rows, ["Age", "Zip_Code"], ["Zip_Code"])
print(describe_result(ok, probs, warns))

# 3. anonymized data, but publishing Age AND City -- must ALSO block
ok, probs, warns = privacy_gate(safe, ["Age", "City"], ["City", "Membership_Tier"])
print(describe_result(ok, probs, warns))
```

Record all three outputs in your notes. Run 1 passes with a note about the
age band. Run 2 must name `First_Name`, `Last_Name`, `Member_ID`, the k
failure, and a page of small-cell failures — one for nearly every zip code in
the file. Run 3 blocks **even though every name is gone and every age is
banded**, and that is the point: a filter that only checks "are the names
gone" would have published it. Yours checks the combination.

## PART 6 — SAVE + PUSH (5 min)

```bash
git add privacy_filter.py demo_gate.py
git commit -m "U3 L15 privacy filter: identifier, k-anonymity, and small-cell gates, fail-closed"
git push
```

## TURN IN — PUSH CONFIRMATION SCREENSHOT (due 11:59 PM tonight)

Your `privacy_filter.py`, pushed above, is the turn-in. Submit the **push
confirmation line** as a screenshot to this assignment on Google Classroom.

Your push message must include all five:

1. the three problems reported on the **raw** dataset
2. the k value the filtered dataset achieves over `["Age"]`
3. confirmation the safe dataset **passed**
4. confirmation the raw dataset **blocked**
5. one sentence naming the combination that blocks even after the names are
   gone — the question that separates a working filter from a checklist

If any of the five is missing, the submission is incomplete — especially #4.
Keep the terminal open — spot-checks.
