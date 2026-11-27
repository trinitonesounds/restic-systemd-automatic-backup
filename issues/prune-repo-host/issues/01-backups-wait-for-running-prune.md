---
id: 541e2dbb-21d9-4998-b9ec-3978da1be28d
title: "Backups wait for a running prune instead of failing"
type: issue
status: ready-for-agent
blocked_by: []
date: 2026-11-27
labels: []
---

**What to build:** A backup that starts while a prune holds the repository's exclusive lock waits for the lock and then completes, the same way `forget` already waits. Today `restic backup` gives up immediately, the run fails, and the unit's retry burns one of its limited attempts.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [ ] The backup step waits on a locked repository for a bounded time before failing
- [ ] The wait fits the unit's retry-limit arithmetic, or that arithmetic is updated
- [ ] A scratch test shows a backup started during a held exclusive lock completes after the lock is released
- [ ] shellcheck clean; CHANGELOG entry
