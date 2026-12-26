# Sohaib — Week 2 (2026-12-26)

This replaces `briefs/sohaib-week-1.md`. Task IDs now match `plan/TASKS.md`.
Second sync 2026-12-26: only manager files landed (`9411991`). Your tasks are unchanged.

## FIX items — TOP
- None. `reviews/` is empty. No `[OPEN]` findings at this sync.

Start with T03 (with Adam), then T04, then T05. Do not wait on T01 to start T04.

## Deadline
- End of week 2: Sun Jan 3, 2027 for all Weeks 1-2 tasks.
- Next sync: Thu 2026-12-31. Run `/today sohaib` at the start of every work session.

## Your tasks
| ID | Task | Est. h | Status | Needs |
|----|------|-------|--------|-------|
| T01 | GitHub: add Adam, require 1 approval on main | 1 | Todo (needs check) | - |
| T04 | Flash ESP32-S3 and read CSI | 10 | Todo (needs check) | - |
| T05 | Plot CSI: empty room vs walking | 5 | Todo (needs check) | T04 |
| T08 | Node sends CSI data per contract (Stage 2) | 12 | Todo | T03, T04 |

Joint with Adam: T02 OpenCode and agents working on both devices (2 h, `Doing (needs check)`), T03 draft `contracts/` v0.1 (3 h, Todo), T11 first recording session (4 h, Todo, needs T08 + T10).

`needs check`: commits do not prove the real step. Do not mark Done without a merged PR or a real test result. No invented accuracy numbers.

## Contract dependency
- T04 and T05 need no contract yet.
- T03: draft and freeze `contracts/` v0.1 (MQTT topics and JSON) with Adam. Changes need both people. Record any change in `plan/LOG.md` marked `needs both`.
- T08 needs frozen v0.1 and T04.

## What you must NOT touch
- `hub/`, `cloud/`, `app/`, `tools/`, `console/` (Adam's folders; console is postponed).
- `contracts/` alone. `reviews/`, `plan/`, `briefs/` (reviewer and manager only).
- `.opencode/`, `AGENTS.md`, `.github/` (Both — agree first).
- Do not commit to main. Use branch `sohaib/<topic>`. Open a PR; Adam reviews and merges.
- No secrets in the repo. Prototype, not a medical device.

## Balance
- Weeks 1-2: you 3 solo tasks / 16 h, Adam 2 solo tasks / 12 h, plus 2 joint tasks / 5 h.
  You have 4 h more solo work. Adam can help check T05 plots if he finishes early.
- Weeks 1-4: you 4 tasks / 28 h, Adam 4 tasks / 28 h, Both 3 tasks / 9 h. Balanced.

## Open decisions (both humans)
- T01: add Adam as collaborator, require 1 approval on main, replace the placeholder in CODEOWNERS. There is no `.github/` folder yet. (needs both)
- T03: freeze `contracts/` v0.1 together. (needs both)
- Confirm real progress on T04/T05 so `needs check` can be cleared.
