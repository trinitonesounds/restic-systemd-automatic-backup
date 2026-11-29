---
id: ed957187-6c52-49c6-a55d-66558a1e7bdd
title: "Decide what happens to the unwritten parkes repositories"
type: issue
status: needs-info
blocked_by: []
date: 2026-11-27
labels: []
---

**What to build:** Each repository on ch-harrison-1 that no host writes any more has a decided, carried-out fate. Prune only frees data that `forget` has released, and no host runs `forget` on these, so a prune timer alone does nothing for them. As of 2026-11-27:

- restic-parkes-videos: 241 snapshots, 375G, last snapshot 2024-07-06, no profile writes it
- restic-parkes-theology-videos: 1 snapshot, 39G, last snapshot 2024-07-08; ch-parkes-2 still has a profile for it

This ticket stays open until the maintainer decides. Options include keeping a repository as an archive, giving it a retention forget so a prune frees space, or deleting it.

HITL: the decision and any deletion are the maintainer's.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune.

## Acceptance criteria

- [ ] The maintainer's decision for each repository is recorded under Comments
- [ ] The decision is carried out (for example archived and documented, retention forget plus prune, or deleted)
- [ ] Any profile or timer left for a repository matches the decision
