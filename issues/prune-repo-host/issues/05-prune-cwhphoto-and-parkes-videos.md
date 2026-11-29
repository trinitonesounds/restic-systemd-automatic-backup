---
id: 7666bc40-eebf-42df-a710-b1bbac101317
title: "Prune the cwhphoto and parkes-videos repositories"
type: issue
status: ready-for-human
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

- [ ] ch-harrison-1 has every password file these repositories need, readable by `cwh-backup` and not stored in Salt
- [ ] Salt-managed prune profiles exist for all 16 repositories
- [ ] A dry-run prune was reviewed for each, then one real prune ran through the unit and exited 0
- [ ] Afterwards `restic check` passes and every file is owned by `cwh-backup`, for each
- [ ] Repository sizes before and after are recorded under Comments
- [ ] All 16 prune timers are enabled on the agreed schedule
