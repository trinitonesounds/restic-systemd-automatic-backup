---
id: e8c7aa4b-4705-4fe5-8b74-1d28205686a8
title: "The check runs like the prune: cached, locked, run-as-ready, rotating data subset"
type: issue
status: ready-for-agent
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** `restic-check@` gets the same treatment `restic-prune@` got. It can run as the repository's SFTP user through a template drop-in, has its own systemd cache directory, shares the prune's host-wide lock so only one maintenance job runs on a host at a time, and carries the same hardening and retry limit. Each run verifies the structure plus a fixed seventh of the pack data (`--read-data-subset=n/7`, n taken from the ISO week number at run time), so every pack is read once per 7-week cycle with no state file. Today the check unit runs as root with no cache directory, no hardening, no data verification, and a `Conflicts=` line naming a unit that does not exist.

## Acceptance criteria

- [ ] The check unit uses a systemd cache directory and the same lock file as the prune unit (shared queue, documented in both units)
- [ ] The check verifies a 1/7 data subset chosen from the ISO week; the subset in use is logged
- [ ] Hardening and retry-limit arithmetic match the prune unit; the dead `Conflicts=` is gone
- [ ] Scratch test: a check started while a prune holds the lock waits, then runs and exits 0; a check run as another user writes its cache where systemd put it
- [ ] README documents running checks on the repository host as its SFTP user; shellcheck clean; CHANGELOG entry

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.
