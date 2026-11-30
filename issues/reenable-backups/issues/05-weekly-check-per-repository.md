---
id: 47d1693d-bb3b-4ae5-a4aa-e14032b2cc8f
title: "Every repository on ch-harrison-1 is checked weekly, an hour after its prune"
type: issue
status: blocked
blocked_by:
  - 01-deploy-current-scripts-and-units.md
  - 04-modernize-check-unit.md
date: 2026-11-29
labels: []
---

**What to build:** Each of the 21 repositories stored on ch-harrison-1 is checked weekly there, as cwh-backup, one hour after its prune slot (prunes are at 09:00/12:00/15:00, so checks are at 10:00/13:00/16:00 on the same day). Checks reuse the prune profiles and are Salt-managed the same way: a schedule table, timer drop-ins with the zone in OnCalendar, enabled timers. They share the prunes' host-wide lock, so an overrunning prune only delays its check. Checks on other hosts stay off.

HITL: the maintainer reviews the first check results and runs `state.apply`.

## Acceptance criteria

- [x] 21 Salt-managed check timers on ch-harrison-1, each one hour after the same repository's prune
- [x] `restic-check@` runs as cwh-backup on ch-harrison-1 through a Salt-managed template drop-in
- [ ] After the first full week, every check exited 0 or its failure is recorded under Comments with a follow-up
- [ ] No check or prune ran inside the backup window
- [ ] No file in any repository is owned by anyone but cwh-backup afterwards

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Progress (2026-11-29): built and tested, waiting on apply

- The check unit from ticket 04 is installed on ch-harrison-1 from master `8a7d8e1` (md5 verified under ticket 01).
- Salt: ch-harrison-1's `prune.sls` became `maintenance.sls` and now generates, from the same 21-repository table, a `restic-check@prune_<name>.timer.d/schedule.conf` one hour after each prune (10:00/13:00/16:00 America/Vancouver) and an enabled `restic-check@prune_<name>.timer`. The checks reuse the prune profiles. Prune drop-ins gain the explicit zone too.
- `runas.sls` adds `restic-check@.service.d/runas.conf` (`User=`/`Group=cwh-backup`), the same user as the prunes, since they share the lock file and cache directories.
- `state.test`: 21 new check drop-ins, 21 check timers to start, 21 prune drop-ins updated (header path, zone) with their timer restarts, and the check run-as drop-in. No failures besides the existing `git.latest` one.
- After apply, run `systemctl daemon-reload`: the new service drop-in is not reloaded by Salt.

### Progress (2026-11-29, evening): applied

Applied and reloaded on ch-harrison-1. 21 check timers enabled, each an hour after its prune. The first one, `restic-check@prune_music` (Sun 16:00 PST, ran 17:05-17:22 MST after the host's tzdata fix), ran as cwh-backup, logged `ISO week 48: reading data subset 7/7.` and `no errors were found`, exit 0; nothing in `restic-music` is owned by anyone but cwh-backup. Prunes and checks run 09:00-17:00, outside the backup window. The week completes after Sat 2026-12-05 16:00.
