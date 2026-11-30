---
id: a21f1404-b99f-4b99-b7b4-2973d21fbd87
title: "Minion ch-hvz-1 is renamed to ch-hvz-2"
type: issue
status: done
blocked_by:
  - 03-salt-managed-backup-schedules.md
date: 2026-11-29
labels: []
---

**What to build:** The Salt minion id matches the machine. The minion called ch-hvz-1 is the ch-hvz-2 hardware: the real ch-hvz-1 was retired soon after ch-hvz-2 came up, and the old id survived a migration. The rename re-keys the minion, moves its host pillar directory (including the backup schedule from 03), and leaves its restic backups unchanged.

HITL: the maintainer re-keys the minion.

## Acceptance criteria

- [x] The minion reports and is accepted as ch-hvz-2; the old key is removed
- [x] Its host pillar lives under the new id and renders the same (backup schedule included)
- [x] restic records the same host name before and after (snapshots so far use ch-hvz-2), so `forget --host` still matches its own snapshots
- [x] Any references to the old id in the tenant repo are updated or noted as historical

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Progress (2026-11-29)

The maintainer changed the minion id. Verified:
- The machine answers as `ch-hvz-2.curtishildebrand.net` (`/etc/salt/minion_id`), hostname `ch-hvz-2`. **The old key `ch-hvz-1.curtishildebrand.net` is still accepted** (not connected); remove it with `salt-key -d ch-hvz-1.curtishildebrand.net`.
- Pillar moved to `hosts/ch-hvz-2.curtishildebrand.net/roles/restic/` (`init.sls`, `schedule.sls`); `objects:files2` renders the same `restic-backup@default.timer.d/schedule.conf`. `restic-backup@default.timer` is enabled, next run Mon 03:04 MST. `state.test`: the drop-in's only change is its header comment, now naming the new pillar path.
- restic: the repository has 30 snapshots with host `ch-hvz-2` and none with `ch-hvz-1`, so `forget --host` keeps matching.
- Tenant references: the only ones outside `hosts/ARCHIVED/` are the new `init.sls` comment pointing at the archived pillar as historical.

Left: delete the old key, then close.

### Closed (2026-11-29)

The maintainer deleted the old key; `salt-key -L` lists only `ch-hvz-2.curtishildebrand.net` and `ch-hvz-3.curtishildebrand.net` for this cluster.
