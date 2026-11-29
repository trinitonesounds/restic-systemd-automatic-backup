---
id: c052947b-ad97-4993-9bac-57888ea14e4d
title: "Every host runs the current scripts and units"
type: issue
status: done
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** Every host with restic runs the repo's current backup, check and prune scripts and systemd units, installed without touching anything under /etc/restic, and the install is verified. Today every host except ch-harrison-1 runs a version from before "backups wait for a running prune" (no 60 min backup lock wait, old 4 h retry window). On ch-harrison-1 a full `make install-systemd` on 2026-11-29 00:42 replaced the Salt-managed `_global.env.sh`, `default.env.sh` and `backup_exclude.txt` with the repo templates (root:root 0600), which locks `cwh-backup` out of every backup and prune profile there.

The install uses only the script and systemd install targets, never the config target. Salt cannot deploy the repo yet (salt-deploy-path 06/07), so this is a one-off push through Salt `cmd.run` over the checkouts the maintainer already pulled.

HITL: the maintainer runs the push and the Salt applies.

## Acceptance criteria

- [x] ch-harrison-1's three overwritten files are restored by `state.apply`, and `cwh-backup` can read `_global.env.sh` again (before its next prune)
- [x] Every reachable restic host has the current scripts and units, installed with the script and systemd targets only, followed by `systemctl daemon-reload`
- [x] Installed scripts and units are checked against the repo (md5 of the rendered files), per host, recorded under Comments
- [x] No file under /etc/restic changed on any host during the install
- [x] ch-nextcloud-2's `default` profile is reviewed (paths, tag, `--one-file-system`, whether the Nextcloud data directory is included) and the maintainer agrees what it backs up
- [x] ch-haproxy-3 (offline on 2026-11-29) gets the same install when it reconnects; noted under Comments if still pending

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Resolution (2026-11-29)

- ch-harrison-1's `_global.env.sh`, `default.env.sh` and `backup_exclude.txt` restored by the maintainer's `state.apply`. cwh-backup can read `_global.env.sh` again, and `default.env.sh` points at restic-homes.
- Tickets 04 and 06 were promoted impl/reenable-backups → develop → master (PR #4, master `8a7d8e1`). The maintainer pulled master on every VM and installed scripts and units only (`make install-systemd-noconf`, daemon-reload).
- Verified with Salt against files rendered from `origin/master`. On every reachable restic host (ch-git-2, ch-hvz-1, ch-mail-1, ch-haproxy-2, ch-nextcloud-2, ch-salt3k-1, ch-web-2, ch-web-3, ch-harrison-1), the md5 of `restic_backup.sh`, `restic_check.sh`, `restic_prune.sh`, `resticw`, `restic-backup@.service`, `restic-check@.service`/`.timer` and `restic-prune@.service`/`.timer` matches. No file under /etc/restic is newer than the pulled Makefile, and no unit needs a daemon-reload.
- `restic-backup@.timer` still differs on every host except ch-nextcloud-2: make skipped it because each host's hand-edited timer is newer than its build copy. Ticket 03's drop-ins reset `OnCalendar` and `RandomizedDelaySec`, so this does not affect the schedule.
- ch-harrison-1: the maintainer's interactive run failed with uutils `install` rejecting `-B` (salt-deploy-path 11). Under Salt, `install` is GNU 9.11, and `make -n install-systemd-noconf` has nothing left to install.
- ch-nextcloud-2 had never had the scripts or units installed; it now has them. Profile reviewed with the maintainer: it backs up `/` (one filesystem), including `/var/backups/autodbbackup/` (the database dumps, made by autodbbackup), and excludes the Nextcloud user data directories on purpose. Agreed as is.
- Pending: ch-haproxy-3 and ch-laptop-2 were offline. ch-haproxy-3 gets the same install when it reconnects; ch-laptop-2 belongs to ticket 08.
