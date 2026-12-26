# Rules for every AI agent in this repository

Project: device-free Wi-Fi CSI fall detection (ESP32-S3). Two students, one repo.
The plan is in plan/PLAN.md. Tasks are in plan/TASKS.md. Read your brief first:
briefs/<your-name>-week-N.md (latest N).

## Every work session starts the same way
Run `/today sohaib` or `/today adam` first. It loads your latest brief, your tasks and the open
review findings. FIX items come before new features. Do not start coding before you have read them.
If you did not run it, read briefs/ (newest file for your name) and reviews/ yourself.

## Ownership (do not edit outside your folders)
| Owner | Folders |
|---|---|
| Sohaib | firmware/, detection/ |
| Adam | hub/, cloud/, app/, tools/ |
| Both (agree first) | contracts/, docs/, AGENTS.md, .opencode/ |
| Manager agent | plan/, briefs/ only |
| Reviewer agent | reviews/ only |

console/ is postponed.
If your task needs a change in the other person's folder, do not make it. Tell your human.

## Contracts
contracts/ holds the MQTT topics and JSON message formats. Both people must agree before any change.

## Workflow
1. Work on your own branch (sohaib/<topic> or adam/<topic>). Never commit to main.
2. Small commits. Push your branch.
3. Sohaib runs the reviewer (/review or /pull-review) before the pull request.
4. The other person approves and merges the pull request.
5. The manager updates task status with /sync.

## Honesty
- Never invent test results or accuracy numbers.
- No secrets (Firebase keys, Wi-Fi passwords) in the repository.
- This is a prototype, not a medical device.
