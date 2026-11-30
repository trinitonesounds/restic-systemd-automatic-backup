---
id: e8c7aa4b-4705-4fe5-8b74-1d28205686a8
title: "The check runs like the prune: cached, locked, run-as-ready, rotating data subset"
type: issue
status: done
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** `restic-check@` gets the same treatment `restic-prune@` got. It can run as the repository's SFTP user through a template drop-in, has its own systemd cache directory, shares the prune's host-wide lock so only one maintenance job runs on a host at a time, and carries the same hardening and retry limit. Each run verifies the structure plus a fixed seventh of the pack data (`--read-data-subset=n/7`, n taken from the ISO week number at run time), so every pack is read once per 7-week cycle with no state file. Today the check unit runs as root with no cache directory, no hardening, no data verification, and a `Conflicts=` line naming a unit that does not exist.

## Acceptance criteria

- [x] The check unit uses a systemd cache directory and the same lock file as the prune unit (shared queue, documented in both units)
- [x] The check verifies a 1/7 data subset chosen from the ISO week; the subset in use is logged
- [x] Hardening and retry-limit arithmetic match the prune unit; the dead `Conflicts=` is gone
- [x] Scratch test: a check started while a prune holds the lock waits, then runs and exits 0; a check run as another user writes its cache where systemd put it
- [x] README documents running checks on the repository host as its SFTP user; shellcheck clean; CHANGELOG entry

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Resolution (2026-11-29)

Commit 06b7e21.

- `restic-check@.service`: `CacheDirectory=restic-check restic-prune`, `RESTIC_CACHE_DIR=%C/restic-check`, `ExecStart` wrapped in `flock %C/restic-prune/prune.lock` (the prune's lock file; both units' comments describe the shared queue and the shared `User=` requirement). Same hardening, `Restart=on-failure`, `RestartSec=300`, `StartLimitBurst=3` in `StartLimitIntervalSec=4h` (3 x (5 + 60) min). Dead `Conflicts=restic-backup.service` removed.
- `restic_check.sh`: `--read-data-subset=n/7` with n = `10#$(date +%V)` mod 7 + 1, logged as `ISO week 48: reading data subset 7/7.`; `--retry-lock 30m`; `B2_ARG=( )` fixes an empty-string argument when `B2_CONNECTIONS` is unset.
- `restic-check@.timer`: weekly, Sunday 06:00 (was monthly, which would not cover all 7 subsets). Ticket 05 overrides the schedule per repository.
- README (TL;DR step, "Automated Backup Checks", "Shared repository across hosts" step for the check drop-in) and CHANGELOG updated.

Test evidence:
- Red: old script against a scratch repo logged no subset. Green: `ISO week 48: reading data subset 7/7.`, `no errors were found`, exit 0.
- `shellcheck bin/*.sh etc/restic/*.env.sh` clean. `make install-systemd PREFIX=<scratch> BAK_SUFFIX=--suffix=.test.bak` OK, placeholders rendered. `systemd-analyze verify` on the rendered check service and timer: only the usual `man restic(1)` doc warning.
- Lock queue (user units, restic 0.20.0): prune instance with a profile that sleeps 25 s held `prune.lock` (`flock -n` failed); check started 03:05:07 stayed active with no child (waiting in flock); prune finished 03:05:30.80, check began 03:05:30.82, `no errors were found`, Result=success, ExecMainStatus=0, NRestarts=0.
- Cache: inotify on `%C/restic-check` showed restic creating and removing `restic-check-cache-<n>` there; the default `~/.cache/restic` was untouched.
- Not done: running the check as a different user. That needs system units, which the scratch rules forbid; the user-mode test only shows the cache follows `%C/restic-check`. The other-user part is left for ticket 05's first run as cwh-backup on ch-harrison-1, so that box stays unticked.
- Scratch user units and `~/.cache/restic-check`, `~/.cache/restic-prune` removed afterwards.

### Closed (2026-11-29)

The other-user half of the scratch test was covered by the first real run as cwh-backup on ch-harrison-1: `restic-check@prune_music.service` (17:05-17:22 MST) had `User=cwh-backup`, `Result=success`, exit 0, `NRestarts=0`, and logged `ISO week 48: reading data subset 7/7.` and `no errors were found`. systemd created `/var/cache/restic-check` and `/var/cache/restic-prune` (with `prune.lock`) owned by cwh-backup; restic's temporary check cache was created there and removed afterwards. Nothing in `restic-music` was owned by anyone but cwh-backup afterwards.
