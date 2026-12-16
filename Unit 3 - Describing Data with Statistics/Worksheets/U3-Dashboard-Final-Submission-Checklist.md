# U3 L17 Day 2 + L20 — Dashboard Final Submission: Submission Checklist


Name: ___________________________  Date: ____   Period: ____


Work top to bottom in your terminal and your editor, and change each ☐ to ☑ only when the evidence is on your own screen: a file that lists, a test line that prints PASSED, a chart you opened, a hash git printed. Nothing on this sheet gives you the answer; every blank is filled from your own run, and the sheet is checked against your repository, not against an answer key.

## 0: Set up

☐  Go to the project repo:  cd ~/compmath-u3-stats-lab

☐  Switch to the branch you have been building on:  git checkout u3-dashboard

☐  If that answered did not match any file(s):  git branch --list "u3-dashboard*" and switch to the branch it lists. Nothing listed means U3 L14, L15 and L17 go first. The full branch map is in U3-Branch-Recovery.md.

☐  Record the branch you are on and the newest commit line git log shows:

| Branch | Newest commit line |
| --- | --- |
| ____________________ | ________________________________ |


☐  Run the dashboard once before you change anything:  python3 dashboard.py

☐  Record where the image landed and how the run ended:

| dashboard.png path | Run ended clean (yes / no) |
| --- | --- |
| ________________________ | ________ |

## 1: Files

☐  List the deliverables and the dataset in one command:  ls README.md dashboard.py stats_engine.py dashboard.png data/u3_project_dataset.csv

☐  Fill the table from what ls prints. A file you cannot see is a file that is not submitted:

| File | Size shown by ls | Modified |
| --- | --- | --- |
| README.md | ____________ | ____________ |
| dashboard.py | ____________ | ____________ |
| stats_engine.py | ____________ | ____________ |
| dashboard.png | ____________ | ____________ |
| data/u3_project_dataset.csv | ____________ | ____________ |

☐  Record the members and columns your own loader reports for the dataset:

| Members | Columns |
| --- | --- |
| ____________ | ____________ |

## 2: The privacy gate

☐  Run python3 dashboard.py again and paste the gate line it prints before any chart appears:

_____________________________________________________________________


☐  Record the two numbers: the achieved k, which you get from k_value(rows, PUBLISHED_FIELDS), and your MIN_K. The gate reports pass or fail, not the number:

| Achieved k | MIN_K |
| --- | --- |
| ____________ | ____________ |

☐  Search the image, the titles, the legends and the printed output for First_Name, Last_Name, Member_ID, Zip_Code and Signup_Date. Say where you looked and what you found:

_____________________________________________________________________


☐  Fill the gate table from your own run:

| Check | Passed (yes / no) | Where you saw it |
| --- | --- | --- |
| Gate prints before any chart | ________ | ____________ |
| Gate result says PASSED | ________ | ____________ |
| Achieved k is at least MIN_K | ________ | ____________ |
| No direct identifier in image or output | ________ | ____________ |
| Ages appear only as bands | ________ | ____________ |
| Age + City still blocked | ________ | ____________ |

## 3: The dashboard

☐  Open dashboard.png and read it as someone who has never seen your data. Confirm two charts, each carrying a statistic note and a blind-spot note, a unit on every numeric axis, and a bar chart whose y-axis starts at zero. There is no polish rewrite this year: fix only a label that is wrong or unreadable.

☐  Copy both chart titles exactly as they appear in the image:

| Chart | Title shown on the image |
| --- | --- |
| 1 spend histogram | ________________________________ |
| 2 median spend by city | ________________________________ |

## 4: The README

☐  Confirm README.md carries all six headings, that How to run gives the real command and the real output file (python3 dashboard.py  →  dashboard.png), and that Data names the file and the counts you recorded.

☐  Confirm The privacy filter lists MIN_K, PUBLISHED_FIELDS, the dropped columns and GROUP_COLS.

☐  Confirm the achieved k line in the README matches the number k_value printed for you.

☐  Confirm Known limits of this anonymization names what is still exposed, in specifics:

_____________________________________________________________________


☐  Confirm Known problems is non-empty. Paste your first entry:

_____________________________________________________________________


## 5: Git history

☐  Record the two most recent commit subject lines, and confirm this session's work is committed as readable, separate commits rather than one dump:

| Commit | Subject line |
| --- | --- |
| newest | ________________________________ |
| previous | ________________________________ |

## 6: The defense

☐  Answer question 1 in one sentence, with no hedging: what is this dashboard for? Then say which of 94.71 (median) and 379.56 (mean) is the real number, and why.

☐  Answer question 2: why City and Age cannot be shown together. Name k = 1 at every band width from 5 to 30 years.

☐  Answer question 3: the worst thing someone could do with this data, and what you would fix with two more days.

☐  Write the defense as four to six sentences of plain prose, not a list. It must name your achieved k, your MIN_K, the median and mean of Spend_USD, the number of members still individually identifiable (0 at k of 5 or more), and one thing your anonymization does not protect.

## 7: Submission checklist

☐  Tick a line only when the evidence is in front of you. An unticked line is a real missing piece, not a formality.

| Requirement | Evidence you can point at | Met (initials) |
| --- | --- | --- |
| Repository link posted | ____________ | ________ |
| dashboard.png attached, not linked | ____________ | ________ |
| Defense written as four to six sentences of prose | ____________ | ________ |
| Achieved k and MIN_K stated in the defense | ____________ | ________ |
| Median and mean of Spend_USD stated | ____________ | ________ |
| Count of members still identifiable stated | ____________ | ________ |
| One risk the filter does not cover stated | ____________ | ________ |
| Branch pushed, git status clean | ____________ | ________ |
| README Known problems non-empty | ____________ | ________ |

## 8: Save and push

☐  git add -A

☐  git commit -m "U3 L17 Day 2: README with k, anonymization limits and known problems; median 94.71, mean 379.56"

☐  git push

☐  Record the push evidence exactly as git and GitHub printed it:

| Push URL | Commit hash | Subject |
| --- | --- | --- |
| ____________________ | ________________ | ________________ |

☐  Confirm the push landed and the tree is clean:  git log --oneline -1   then   git status

☐  If you finish early, run the fresh-clone check yourself. It does not run this year, so a repo that only works on your machine will not be caught:

cd /tmp && rm -rf clone-test && git clone -b u3-dashboard <your-repo-url> clone-test

cd clone-test && ls data/ && python3 dashboard.py

## 9: Turn in

☐  Paste your repository link:

_____________________________________________________________________


☐  Attach dashboard.png directly to the Classroom assignment so the image shows in the stream.

☐  Post the written defense as plain prose, not a list, answering the three questions in Section 6.

☐  Re-read the defense and confirm the required figures are actually in it: your k, your MIN_K, the median and mean of Spend_USD, and the count of members still individually identifiable.

☐  Keep the terminal open for a spot-check. Submit in class on 16 December; this item stays open until 23:59 17 December, the project's hard deadline.
