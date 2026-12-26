---
description: Review my local branch, for example /review sohaib/csi-capture
agent: reviewer
---

Review the branch: $ARGUMENTS

Changed files:
!`git diff --stat main...$1 2>&1 | tail -40`

Fetched diff (main compared with the branch, max 1500 lines):
!`git diff main...$1 2>&1 | head -1500`

Review ONLY from this diff and the files in contracts/ and plan/. The files on disk may belong to a
different branch. If the diff is empty, an error, or cut off, say so and do not approve.
Follow your checklist and write reviews/<branch-name>.md (replace / with -).
