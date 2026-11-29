---
id: c052947b-ad97-4993-9bac-57888ea14e4d
title: "Every host runs the current scripts and units"
type: issue
status: ready-for-human
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** Every host with restic runs the repo's current backup, check and prune scripts and systemd units, installed without touching anything under /etc/restic, and the install is verified. Today every host except ch-harrison-1 runs a version from before "backups wait for a running prune" (no 60 min backup lock wait, old 4 h retry window). On ch-harrison-1 a full `make install-systemd` on 2026-11-29 00:42 replaced the Salt-managed `_global.env.sh`, `default.env.sh` and `backup_exclude.txt` with the repo templates (root:root 0600), which locks `cwh-backup` out of every backup and prune profile there.

The install uses only the script and systemd install targets, never the config target. Salt cannot deploy the repo yet (salt-deploy-path 06/07), so this is a one-off push through Salt `cmd.run` over the checkouts the maintainer already pulled.

HITL: the maintainer runs the push and the Salt applies.

## Acceptance criteria

- [ ] ch-harrison-1's three overwritten files are restored by `state.apply`, and `cwh-backup` can read `_global.env.sh` again (before its next prune)
- [ ] Every reachable restic host has the current scripts and units, installed with the script and systemd targets only, followed by `systemctl daemon-reload`
- [ ] Installed scripts and units are checked against the repo (md5 of the rendered files), per host, recorded under Comments
- [ ] No file under /etc/restic changed on any host during the install
- [ ] ch-nextcloud-2's `default` profile is reviewed (paths, tag, `--one-file-system`, whether the Nextcloud data directory is included) and the maintainer agrees what it backs up
- [ ] ch-haproxy-3 (offline on 2026-11-29) gets the same install when it reconnects; noted under Comments if still pending

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.
