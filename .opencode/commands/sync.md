---
description: 5-day project sync. Reads repo activity, updates the plan and writes new briefs.
agent: manager
---

Run the 5-day sync for this project.

Recent commits (last 14 days):
!`git log --since="14 days ago" --pretty=format:"%h %an %ad %s" --date=short --all | head -80`

Files changed per author-owned folder (last 14 days):
!`git log --since="14 days ago" --name-only --pretty=format:"--- %an" --all | head -150`

Current tasks:
!`cat plan/TASKS.md`

Open review findings:
!`grep -rn "\[OPEN\]" reviews/ 2>/dev/null | head -60`

Do these steps:
1. Compare TASKS.md with the commits above. Update each task status (Todo, Doing, Review, Done)
   only when the commits support it. If you cannot tell, keep the status and add "needs check".
2. Write plan/status-<today>.md: what finished, what is late, what is at risk, and the
   workload balance between Sohaib and Adam (tasks and hours).
3. Update plan/TASKS.md and add a dated entry at the top of plan/LOG.md.
4. Turn open review findings into FIX tasks (top of the owner's brief). Then write briefs/sohaib-week-N.md and briefs/adam-week-N.md for the coming week.
5. End with a 5-line summary for the humans and the list of decisions they must take.

Extra notes from the humans: $ARGUMENTS
