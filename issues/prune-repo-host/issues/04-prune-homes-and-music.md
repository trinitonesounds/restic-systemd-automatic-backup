---
id: 82dd562d-6213-4423-8cad-a912972d216f
title: "Prune restic-homes and restic-music"
type: issue
status: blocked
blocked_by:
  - 02-prune-restic-01-as-cwh-backup.md
  - 03-prune-schedule-for-many-repos.md
date: 2026-11-27
labels: []
---

**What to build:** restic-homes (written by ch-parkes-2 and ch-harrison-1) and restic-music (written by ch-harrison-1) are pruned on the agreed schedule, using the restic-01 pattern.

HITL: the maintainer reviews each dry-run prune.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [x] Salt-managed prune profiles exist for both repositories
- [x] A dry-run prune was reviewed for each, then one real prune ran through the unit and exited 0
- [ ] Afterwards `restic check` passes and every file is owned by `cwh-backup`, for both
- [x] Repository size before and after is recorded under Comments
- [x] Both prune timers are enabled on the agreed schedule

## Comments

### Progress (2026-11-29)

Delivered by ticket 02's widened scope: `prune_homes` and `prune_music` profiles, run-as-cwh-backup drop-in and timers come from Salt (`hosts/ch-harrison-1/roles/restic/maintenance.sls`, formerly `prune.sls`), enabled Sun 12:00 and 15:00 America/Vancouver.

First runs through the units, both `Result=success`, exit 0, no restarts:

| Repository | Ran (MST) | Removed | Size before | Size after |
|---|---|---|---|---|
| restic-homes | Sun 13:02-13:12 | 947713 blobs / 115.618 GiB (92.567 GiB deleted, 23.050 GiB repacked out) | ~577 GiB | 461.749 GiB (du: 463G) |
| restic-music | Sun 16:06 | nothing to prune | 241.586 GiB | 241.586 GiB (du: 242G) |

Afterwards no file under `/mnt/btrfs_raid/backups` is owned by anyone but cwh-backup. restic-music's weekly check (reenable-backups 05) ran Sun 17:05 MST as cwh-backup: `no errors were found`.

Open:
- No per-repository dry-run was reviewed: the maintainer chose to enable all 21 prune timers at once (ticket 02), so these real prunes ran on schedule. Needs the maintainer to accept that in place of the dry-run review.
- `restic check` for restic-homes: its weekly check is Sun 2026-12-06 13:00 (reenable-backups 05).

### Decision (2026-11-29)

The maintainer accepts the scheduled real prunes through the unit in place of a per-repository dry-run review.
Left on 04: restic-homes check (Sun 2026-12-06 13:00).
