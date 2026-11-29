---
id: 2956c54a-ff9c-44a2-837e-5929f0666905
title: "Salt schedules and enables every host's backups without overlap"
type: issue
status: ready-for-human
blocked_by:
  - 01-deploy-current-scripts-and-units.md
date: 2026-11-29
labels: []
---

**What to build:** Every server's restic backups run again, each at its own slot, and no two backups overlap. Each host's pillar has one schedule file (a profile to OnCalendar table, like `prune.sls` on ch-harrison-1) that Salt turns into `restic-backup@<profile>.timer.d/schedule.conf` drop-ins and enabled timers. Stock timer units stay untouched.

Agreed plan (America/Vancouver, start of slot):

| Start | restic-01 (30 min) | restic-homes (1 h) | Other (1 h) |
|---|---|---|---|
| 23:00 | ch-salt3k-1 | ch-parkes-2 default | |
| 23:30 | ch-mail-1 | | |
| 00:00 | ch-git-2 | ch-parkes-2 etc | |
| 00:30 | ch-haproxy-2 | | |
| 01:00 | ch-haproxy-3 | ch-harrison-1 default | ch-parkes-2 cwhphoto_docs |
| 01:30 | ch-web-2 | | |
| 02:00 | ch-web-3 | ch-harrison-1 etc | ch-parkes-2 weekly #1 |
| 02:30 | ch-nextcloud-2 | | |
| 03:00 | ch-hvz-1 (the ch-hvz-2 machine) | | ch-harrison-1 music, ch-parkes-2 weekly #2 |
| 04:00 | | | ch-parkes-2 weekly #3 (Sat, Sun) |

ch-parkes-2 weekly profiles: Mon cwhphoto, cwhphoto_200x; Tue cwhphoto_2010_3, cwhphoto_2014_6; Wed cwhphoto_2017_9, cwhphoto_2020_2; Thu cwhphoto_curtis, cwhphoto_kids; Fri cwhphoto_nancy, cwhphoto_other; Sat parkes_theology_videos, parkes_videos_2004_09, parkes_videos_2010_12; Sun parkes_videos_2013_16, parkes_videos_2017_20, parkes_videos_2021_24.

Every drop-in names the zone in OnCalendar (`... America/Vancouver`), sets `RandomizedDelaySec=300` and keeps `Persistent=true` (a missed backup catches up right away; a catch-up overlap just waits on the lock). ch-hvz-1's pillar stays under its current minion id (see 07). ch-laptop-2 and cp-curtis-workstation-2 are out of scope (see 08). ch-harrison-1's existing hand-made `restic-backup@.timer.d` and `restic-backup@music.timer.d` drop-ins and the `restic-backup@music.timer` instance file are replaced by the Salt-managed ones.

HITL: the maintainer runs `state.apply`.

## Acceptance criteria

- [ ] Each listed host has a Salt-managed schedule file; `init.sls` only includes it
- [ ] `state.test` on every reachable host shows the expected drop-ins and timers, nothing else unexpected
- [ ] After apply, `systemctl list-timers` on every host matches the table (next run times recorded under Comments)
- [ ] No two slots for the same repository or the same host overlap, checked mechanically from the pillar data
- [ ] The first night after apply, every backup exits 0 and none waited on a repository lock (journal checked, recorded under Comments)

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.
