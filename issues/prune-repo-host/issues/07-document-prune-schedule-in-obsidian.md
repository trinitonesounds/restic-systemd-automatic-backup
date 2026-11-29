---
id: aad0dd43-cd0c-47a7-b5a8-26c3e7aceb27
title: "Document the prune schedule in the Obsidian restic note"
type: issue
status: ready-for-agent
blocked_by:
  - 03-prune-schedule-for-many-repos.md
date: 2026-11-29
labels: []
---

**What to build:** The maintainer's Obsidian note on restic backups shows when each repository is pruned, alongside when it is backed up, so the whole weekly schedule for ch-harrison-1's repositories can be read in one place. The note is `/home/curtis/Documents/Obsidian Vault/Scripting and other tech/Backups - restic.md`, which already has a table of backup times per host and repository under the heading "Repo Backup Times".

The schedule to document is the one recorded in ticket 03 (21 weekly prunes, 3 a day at 09:00, 12:00 and 15:00 PST, managed by Salt in ch-harrison-1's `prune.sls`). Read it from the Salt pillar, or from `systemctl list-timers 'restic-prune@*'` on ch-harrison-1, rather than from this ticket, in case it has changed.

Context: the note's times look like 12-hour clock without am/pm. The ch-laptop-2 restic-homes backups are listed at 12:00, and restic-homes is pruned Sunday 12:00. Check whether those backups run at noon or midnight. If noon, record the clash for the maintainer.

## Acceptance criteria

- [ ] Every repository's prune day and time appears under "Repo Backup Times" (as added rows or a column; keep the table's existing style), including restic-parkes-videos
- [ ] The note says prunes run on ch-harrison-1 as cwh-backup, from `restic-prune@<profile>.timer`, with a host-wide lock so only one runs at a time, and that the schedule lives in Salt
- [ ] Existing rows and other content in the note are unchanged, apart from the additions
- [ ] Any prune that overlaps a backup listed in the table is pointed out to the maintainer
