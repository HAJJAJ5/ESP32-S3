# Adam — Week 1 (2026-12-25)

## FIX items — TOP
- None. `reviews/` is empty. No `[OPEN]` findings at this sync.

First confirm the git-root decision with Sohaib, then continue with T01, then T05, T07, T08.

## Deadline
- End of week 2: Sun Jan 3, 2027 for all Weeks 1-2 tasks.
- Next sync: Wed 2026-12-30. Run `/today adam` at the start of each work session.

## Your tasks (Weeks 1-2)
| ID | Task | Est. h | Status | Needs |
|----|------|-------|--------|-------|
| T01 | Create repo structure, protect main, add CODEOWNERS | 3 | Todo (needs check) | - |
| T05 | Draft `contracts/`: MQTT topics and JSON schemas (from SRS App. J) | 5 | Todo (needs check) | - |
| T07 | Install Mosquitto + Python 3.11 + FastAPI skeleton on a hub machine | 6 | Todo (needs check) | - |
| T08 | Create Firebase project (Spark plan): Auth, Firestore, FCM | 4 | Todo (needs check) | - |

Joint task: T06 Review T05 contracts together and freeze v0.1 (2 h, Both, needs T05).

`needs check`: no commit or test result supports a status change yet. Do not mark Done without a merged PR or a real test result.

## Contract dependency
- T05 drafts `contracts/` v0.1 (MQTT topics and JSON schemas from SRS App. J).
- T06 freezes v0.1 with Sohaib. Contract changes need both people; record them in `plan/LOG.md` marked `needs both`.
- Your T10 and T11 (Week 3) need frozen v0.1, plus T07 / T08.

## What you must NOT touch
- `firmware/`, `detection/` (Sohaib's folders).
- `contracts/` alone. `reviews/`, `plan/`, `briefs/` (manager and reviewer only).
- `.github/` is owned by Both. T01 changes there need both people to approve the PR.
  Replace `@ADAM-GITHUB-USERNAME` in `.github/CODEOWNERS` with your real GitHub username.
- Do not commit to main. Use branch `adam/<topic>`. Open a PR; Sohaib reviews it.
- No invented accuracy numbers. No secrets in the repo. Prototype, not a medical device.

## Balance
- Weeks 1-2: you 4 tasks / 18 h, Sohaib 3 tasks / 18 h. Equal hours. Balanced.

## Open decisions (both humans)
- Git root: `git init` inside `ciminaresp/`, or commit from `/mnt/c/Users/Ahmad/OneDrive/Desktop` (0 commits now).
- Reload or restart OpenCode from `ciminaresp/` so `manager` loads.
