# U3 L17 — Project Lab 3: The Dashboard — Project Checkpoint Sheet


Name: ___________________________  Date: ____   Period: ____


Work top to bottom as you build the dashboard, filling this sheet from your own screen. Print it or use File ▸ Make a copy so you have a writable one — the copy in Classroom stays read-only. Change each ☐ to ☑ when that step is finished. Everything you record is your own output — nothing on this sheet hands you the number, and the sheet is checked against your running dashboard, not against an answer key.


## 0: Set up

☐  In the terminal:  cd ~/compmath-u3-stats-lab   then   git fetch origin   then   git checkout u3-dashboard   then   git push -u origin u3-dashboard   then   git pull   then   ls stats_engine.py privacy_filter.py   then   git branch --show-current — record the branch it prints below.

☐  If that checkout answered *did not match any file(s)* you had no branch to land on:  git checkout -b u3-dashboard   then   git push -u origin u3-dashboard   then   git pull   then   ls stats_engine.py privacy_filter.py — both files are supplied with the repo; a name missing after the pull means your clone is behind, not that a lab is unfinished

☐  If the pull refused with *untracked working tree files would be overwritten*, you have an uncommitted copy of that name:  mv stats_engine.py stats_engine_mine.py   (the name git complained about)   then   git pull   then   ls stats_engine.py privacy_filter.py

☐  Read the supplied stats_engine.py and privacy_filter.py: know what median() returns at even n, and why k_value() is the smallest group size

☐  Create dashboard.py in the repo root of ~/compmath-u3-stats-lab — the folder holding stats_engine.py, privacy_filter.py and data/ — not in data/, not in another folder, not at a >>> prompt. All of PART 1 goes at the top of that file: two imports, the four constants, then the function. No new libraries — matplotlib and csv, as in Unit 2.

☐  Type the constants exactly as they appear in the lab, PUBLISHED_FIELDS = ["Age"] on one line in double quotes — L19's repair command is a sed built on that exact text

branch = ______________________

## 1: The gate comes first

☐  Write load_publishable(path) before a single plotting call: anonymize(load(path)), then privacy_gate(rows, PUBLISHED_FIELDS, GROUP_COLS, MIN_K), print describe_result(...), and hand back rows only if the gate passed. Run that step alone and do not start the charts until you have watched it pass.

☐  Copy DATA, PUBLISHED_FIELDS, GROUP_COLS and MIN_K from the lab exactly as written, then read the control flow back to yourself.

☐  The block defines the function but never calls it, so add a temporary runner at the bottom of the file —  if __name__ == "__main__":  then  rows = load_publishable(DATA)  then a print of how many rows survived — and run it from the repo root:  cd ~/compmath-u3-stats-lab   then   python3 dashboard.py  . PART 4 replaces this block with its own guard; two guards in one file means the gate runs and the dashboard never draws

☐  Is there any path through that function that returns rows while ok is False? Name the line that makes it impossible, and say why SystemExit beats returning None or printing a warning and carrying on:


_____________________________________________________________________

☐  Paste the gate line that printed on the run which passed:


_____________________________________________________________________

## 2: Chart 1 — the spread of spend

