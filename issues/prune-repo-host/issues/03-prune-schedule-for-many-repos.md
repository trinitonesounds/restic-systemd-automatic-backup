---
id: 71285e48-06b8-492e-934b-8a1f2821b71c
title: "A prune schedule that does not stack every repository at once"
type: issue
status: ready-for-human
blocked_by:
  - 02-prune-restic-01-as-cwh-backup.md
date: 2026-11-27
labels: []
---

**What to build:** All of ch-harrison-1's repositories get pruned weekly without their prunes running at the same moment on one disk, and without a prune overlapping any writer's backup window. Every prune timer defaults to Sunday 05:00, so enabling 22 instances as they are would start 22 prunes together.

HITL: the maintainer chooses the approach (for example staggered per-repository timer schedules, or one run that prunes the repositories in sequence) and the schedule.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [ ] The chosen approach is recorded under Comments, with the schedule
- [ ] No two prunes on ch-harrison-1 are scheduled to run at the same time
- [ ] No prune is scheduled inside a backup window of any host that writes the repository
- [ ] The schedule is managed by Salt
