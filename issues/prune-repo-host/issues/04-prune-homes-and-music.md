---
id: 82dd562d-6213-4423-8cad-a912972d216f
title: "Prune restic-homes and restic-music"
type: issue
status: ready-for-human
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

- [ ] Salt-managed prune profiles exist for both repositories
- [ ] A dry-run prune was reviewed for each, then one real prune ran through the unit and exited 0
- [ ] Afterwards `restic check` passes and every file is owned by `cwh-backup`, for both
- [ ] Repository size before and after is recorded under Comments
- [ ] Both prune timers are enabled on the agreed schedule
