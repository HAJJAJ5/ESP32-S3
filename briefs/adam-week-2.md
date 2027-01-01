# Adam — Week 2 (2026-12-26)

This replaces `briefs/adam-week-1.md`. Task IDs now match `plan/TASKS.md`.
Second sync 2026-12-26: only manager files landed (`9411991`). Your tasks are unchanged.
Update 2027-01-01: Sohaib sent the agreed contract v0.1 text. It is NOT in `contracts/` yet. See below.

## Contract v0.1 (T03) — agreed by both, not yet in git
Read this first. Land it in `contracts/` on branch `adam/<topic>` or `sohaib/<topic>` via PR; the other person approves and merges. T03 stays `Todo` until that PR is merged. Full decision in `plan/LOG.md` `(needs both)`.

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

First land T03 v0.1 in `contracts/` (with Sohaib), then confirm T01 GitHub settings, then T06, then T07.

## Deadline
- End of week 2: Sun Jan 3, 2027 for all Weeks 1-2 tasks.
- Next sync: Thu 2026-12-31. Run `/today adam` at the start of every work session.

## Your tasks
| ID | Task | Est. h | Status | Needs |
|----|------|-------|--------|-------|
| T06 | Fake node in `tools/`: UDP 5005 CSI + MQTT heartbeat | 4 | Todo | T03 |
| T07 | Hub skeleton (Mosquitto + Python): listen UDP 5005 + MQTT | 8 | Todo | T03 |
| T09 | Hub stores data (Stage 2) | 8 | Todo | T07 |
| T10 | Recording tool with labels in `tools/` (Stage 2) | 8 | Todo | T09 |

Joint with Sohaib: T02 OpenCode and agents working on both devices (2 h, `Doing (needs check)`), T03 land `contracts/` v0.1 (3 h, Todo), T11 first recording session (4 h, Todo, needs T08 + T10).

`needs check`: commits do not prove the real step. Do not mark Done without a merged PR or a real test result. No invented accuracy numbers.

## Contract dependency
- T06 and T07 wait on T03: agreed v0.1 text is above. Fake node (T06) sends CSI over UDP 5005 and heartbeat over MQTT. Hub (T07) listens on UDP 5005 and MQTT.
- Contract changes need both people. Record any change in `plan/LOG.md` marked `needs both`.
- `contracts/` is still empty (only `.gitkeep`). Do not invent extra fields. Use the exact v0.1 text above.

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
- T03: agreed text is in `plan/LOG.md` and above. Land it in `contracts/` by merged PR. (needs both)
- Confirm OpenCode agents and slash commands load on both devices (T02 `needs check`).
