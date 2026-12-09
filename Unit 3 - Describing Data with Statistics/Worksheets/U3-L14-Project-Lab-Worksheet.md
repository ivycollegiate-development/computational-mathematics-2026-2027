# U3 L14 — Project Lab 1: Build the Stats Engine — Project Checkpoint Sheet


Name: ___________________________  Date: ____   Period: ____


Work top to bottom, terminal and editor side by side. Change each ☐ to ☑ once that step runs and you have recorded what it did. Every blank here is filled from your own screen — nothing on this sheet gives you an answer.

You have 45 minutes for sections 0 to 6. Sections 7 and 8 are the checkpoint and the push.

## 0: Set up (4 min)

☐  Go to the repo, pull, and branch:  cd ~/compmath-u3-stats-lab   then   git pull   then   git checkout -b u3-dashboard

☐  Confirm where you are:  pwd   →  paste the path your shell printed:

_____________________________________________________________________

☐  Create the file at the repo root and open it in the editor:  **touch stats_engine.py**   then   **code stats_engine.py**

☐  Confirm the editor tab reads stats_engine.py and the Explorer shows it beside data/, not inside it. A tab reading data/stats_engine.py means you are in data/ — **rm data/stats_engine.py**, then **cd ..**, then create it again. Everything today goes into that one file.

☐  **code** not found? Use **code-server stats_engine.py**, or right-click in the Explorer and choose New File.

## 1: The loader (8 min)

☐  Put the import and the comment marker at the top of stats_engine.py:  import csv   and   COMMENT = "#"

☐  Write load(path). It drops blank and comment lines, reads the rest with csv.DictReader, returns a list of dicts, and raises when the file has no data row. Record the error type the guard raises on a file cut down to a comment plus a header:

error raised ______________________

☐  Point load at data/u3_project_dataset.csv and call it. Record what came back:

rows returned ______________________

☐  The guard tests len(lines) < 2 and not len(lines) == 0. Say what a file with one surviving line actually is:

_____________________________________________________________________

## 2: The statistics (12 min)

☐  Write mean(values), median(values), percentile(values, p), stdev(values) and five_number(values): a list in, a number out, no prints, no file reads.

☐  Build percentile on position (n - 1) x p, the inclusive method from the L08 lab. Record which standard library quantile method would give different numbers on the same data:

_____________________________________________________________________

☐  Call your median on a list with an odd count, then on one with an even count. What did the even case return that the odd case never can?

_____________________________________________________________________

☐  Fill in what five_number returns for a small list of your own:


| Position | Value |
| --- | --- |
| min | ________________ |
| Q1 | ________________ |
| median | ________________ |
| Q3 | ________________ |
| max | ________________ |

## 3: The summary (8 min)

☐  Write numeric(rows, col) — floats pulled out, junk dropped, no exception escaping — then summarise(rows, col), returning column, n, mean, median, min, max, stdev and iqr.

☐  Write group_summary(rows, col, by) with a stable sorted order.

☐  Run the PART 3 print loop over Age, Monthly_Visits and Spend_USD. Record the row count from its header line:

members ______________________

☐  Copy your own numbers in for each column:


| Column | n | mean | median |
| --- | --- | --- | --- |
| Age | ________ | ________ | ________ |
| Monthly_Visits | ________ | ________ | ________ |
| Spend_USD | ________ | ________ | ________ |

☐  Same run — spread:


| Column | stdev | IQR |
| --- | --- | --- |
| Age | ________ | ________ |
| Monthly_Visits | ________ | ________ |
| Spend_USD | ________ | ________ |

☐  In Spend_USD the mean and the median are far apart. State the two numbers, then say in one sentence what that gap tells a reader that the mean alone hides:

mean ______________________  median ______________________

_____________________________________________________________________

## 4: Assert your engine (8 min)

☐  Write test_engine() and carry over the known-answer assertions from PART 4 — the tiny inputs, the five-number tuple, the error-path loop, and the mixed-column check.

☐  Add one assertion of your own against the project data: pin the median of Spend_USD from your run.

☐  Run the file. Record the line test_engine() printed at the end:

______________________

☐  Break one assertion on purpose by changing a constant so the claim is false, rerun, and record what the interpreter raised. Then put the constant back and confirm the pass line returns:

error raised ______________________

☐  Why is the if __name__ == "__main__": guard load-bearing once the dashboard imports this file?

_____________________________________________________________________

☐  median([1, 2, 3, 4]) returns a value that is not in the list. Say when reporting that number is correct and when it would be wrong:

_____________________________________________________________________

## 5: Save and push (5 min)

☐  git add stats_engine.py

☐  git commit -m "U3 L14 stats engine: load, summarise, group, with assertions"

☐  git push -u origin u3-dashboard

☐  Paste the push confirmation line GitHub printed:

_____________________________________________________________________

## 6: Checkpoint — what must be on screen before you leave

☐  stats_engine.py open in your editor with every function visible. List them in the order they appear in the file:

_____________________________________________________________________

☐  Terminal scrollback showing the PART 3 summary block for all three columns — header, centre and spread for each.

☐  Terminal showing a clean test_engine() run and its pass line, and the failed run you caused and then reverted.

☐  From your own run, ready to state without reading it off this sheet: n, the mean and the median of Spend_USD, and its IQR.

## 7: Turn in

☐  Post a screenshot of the push confirmation line to the Classroom assignment.

☐  Your push message must carry all three of these. Fill them in from your run:

n and the mean of Spend_USD ______________________

the median of Spend_USD and its IQR ______________________

the line test_engine() printed ______________________

☐  Leave the terminal open for a spot-check. Due 11:59 PM.
