---
id: 783081a5-d0b8-4024-b713-866fa8a17233
title: "Installing never overwrites a host's managed config"
type: issue
status: ready-for-agent
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** Reinstalling scripts and units on a host whose /etc/restic is managed elsewhere (Salt) cannot replace its config files. On 2026-11-29 a full `make install-systemd` on ch-harrison-1 replaced three Salt-managed files with templates and changed their owner and mode, locking out cwh-backup. The default install path must either skip existing config files or make the config install an explicit, separate step. Related: salt-deploy-path 01 (host install target without config) and 11 (uutils `install` breaks backup-suffix detection).

## Acceptance criteria

- [ ] A documented install target installs scripts and units only, and is the one the README tells repeat installs to use
- [ ] Running the default systemd install on a host with existing /etc/restic files leaves their content, owner and mode unchanged (scratch prefix test)
- [ ] First-time installs still get the template configs
- [ ] CHANGELOG entry

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.
