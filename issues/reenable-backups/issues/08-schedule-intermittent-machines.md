---
id: 83a168bf-b53c-444c-bc14-e3e282431c8a
title: "Laptop and workstation backups have a schedule rule that suits machines that come and go"
type: issue
status: ready-for-human
blocked_by:
  - 03-salt-managed-backup-schedules.md
date: 2026-11-29
labels: []
---

**What to build:** ch-laptop-2 and cp-curtis-workstation-2 back up again, with a rule that fits machines that are often off at night. Fixed slots mean little when `Persistent=` catches up whenever the machine wakes, so the rule may differ from the servers' (for example, daytime or on-wake runs into repositories that no server writes at that time). Both were offline on 2026-11-29 and were left out of 03. The maintainer's notes put ch-laptop-2 on restic-homes.

HITL: the maintainer decides the rule.

## Acceptance criteria

- [ ] Each machine is inventoried (profiles, repositories, script version) once online
- [ ] The chosen rule is recorded under Comments, and how its catch-up runs interact with the overlap rule
- [ ] Both machines run current scripts and units and their timers are Salt-managed and enabled

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.
