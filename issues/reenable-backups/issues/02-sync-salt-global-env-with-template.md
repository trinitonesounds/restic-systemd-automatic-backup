---
id: 028f79af-8ae5-4eaa-a241-414877f57bbc
title: "Salt's global env file matches the repo template"
type: issue
status: done
blocked_by: []
date: 2026-11-29
labels: []
---

**What to build:** The `_global.env.sh` that Salt writes to every host matches the repo's current template, apart from the deliberate local values (default repository restic-01, the "managed by Salt" header). Upstream replaced `RESTIC_NOTIFY_BACKUP_STATS` with `RESTIC_BACKUP_STATS_DIR` (off when unset); Salt's copy still sets the old variable, which the current script ignores.

## Acceptance criteria

- [x] Salt's `_global.env.sh` content drops `RESTIC_NOTIFY_BACKUP_STATS`, gains the commented `RESTIC_BACKUP_STATS_DIR` line, and otherwise follows the template wording
- [x] Host-level overrides of this file's owner, group and mode (ch-harrison-1: group cwh-backup, 0640) still apply
- [x] `state.test` on every reachable restic host shows only the expected content change

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Resolution (2026-11-29)

- The maintainer had already replaced `RESTIC_NOTIFY_BACKUP_STATS` with the template's commented `RESTIC_BACKUP_STATS_DIR` line and notification comment in `roles/restic/files.sls` on the salt master (uncommitted in the tenant repo).
- Finished the sync: the template's "environment" spelling fix and a whitespace-only line. The `restic-01` default repository and the "managed by Salt" header stay.
- `state.sls_id /etc/restic/_global.env.sh_managed_object_file objects test=True` on every reachable restic host (`G@roles:restic`) shows exactly that content diff and nothing else. On ch-harrison-1, which already had the new content from the maintainer's apply, only the spelling fix. Its group cwh-backup / 0640 override still applies. ch-laptop-2 was offline.
- Takes effect on each host's next `state.apply`.
