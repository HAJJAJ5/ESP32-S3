# Adam — Week 2 (2026-12-26)

This replaces `briefs/adam-week-1.md`. Task IDs now match `plan/TASKS.md`.
Second sync 2026-12-26: only manager files landed (`9411991`). Your tasks are unchanged.

## FIX items — TOP
- None. `reviews/` is empty. No `[OPEN]` findings at this sync.

First confirm T01 GitHub settings with Sohaib, then T03 (with Sohaib), then T06, then T07.

## Deadline
- End of week 2: Sun Jan 3, 2027 for all Weeks 1-2 tasks.
- Next sync: Thu 2026-12-31. Run `/today adam` at the start of every work session.

## Your tasks
| ID | Task | Est. h | Status | Needs |
|----|------|-------|--------|-------|
| T06 | Fake node in `tools/` that publishes test messages | 4 | Todo | T03 |
| T07 | Hub skeleton (Mosquitto + Python) that receives them | 8 | Todo | T03 |
| T09 | Hub stores data (Stage 2) | 8 | Todo | T07 |
| T10 | Recording tool with labels in `tools/` (Stage 2) | 8 | Todo | T09 |

Joint with Sohaib: T02 OpenCode and agents working on both devices (2 h, `Doing (needs check)`), T03 draft `contracts/` v0.1 (3 h, Todo), T11 first recording session (4 h, Todo, needs T08 + T10).

`needs check`: commits do not prove the real step. Do not mark Done without a merged PR or a real test result. No invented accuracy numbers.

## Contract dependency
- T06 and T07 wait on T03: `contracts/` v0.1 (MQTT topics and JSON) drafted and frozen by Both.
- Contract changes need both people. Record any change in `plan/LOG.md` marked `needs both`.
- `contracts/` is still empty (only `.gitkeep`). Do not invent the topics alone.

## What you must NOT touch
- `firmware/`, `detection/` (Sohaib's folders).
- `contracts/` alone. `reviews/`, `plan/`, `briefs/` (reviewer and manager only).
- `.opencode/`, `AGENTS.md`, `.github/` (Both — agree first). T01 needs both people to approve.
- `console/` is postponed. Do not plan work there.
- Do not commit to main. Use branch `adam/<topic>`. Open a PR; Sohaib reviews and merges.
- No secrets in the repo. Prototype, not a medical device.

## Balance
- Weeks 1-2: you 2 solo tasks / 12 h, Sohaib 3 solo tasks / 16 h, plus 2 joint tasks / 5 h.
  If you finish early, help Sohaib check T05 plots.
- Weeks 1-4: you 4 tasks / 28 h, Sohaib 4 tasks / 28 h, Both 3 tasks / 9 h. Balanced.

## Open decisions (both humans)
- T01: add Adam as collaborator, require 1 approval on main, add CODEOWNERS with Adam's real username. There is no `.github/` folder yet. (needs both)
- T03: freeze `contracts/` v0.1 together. (needs both)
- Confirm OpenCode agents and slash commands load on both devices (T02 `needs check`).
