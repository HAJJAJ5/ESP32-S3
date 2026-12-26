# Sohaib — Week 1 (2026-12-25)

## FIX items — TOP
- None. `reviews/` is empty. No `[OPEN]` findings at this sync.

Start with T03 first, then T04. Do T02 once Adam's T01 is confirmed.

## Deadline
- End of week 2: Sun Jan 3, 2027 for all Weeks 1-2 tasks.
- Next sync: Wed 2026-12-30. Run `/today sohaib` at the start of each work session.

## Your tasks (Weeks 1-2)
| ID | Task | Est. h | Status | Needs |
|----|------|-------|--------|-------|
| T02 | Set up OpenCode, agents and AGENTS.md on both machines | 3 | Todo (needs check) | T01 |
| T03 | Flash ESP32-S3 with CSI firmware (ESPectre / ESP-CSI), capture CSI | 10 | Todo (needs check) | - |
| T04 | Plot CSI amplitude: empty room vs walking (first evidence) | 5 | Todo (needs check) | T03 |

Joint task: T06 Review T05 contracts together and freeze v0.1 (2 h, Both, needs T05).

`needs check`: no commit or test result supports a status change yet. Do not mark Done without a merged PR or a real test result.

## Contract dependency
- T02, T03, T04: no contract needed yet.
- `contracts/` v0.1 (MQTT topics and JSON schemas from SRS App. J): drafted by Adam in T05, frozen by Both in T06. Changes need both people.
- Your T09 (Week 3) needs frozen v0.1 and T03.

## What you must NOT touch
- `hub/`, `cloud/`, `app/`, `console/` (Adam's folders).
- `contracts/` alone. `reviews/`, `plan/`, `briefs/` (manager and reviewer only).
- `.github/`, `.opencode/`, `AGENTS.md` (Both — agree first).
- Do not commit to main. Use branch `sohaib/<topic>`. Open a PR; Adam reviews it.
- No invented accuracy numbers. No secrets in the repo. Prototype, not a medical device.

## Balance
- Weeks 1-2: you 3 tasks / 18 h, Adam 4 tasks / 18 h. Equal hours. Balanced.

## Open decisions (both humans)
- Git root: `git init` inside `ciminaresp/`, or commit from `/mnt/c/Users/Ahmad/OneDrive/Desktop` (0 commits now).
- Reload or restart OpenCode from `ciminaresp/` so `manager` loads.
