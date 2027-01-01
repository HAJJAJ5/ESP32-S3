# Tasks
Status: Todo / Doing / Review / Done. Hours are rough guesses. The manager updates this with /sync.
`needs check` = commits do not prove the real-world step; human must confirm.

## Stage 1 (weeks 1-2)
| ID | Task | Owner | Est. h | Status | Needs |
|---|---|---|---|---|---|
| T01 | GitHub: add Adam, require 1 approval on main | Sohaib | 1 | Todo (needs check) | - |
| T02 | OpenCode and agents working on own device | Both | 2 | Doing (needs check) | T01 |
| T03 | Agree and land contracts/ v0.1: UDP 5005 CSI + MQTT heartbeat/event | Both | 3 | Todo | - |
| T04 | Flash ESP32-S3 and read CSI | Sohaib | 10 | Todo (needs check) | - |
| T05 | Plot CSI: empty room vs walking | Sohaib | 5 | Todo (needs check) | T04 |
| T06 | Fake node in tools/: UDP 5005 CSI + MQTT heartbeat | Adam | 4 | Todo | T03 |
| T07 | Hub skeleton (Mosquitto + Python): listen UDP 5005 + MQTT | Adam | 8 | Todo | T03 |

## Stage 2 (weeks 3-4)
| ID | Task | Owner | Est. h | Status | Needs |
|---|---|---|---|---|---|
| T08 | Node sends CSI data per contract | Sohaib | 12 | Todo | T03, T04 |
| T09 | Hub stores data | Adam | 8 | Todo | T07 |
| T10 | Recording tool with labels (tools/) | Adam | 8 | Todo | T09 |
| T11 | First recording session | Both | 4 | Todo | T08, T10 |

Later stages are detailed at the sync after stage 2.

## Sync notes — 2026-12-26 (second sync, same day)
- Source: commits `82769be`, `938a11b`, `eebf77a`, `9411991` (last 14 days), `plan/TASKS.md`, `reviews/`.
- `9411991` ("first sync") changed only `plan/` and `briefs/`. It is manager work, not task progress by Sohaib or Adam.
- T02: `Doing (needs check)`. PR #1 (`eebf77a`) merged `.opencode/agents/*`, `.opencode/commands/*` and `AGENTS.md`. Running on both devices is not proven.
- T01: `Todo (needs check)`. PR #1 shows the PR path works, but there is no `.github/` folder, no CODEOWNERS, and no proof Adam was added or main is protected.
- T04, T05: `needs check`. Flashing and plotting can happen outside git; no test result or plot file yet.
- No other task has commit evidence. `contracts/`, `firmware/`, `detection/`, `hub/`, `tools/` hold only `.gitkeep`.
- No `[OPEN]` findings in `reviews/`. No FIX tasks.
- No status changed at this sync. Next sync: 2026-12-31.

## Update — 2027-01-01 (contract v0.1, from Sohaib)
- Sohaib pasted the agreed Messages v0.1 text. Full terms in `plan/LOG.md` and at the top of both week-2 briefs.
- Key correction: CSI data goes over UDP port 5005, not MQTT. MQTT is only for heartbeat and fall event.
- No status changed (T03 stays `Todo` until a merged PR adds the file to `contracts/`). No hours changed. Balance unchanged: Weeks 1-2 Sohaib 16 h / Adam 12 h + 5 h joint; Weeks 1-4 28 h each + 9 h joint.
