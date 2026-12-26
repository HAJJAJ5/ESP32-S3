---
description: Start of work day. Read my brief, open reviews and recent changes, then tell me what to do first.
---

Start-of-day check for: $ARGUMENTS   (write sohaib or adam)

Fetch latest from GitHub (safe, changes nothing locally):
!`git fetch --all --quiet 2>&1 | head -3`

New on main since my branch (plan, briefs, reviews updates):
!`git log HEAD..origin/main --pretty=format:"%h %an %s" | head -20`

Recent changes on all branches (last 3 days):
!`git log --since="3 days ago" --all --pretty=format:"%h %an %ad %s" --date=short | head -40`

Current branch:
!`git branch --show-current`

Do these steps in order:
0. If the list above (new on main) is not empty, tell me FIRST to run `git pull origin main` (or merge main into my branch) so I have the newest plan, then continue.
1. List the files in briefs/ and read the NEWEST brief for the person above (highest week number).
2. Read plan/TASKS.md and keep only that person's tasks.
3. List reviews/ and read every file that has open findings (status: OPEN) for that person's folders.
4. Tell me in 6 lines or fewer: what was done, what is open, which FIX items come first,
   and what I should do today. FIX items always come before new features.
5. Do not start coding until I confirm.
