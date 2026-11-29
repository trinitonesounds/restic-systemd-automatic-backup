---
id: 47d1693d-bb3b-4ae5-a4aa-e14032b2cc8f
title: "Every repository on ch-harrison-1 is checked weekly, an hour after its prune"
type: issue
status: ready-for-human
blocked_by:
  - 01-deploy-current-scripts-and-units.md
  - 04-modernize-check-unit.md
date: 2026-11-29
labels: []
---

**What to build:** Each of the 21 repositories stored on ch-harrison-1 is checked weekly there, as cwh-backup, one hour after its prune slot (prunes are at 09:00/12:00/15:00, so checks are at 10:00/13:00/16:00 on the same day). Checks reuse the prune profiles and are Salt-managed the same way: a schedule table, timer drop-ins with the zone in OnCalendar, enabled timers. They share the prunes' host-wide lock, so an overrunning prune only delays its check. Checks on other hosts stay off.

HITL: the maintainer reviews the first check results and runs `state.apply`.

## Acceptance criteria

- [ ] 21 Salt-managed check timers on ch-harrison-1, each one hour after the same repository's prune
- [ ] `restic-check@` runs as cwh-backup on ch-harrison-1 through a Salt-managed template drop-in
- [ ] After the first full week, every check exited 0 or its failure is recorded under Comments with a follow-up
- [ ] No check or prune ran inside the backup window
- [ ] No file in any repository is owned by anyone but cwh-backup afterwards

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.
