---
id: 783081a5-d0b8-4024-b713-866fa8a17233
title: "Installing never overwrites a host's managed config"
type: issue
status: done
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** Reinstalling scripts and units on a host whose /etc/restic is managed elsewhere (Salt) cannot replace its config files. On 2026-11-29 a full `make install-systemd` on ch-harrison-1 replaced three Salt-managed files with templates and changed their owner and mode, locking out cwh-backup. The default install path must either skip existing config files or make the config install an explicit, separate step. Related: salt-deploy-path 01 (host install target without config) and 11 (uutils `install` breaks backup-suffix detection).

## Acceptance criteria

- [x] A documented install target installs scripts and units only, and is the one the README tells repeat installs to use
- [x] Running the default systemd install on a host with existing /etc/restic files leaves their content, owner and mode unchanged (scratch prefix test)
- [x] First-time installs still get the template configs
- [x] CHANGELOG entry

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Resolution (2026-11-29)

Done in b9e068b.

- Makefile: the config rule `$(DEST_DIR_CONF)/%` now has the build file as an order-only prerequisite and no `-b` backup, so make installs a config file only when it does not exist. An existing file is never replaced, re-owned or re-moded, however old it is. This applies to every `install-*` target that includes config.
- New target `make install-systemd-noconf`: scripts and systemd units only. `make -n install-systemd-noconf` shows no `etc/restic` paths. README (systemd TL;DR) tells repeat installs to use it; CLAUDE.md and CHANGELOG updated.

Test evidence (scratch prefixes under the session scratchpad; managed files pre-seeded with mode 0640 and mtime 2000-01-01, sources touched newer; before/after compared with `stat -c '%n %U:%G %a %s'` plus `md5sum`):

| Target | BAK_SUFFIX | First install | Repeat over managed config |
|---|---|---|---|
| install-systemd (before fix) | `--suffix=.test.bak` | templates installed | FAIL: all 3 files replaced by templates, mode 640 -> 600, `.bak` copies created |
| install-systemd | `--suffix=.test.bak` | templates installed (cmp with build/) | PASS: content, owner, mode unchanged, no `.bak` |
| install-systemd-noconf | `--suffix=.test.bak` | no config written | PASS: unchanged, no `.bak`, scripts and units installed |
| install-systemd / -noconf | default (uutils picks `-B`) | config installs now, but units fail on `-B` | config unchanged; units not installed |

The unit install still uses `-b $(BAK_SUFFIX)`, so on uutils `install` both targets still need `BAK_SUFFIX=--suffix=...` until salt-deploy-path 11 is fixed. This change takes no position on salt-deploy-path 01 beyond providing the scripts-and-units target it asks for.

### Closed (2026-11-29)

Merged to master (`8a7d8e1`) and used for the repeat installs under ticket 01. Every criterion met.
