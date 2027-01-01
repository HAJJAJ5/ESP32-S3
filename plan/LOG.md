# Decision and request log (newest first)

## Requests (to another owner)
- 2027-01-01: To Sohaib and Adam: land the agreed Messages v0.1 text in `contracts/` on a branch (`sohaib/<topic>` or `adam/<topic>`), then open a PR for the other person to approve and merge (T03). Until merged, T03 stays `Todo`.

## Decisions
- 2027-01-01: T03 contract v0.1 text agreed by Sohaib and Adam (text pasted by Sohaib; not yet in git). Names: `home1`, `node1`. CSI data node -> hub over **UDP port 5005**, JSON, 100 samples/s, 2 samples/packet (50 packets/s), `csi` = 128 signed numbers, packet <= 1400 bytes, `seq` +1 per packet, `t_ms` = ms since node start, fields `v`, `home`, `node`, `seq`, `samples[{t_ms,rssi,csi}]`. Heartbeat node -> hub over MQTT `home/home1/node/node1/heartbeat` every 10 s, `{"v":1,"seq":55,"uptime_s":550,"rssi":-48,"fw":"0.1.0"}`, hub marks offline after 30 s. Fall event from hub over MQTT `home/home1/event`, `{"v":1,"event_id":"e-0001","type":"fall","time":"2027-01-10T14:03:22+02:00","node":"node1","confidence":0.82,"state":"new"}`, `state` = new/escalated/confirmed/false. This corrects the old brief wording "MQTT topics and JSON" for CSI: CSI is UDP, not MQTT. Any change needs both people. (needs both)
- 2026-12-26: Second 5-day sync (same day). `9411991` added only manager files (`plan/`, `briefs/`). No task status changed; no owner engineering work to verify. No open review findings. Next sync 2026-12-31.
- 2026-12-26: 5-day sync. PR #1 merged agents, commands, AGENTS.md and the plan. T02 is `Doing (needs check)`; all other tasks stay `Todo`. No open review findings. Next sync 2026-12-31.
- 2026-12-26: T01 GitHub settings (add Adam, 1 approval on main, CODEOWNERS) still need both people. (needs both)
- 2026-12-26: T03 `contracts/` v0.1 must be drafted and frozen by both people; contracts/ is still empty. (needs both)
- 2026-12-26: New split. Sohaib: detection. Adam: alert path, app and data tools. Console postponed.
- 2026-12-24: Manager agent works only in plan/ and briefs/. Humans commit and approve.
- 2026-12-24: Scope follows SRS v2.3 (older entry; see newer decisions).
