---
id: 71285e48-06b8-492e-934b-8a1f2821b71c
title: "A prune schedule that does not stack every repository at once"
type: issue
status: done
blocked_by:
  - 02-prune-restic-01-as-cwh-backup.md
date: 2026-11-27
labels: []
---

**What to build:** All of ch-harrison-1's repositories get pruned weekly without their prunes running at the same moment on one disk, and without a prune overlapping any writer's backup window. Every prune timer defaults to Sunday 05:00, so enabling 22 instances as they are would start 22 prunes together.

HITL: the maintainer chooses the approach (for example staggered per-repository timer schedules, or one run that prunes the repositories in sequence) and the schedule.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [x] The chosen approach is recorded under Comments, with the schedule
- [x] No two prunes on ch-harrison-1 are scheduled to run at the same time
- [x] No prune is scheduled inside a backup window of any host that writes the repository
- [x] The schedule is managed by Salt

## Comments

### Approach chosen (2026-11-29)

The maintainer chose one timer per repository on a staggered weekly schedule, plus a host-wide lock in `restic-prune@.service` (`flock`), so no two prunes run together even when one overruns or `Persistent=` catches up after downtime. The schedule lives in Salt (`hosts/ch-harrison-1/roles/restic/prune.sls`) as per-timer `OnCalendar` drop-ins, host time (PST):

| Day | 09:00 | 12:00 | 15:00 |
|---|---|---|---|
| Sun | restic-01 | homes | music |
| Mon | cwhphoto | cwhphoto-200x | cwhphoto-2010-3 |
| Tue | cwhphoto-2014-6 | cwhphoto-2017-9 | cwhphoto-2020-2 |
| Wed | cwhphoto-curtis | cwhphoto-docs | cwhphoto-kids |
| Thu | cwhphoto-nancy | cwhphoto-other | parkes-theology-videos |
| Fri | parkes-videos-2004-09 | parkes-videos-2010-12 | parkes-videos-2013-16 |
| Sat | parkes-videos-2017-20 | parkes-videos-2021-24 | parkes-videos |

Backup windows seen on 2026-11-29: ch-harrison-1 01:45 and 02:45 PST (+10 min random), ch-hvz-1 04:00 MST. ch-parkes-2 has every restic backup timer disabled, and the other restic-01 writers show no active backup timer. The stock backup timer runs at 00:30. Not checked per writer: whatever ch-parkes-2 and the other restic-01 hosts will run once their timers are turned back on. Deployed with prune-repo-host 02; this ticket closes once applied and confirmed with `systemctl list-timers`.

### Resolution (2026-11-29)

Applied. `systemctl list-timers 'restic-prune@*'` on ch-harrison-1 lists all 21 timers at their slots (plus up to 10 min random delay), from Sun 09:08 for restic-01 to Sat 15:00 for restic-parkes-videos.

### Note (2026-11-29, later)

The prune drop-ins now carry the zone explicitly (`... America/Vancouver`), and ch-harrison-1's tzdata was updated to the current America/Vancouver rules (UTC-7), so the times in the table above are now in that zone rather than old PST. reenable-backups 05 added a weekly check one hour after each prune, sharing the prune's host-wide lock.
