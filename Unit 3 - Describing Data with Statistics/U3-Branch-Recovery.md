# U3 Project — Branch Map and Recovery

**Who this is for:** anyone who missed one of the five U3 project labs, worked
in the wrong folder, or opened a second clone and found nothing in it.

The whole project lives on branches, not on `main`. If you branch from `main`
you are branching from an empty starter folder, and everything you build sits
on top of nothing.

---

## The branch map

| Branch | Created in | Holds | Every later lab that needs it |
| --- | --- | --- | --- |
| `main` | the repo itself | `data/`, `self_check.py`, `README.md`, `journal-TEMPLATE.md` | — never the project |
| `u3-dashboard` | U3 L14 | `stats_engine.py` | L15, L17, L19, L20 |
| `u3-dashboard` + L15 work | U3 L15 | `privacy_filter.py`, `demo_gate.py` | L17, L19, L20 |
| `u3-dashboard` + L17 work | U3 L17 | `dashboard.py` | L19, L20 |
| `u3-dashboard-fix` | U3 L19 (branched **off `u3-dashboard`**) | the fixes, `before-fixes` marker | L20, L21, L23 |

Base rule: `u3-dashboard` comes off `main`; `u3-dashboard-fix` comes off
`u3-dashboard`. Nothing branches off `main` after L14.

---

## From U3 L17 on, the engine and the gate are supplied

`stats_engine.py` and `privacy_filter.py` ship with the repo on `u3-dashboard`,
and on `main`. A missing name now means your clone is behind, not that the lab
was never done:

```bash
git checkout u3-dashboard
git pull
ls stats_engine.py privacy_filter.py
```

If the pull refuses with `untracked working tree files would be overwritten`,
you have an uncommitted copy of the same name — move yours aside
(`mv stats_engine.py stats_engine_mine.py`), pull again, and keep your version
next to the supplied one.

Read both files. You are not asked to rewrite them, but the Unit 3 assessment
asks what each function returns and why the gate blocks a chart.

---

## First question: do you have the branch?

```bash
cd ~/compmath-u3-stats-lab
git branch -a
```

- `u3-dashboard` listed → you are fine. `git checkout u3-dashboard`.
- Only `main`, or `remotes/origin/u3-dashboard` with no local copy → the branch
  is already on GitHub in every repo that has this project, so take it from there:

```bash
git fetch origin
git checkout u3-dashboard
```

`git checkout` of a branch that exists only on `origin` creates your local copy,
points it at GitHub's, and makes `git pull` work immediately — no `-b` needed.

- Nothing at all → you are in a folder that is not this repo, or the clone is
  stale. Re-clone with the block at the bottom of this file.

---

## Your work is on `main` and the branch looks empty

The branch on GitHub starts at the same commit L14 started from. If you built
`stats_engine.py` or `privacy_filter.py` on `main` before the branch existed,
`git checkout u3-dashboard` lands on a branch that does not contain those
commits and `ls` says the files are missing. Check `main` before rebuilding
anything:

```bash
git checkout main
ls stats_engine.py privacy_filter.py
```

If they are there, put the branch on top of them:

```bash
git checkout -B u3-dashboard
git push -u origin u3-dashboard
ls stats_engine.py privacy_filter.py
```

`-B` moves `u3-dashboard` onto your `main` and checks it out; the push is a
fast-forward, because GitHub's copy of the branch is the commit you branched
from. Nothing is lost either way.

---

## Missed U3 L14 — you have no `u3-dashboard` branch

`main` is the correct base, because L14 branched off `main` too. Take the
branch, then check what survived:

```bash
cd ~/compmath-u3-stats-lab
git fetch origin
git checkout u3-dashboard
git pull
ls stats_engine.py
```

- File listed → the branch is right and the engine is there. Carry on with the
  lab you are actually in.
- `No such file or directory` → you are behind. The engine is supplied; pull
  it, do not rebuild it:

```bash
git pull
ls stats_engine.py
python3 stats_engine.py          # must print: all engine tests passed
```

---

## Missed U3 L15 — no `privacy_filter.py`

```bash
git checkout u3-dashboard
git pull
ls privacy_filter.py
```

Still missing after the pull means you are on the wrong clone — not that you
have to rebuild the gate. Every later lab calls it, so confirm it imports before
you move on:

```bash
python3 -c "from privacy_filter import privacy_gate; print('gate loaded')"
```

---

## Missed U3 L17 — no `dashboard.py`

```bash
git checkout u3-dashboard
ls dashboard.py
```

Missing means work U3 L17. It is the only lab that produces the two charts, and
L19's review findings are written against those charts — you cannot fix findings
for a dashboard that does not exist.

---

## Missed U3 L19 — no `u3-dashboard-fix`

```bash
git branch --list "u3-dashboard*"
```

- `u3-dashboard` listed → branch now, keeping every file:

```bash
git checkout u3-dashboard
git checkout -b u3-dashboard-fix
python3 dashboard.py
```

- Nothing listed → you have no project on this clone. Take `u3-dashboard` from
  GitHub (the engine and gate arrive with the pull) and work L17 and L19 in order.

---

## Before you push, every time

```bash
git branch --show-current
git ls-remote --heads origin u3-dashboard u3-dashboard-fix
```

The first prints the branch you are on — `main` at this point in the project is
always wrong. The second prints one line per branch that exists on GitHub; a
branch that exists only on your laptop disappears the moment you use another
computer, and it is invisible to anyone grading your work.

Push what you have:

```bash
git push -u origin HEAD
```

---

## Second clone, new machine, or “my folder is gone”

Clone again and pull your own branches back — they are on GitHub if you pushed:

```bash
cd ~
git clone https://github.com/<your-account>/compmath-u3-stats-lab.git
cd compmath-u3-stats-lab
git fetch --all
git checkout u3-dashboard      # or u3-dashboard-fix
git log --oneline | head -5
```

Nothing there means the branch was never pushed. Bring `u3-dashboard` down from
GitHub — the engine and the gate are supplied there — and work forward from the
lesson you are in.

---

## The one habit that prevents all of this

At the end of every project lab, before you close the laptop:

```bash
git add -A
git commit -m "U3 L<n>: <what you built>"
git push -u origin HEAD
```

The push is the lab. An unpushed branch is a lab that did not happen.
