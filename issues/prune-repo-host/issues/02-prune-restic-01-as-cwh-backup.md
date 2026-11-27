---
id: eea74e85-a83e-4a5c-aa47-456fce5134cb
title: "Prune restic-01 from ch-harrison-1 as cwh-backup, managed by Salt"
type: issue
status: ready-for-human
blocked_by: []
date: 2026-11-27
labels: []
---

**What to build:** restic-01 is pruned weekly from ch-harrison-1 by `restic-prune@`, running as `cwh-backup` so the repository stays readable by every SFTP client. The prune profile and the prune unit's run-as-cwh-backup drop-in are managed by Salt in ch-harrison-1's host pillar (one data file per concern, `init.sls` only includes). Password files stay out of Salt. This is the tracer bullet: the pattern the other repositories reuse.

HITL: the maintainer reviews the dry-run prune and runs the Salt apply.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune. The backup unit already runs as `cwh-backup` on ch-harrison-1 through a Salt-managed drop-in; the prune unit has no such drop-in yet, so it would run as root and leave root-owned files. This partly covers salt-deploy-path 10 (the prune half).

## Acceptance criteria

- [ ] A Salt-managed prune profile for restic-01 exists on ch-harrison-1, readable by `cwh-backup`
- [ ] `restic-prune@` runs as `cwh-backup` on ch-harrison-1 via a Salt-managed drop-in
- [ ] A dry-run prune was reviewed, then one real prune ran through the unit and exited 0
- [ ] Afterwards `restic check` passes and no file in the repository is owned by anyone but `cwh-backup`
- [ ] restic-01's prune timer is enabled