☐  Write chart_spend_distribution(rows, ax): numeric(rows, "Spend_USD"), ax.hist with bins=20, both axes labelled in words a stranger understands, a title stating what the picture shows, and an ax.text box built with stats_engine.median() — never sorted(values)[len(values)//2], which is wrong whenever the count is even and wrong quietly. Run it, then fill the table below from your own screen.

| Chart 1 reading | your own output |
| --- | --- |
| data source | ______________________ |
| median printed | ______________________ |
| mean printed | ______________________ |
| members in the tallest bar | ______________________ |

☐  Try all three of these on the squashed histogram — more bins, a capped axis with an annotation, a log x-axis — and keep an image of each. Only two of them are fixes and both are required before you move on:

| Fix tried | What you changed | Image kept |
| --- | --- | --- |
| more bins | ______________________ | ______________________ |
| capped axis | ______________________ | ______________________ |
| log x-axis | ______________________ | ______________________ |

☐  Why is a histogram right for this column when a bar chart of tier averages would be actively wrong? Then say which fix you kept and, in one sentence, what chart 1 hides:


_____________________________________________________________________

## 2b: Day 1 checkpoint — collected before you leave

☐  The gate pass line is on screen, printed by `python3 dashboard.py`.

☐  Chart 1 is saved, with its title, unit labels, statistic note and blind-spot note.

Nothing is uploaded today. Stop here; tomorrow you start at section 3, and the same
period carries the L20 final submission.

## 3: Chart 2 — spend by city

☐  Write chart_spend_by_city(rows, ax) from group_summary(rows, "Spend_USD", "City"): bars on the median, the y-axis from zero, an n= label above every bar.

chart 2 data source = ______________________

☐  Run it and record the median and the mean for every city in your data:

| City | n | median | mean |
| --- | --- | --- | --- |
| ________________ | ________ | ____________ | ____________ |
| ________________ | ________ | ____________ | ____________ |
| ________________ | ________ | ____________ | ____________ |
| ________________ | ________ | ____________ | ____________ |
| ________________ | ________ | ____________ | ____________ |

☐  Name the city with the widest gap between its median and its mean, then say what that gap warns you about, why this chart is plotted on the median, and what it still hides:


_____________________________________________________________________

## 4: Assemble and label

☐  Write draw_all_charts(rows) with fig, axes = plt.subplots(1, 2, figsize=(14, 5.5)), the two charts in the order you built them, a suptitle stating the anonymized gated claim, then fig.tight_layout() and fig.savefig("dashboard.png", dpi=110). Then add both notes to every chart — the statistic used with the column it came from, and one honest sentence on what the chart hides. Look at dashboard.png and tick what is really there, not what you meant to write:

| Chart | statistic note | blind-spot note |
| --- | --- | --- |
| 1 spend distribution | ________________ | ________________ |
| 2 spend by city | ________________ | ________________ |

☐  Run python3 dashboard.py end to end, confirm the gate line prints before any chart, and record the line that followed it:


_____________________________________________________________________

## 5: The failure proof

☐  Temporarily put both Age and City in PUBLISHED_FIELDS, save, and run python3 dashboard.py again. Record the refusal as it was printed, and whether dashboard.png was written anyway:


_____________________________________________________________________

☐  Set PUBLISHED_FIELDS back to the single field and run once more. What is on screen:


panels rendered = ______________________

## 6: Checkpoint — what must be on screen before you PUSH (Day 2)

☐  load_publishable is called, and draw_all_charts is not reachable without it.

☐  python3 dashboard.py prints the gate result before any chart appears.

☐  dashboard.png exists and both panels are populated, every axis labelled with its unit and no bar-chart y-axis above zero.

☐  No exact age, name, member ID or zip appears in the image or in the printed output.

☐  Both charts carry a statistic note and a blind-spot note.

☐  Every table above is filled in from your own run.

instructor initials = ______________________

## 7: Save and push

☐  git add dashboard.py dashboard.png

☐  git commit -m "U3 L17 dashboard: two gated charts, each labelled with its statistic and blind spot"

☐  git push -u origin u3-dashboard   →  Paste the confirmation line GitHub printed:


_____________________________________________________________________

## 8: Turn in

☐  Post a screenshot of the push confirmation line to the Classroom assignment.

| Put in the push message, from your own run | your value |
| --- | --- |
| gate output line | ______________________ |
| Spend_USD median | ______________________ |
| Spend_USD mean | ______________________ |
| k of published data | ______________________ |
| members still identifiable | ______________________ |

☐  One sentence naming the blind spot of your weakest chart:


_____________________________________________________________________

☐  Keep the terminal open for a spot-check. Due 11:59 PM **Tuesday 15 December** —
which is also the day the L20 final submission (repo link, dashboard.png, written
defense) is due.