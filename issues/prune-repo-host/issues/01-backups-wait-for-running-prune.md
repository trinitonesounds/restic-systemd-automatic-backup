---
id: 541e2dbb-21d9-4998-b9ec-3978da1be28d
title: "Backups wait for a running prune instead of failing"
type: issue
status: done
blocked_by: []
date: 2026-11-27
labels: []
---

**What to build:** A backup that starts while a prune holds the repository's exclusive lock waits for the lock and then completes, the same way `forget` already waits. Today `restic backup` gives up immediately, the run fails, and the unit's retry burns one of its limited attempts.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [x] The backup step waits on a locked repository for a bounded time before failing
- [x] The wait fits the unit's retry-limit arithmetic, or that arithmetic is updated
- [x] A scratch test shows a backup started during a held exclusive lock completes after the lock is released
- [x] shellcheck clean; CHANGELOG entry

## Comments

### Resolution (2026-11-27)

- `bin/restic_backup.sh`: `restic backup` gets `--retry-lock 60m`. Backup takes a shared lock, so it only waits on an exclusive one (a prune, or another host's `forget`). The comment points at the unit's arithmetic and README.
- `restic-backup@.service`: the start-limit window now counts both lock waits: 3 x (5 min RestartSec + 5 min start delay + 60 min backup lock wait + 30 min forget lock wait + 60 min run) = 480 min, so `StartLimitIntervalSec=8h` (was 4h). The old 4 h never counted forget's 30 min wait either. Successful timer runs count too, so the backup timer should fire at most every 160 min (was 80). The shipped timer is daily.
- A prune that runs longer than 60 min still fails the waiting backup; systemd retries it 5 min later. Documented in the unit comment and README.
- README "Shared repository across hosts" and CHANGELOG updated, including the stale 4 h / 80 min figures in the retry-limit entry.
- Scratch test (restic 0.20.0, local repo): `restic prune` SIGSTOPped while holding its exclusive lock. A plain `restic backup` failed immediately (exit 11, "already locked exclusively"). `restic_backup.sh` started during the held lock was still waiting after 20 s; after SIGCONT the prune exited 0 and the script exited 0 (37 s total) with a new snapshot.
- shellcheck clean. Trial `make install-systemd` to a scratch prefix and `systemd-analyze verify` clean.
- Not this ticket: on this dev machine `make install-systemd` fails on config files because `install` is uutils coreutils, so the Makefile's GNU detection (`grep GNU`) picks the BSD `-B` flag. Worked around with `BAK_SUFFIX=--suffix=.test.bak`.
