# Sohaib — Week 2 (2026-12-26)

This replaces `briefs/sohaib-week-1.md`. Task IDs now match `plan/TASKS.md`.
Second sync 2026-12-26: only manager files landed (`9411991`). Your tasks are unchanged.
Update 2027-01-01: Sohaib sent the agreed contract v0.1 text. It is NOT in `contracts/` yet. See below.

## Contract v0.1 (T03) — agreed by both, not yet in git
Read this first. Land it in `contracts/` on branch `sohaib/<topic>` or `adam/<topic>` via PR; the other person approves and merges. T03 stays `Todo` until that PR is merged. Full decision in `plan/LOG.md` `(needs both)`.

- Names: `home1`, `node1` (one room in v0.1).
- CSI data: node -> hub, **UDP port 5005**, JSON. Not MQTT.
  `{"v":1,"home":"home1","node":"node1","seq":1024,"samples":[{"t_ms":123450,"rssi":-48,"csi":[12,-3,7,9]}]}` (`csi` shortened in example)
- Rate: 100 samples/s, 2 samples per packet (50 packets/s). `csi`: 128 signed numbers. Packet <= 1400 bytes. `seq`: +1 per packet. `t_ms`: ms since node start.
- Heartbeat: node -> hub, MQTT `home/home1/node/node1/heartbeat`, every 10 s.
  `{"v":1,"seq":55,"uptime_s":550,"rssi":-48,"fw":"0.1.0"}`. Hub marks offline after 30 s.
- Fall event: from hub, MQTT `home/home1/event`.
  `{"v":1,"event_id":"e-0001","type":"fall","time":"2027-01-10T14:03:22+02:00","node":"node1","confidence":0.82,"state":"new"}`. `state`: new, escalated, confirmed, false.
- Rules: any change needs both people. No passwords or keys in this file.

## FIX items — TOP
- None. `reviews/` is empty. No `[OPEN]` findings at this sync.

Start by landing T03 v0.1 in `contracts/` (with Adam), then T04, then T05. Do not wait on T01 to start T04.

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

Joint with Adam: T02 OpenCode and agents working on both devices (2 h, `Doing (needs check)`), T03 land `contracts/` v0.1 (3 h, Todo), T11 first recording session (4 h, Todo, needs T08 + T10).

`needs check`: commits do not prove the real step. Do not mark Done without a merged PR or a real test result. No invented accuracy numbers.

## Contract dependency
- T04 and T05 need no contract yet.
- T03: agreed v0.1 text is above (UDP 5005 for CSI, MQTT for heartbeat and event). Land it in `contracts/` by merged PR. Changes need both people. Record any change in `plan/LOG.md` marked `needs both`.
- T08 needs v0.1 in git and T04. Send CSI over UDP 5005, no extra fields.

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
- T03: agreed text is in `plan/LOG.md` and above. Land it in `contracts/` by merged PR. (needs both)
- Confirm real progress on T04/T05 so `needs check` can be cleared.
