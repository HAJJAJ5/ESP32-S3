---
description: Fetch and review a teammate branch, for example /pull-review adam/hub-setup
agent: reviewer
---

Review the remote branch: $ARGUMENTS

Fetch:
!`git fetch origin 2>&1`

Changed files:
!`git diff --stat main...origin/$1 2>&1 | tail -40`

Fetched diff (main compared with the branch, max 1500 lines):
!`git diff main...origin/$1 2>&1 | head -1500`

Review ONLY from this diff and the files in contracts/ and plan/. The files on disk may belong to a
different branch. If the diff is empty, an error, or cut off, say so and do not approve.
Follow your checklist and write reviews/<branch-name>.md (replace / with -).
