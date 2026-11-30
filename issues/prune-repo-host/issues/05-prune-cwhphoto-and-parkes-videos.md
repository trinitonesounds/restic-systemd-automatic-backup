---
id: 7666bc40-eebf-42df-a710-b1bbac101317
title: "Prune the cwhphoto and parkes-videos repositories"
type: issue
status: blocked
blocked_by:
  - 02-prune-restic-01-as-cwh-backup.md
  - 03-prune-schedule-for-many-repos.md
date: 2026-11-27
labels: []
---

**What to build:** The 11 cwhphoto repositories and the 5 dated parkes-videos repositories (2004-09 through 2021-24), all written by ch-parkes-2, are pruned on the agreed schedule, using the restic-01 pattern. ch-harrison-1 needs every password file these repositories use; it has the cwhphoto one but not the cwhphoto-docs one. The unwritten parkes repositories are not part of this ticket (see 06).

HITL: the maintainer reviews the dry-run prunes and places the missing password file.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [x] ch-harrison-1 has every password file these repositories need, readable by `cwh-backup` and not stored in Salt
- [x] Salt-managed prune profiles exist for all 16 repositories
- [ ] A dry-run prune was reviewed for each, then one real prune ran through the unit and exited 0
- [ ] Afterwards `restic check` passes and every file is owned by `cwh-backup`, for each
- [ ] Repository sizes before and after are recorded under Comments
- [x] All 16 prune timers are enabled on the agreed schedule

## Comments

### Progress (2026-11-29)

Delivered by ticket 02's widened scope: all 16 prune profiles and timers come from Salt (`hosts/ch-harrison-1/roles/restic/maintenance.sls`), enabled Mon-Sat at 09:00 / 12:00 / 15:00 America/Vancouver (table in ticket 03), each followed an hour later by its weekly check (reenable-backups 05). The maintainer copied `pw-cwhphoto-docs.txt` from ch-parkes-2; every password file is `root:cwh-backup` 0640, not in Salt.

None of these 16 prunes has run yet. `list-timers` showed a "last" time of Sun 00:25 PST for them, but that is only the timestamp systemd set when the timers were first enabled; the services have no invocation. First runs: Mon 2026-11-30 (cwhphoto, cwhphoto-200x, cwhphoto-2010-3) through Sat 2026-12-05 (parkes-videos-2017-20, parkes-videos-2021-24).

Sizes before (du, 2026-11-29): cwhphoto 180G, cwhphoto-200x 89G, cwhphoto-2010-3 94G, cwhphoto-2014-6 83G, cwhphoto-2017-9 32G, cwhphoto-2020-2 12G, cwhphoto-curtis 61G, cwhphoto-docs 6.3G, cwhphoto-kids 59G, cwhphoto-nancy 33G, cwhphoto-other 227G, parkes-videos-2004-09 87G, parkes-videos-2010-12 69G, parkes-videos-2013-16 93G, parkes-videos-2017-20 95G, parkes-videos-2021-24 35G.

Open:
- As in ticket 04, there is no per-repository dry-run review; needs the maintainer to accept the scheduled real prunes in its place.
- After Sat 2026-12-05: each prune's result and size after, each check's result, and the ownership check.

### Decision (2026-11-29)

The maintainer accepts the scheduled real prunes through the unit in place of a per-repository dry-run review.
Left on 05: each prune's first run, size after, check result and ownership, after Sat 2026-12-05.
