---
id: eea74e85-a83e-4a5c-aa47-456fce5134cb
title: "Prune restic-01 from ch-harrison-1 as cwh-backup, managed by Salt"
type: issue
status: done
blocked_by: []
date: 2026-11-27
labels: []
---

**What to build:** restic-01 is pruned weekly from ch-harrison-1 by `restic-prune@`, running as `cwh-backup` so the repository stays readable by every SFTP client. The prune profile and the prune unit's run-as-cwh-backup drop-in are managed by Salt in ch-harrison-1's host pillar (one data file per concern, `init.sls` only includes). Password files stay out of Salt. This is the tracer bullet: the pattern the other repositories reuse.

HITL: the maintainer reviews the dry-run prune and runs the Salt apply.

Context: shared-repo-restart-loop 04 moved pruning out of the per-host backup and named ch-harrison-1 as the prune host, but only for restic-01. ch-harrison-1 stores 22 repositories locally under its backups mount and serves them to other hosts over SFTP as `cwh-backup`. Since that change no backup prunes, so every one of these repositories grows until it gets a prune. The backup unit already runs as `cwh-backup` on ch-harrison-1 through a Salt-managed drop-in; the prune unit has no such drop-in yet, so it would run as root and leave root-owned files. This partly covers salt-deploy-path 10 (the prune half).

## Acceptance criteria

- [x] A Salt-managed prune profile for restic-01 exists on ch-harrison-1, readable by `cwh-backup`
- [x] `restic-prune@` runs as `cwh-backup` on ch-harrison-1 via a Salt-managed drop-in
- [x] A dry-run prune was reviewed, then one real prune ran through the unit and exited 0
- [x] Afterwards `restic check` passes and no file in the repository is owned by anyone but `cwh-backup`
- [x] restic-01's prune timer is enabled

## Comments

### Progress (2026-11-29)

Scope widened by the maintainer: every repository on ch-harrison-1 gets a Salt-managed prune profile and timer, all enabled on apply. There are **21** repositories under `/mnt/btrfs_raid/backups`, not 22. `restic-parkes-videos` is included even though no host writes it (ticket 06), so its prune frees nothing yet.

Repo:
- `restic-prune@.service` wraps `ExecStart` in `flock %C/restic-prune/prune.lock`, so one prune runs at a time per host, also when `Persistent=` catches up several timers after downtime. Scratch test (user units, restic 0.20.0): with the first prune's cgroup frozen while it held the lock, the second unit was only `flock` waiting. After thaw, both exited 0.
- README: put the run-as drop-in on the template, keep one `User=` per host, use `_` not `-` in profile names (`%I` unescapes `-` to `/`), and use per-timer `OnCalendar` drop-ins.

Salt (`/srv/tower/tenant/hosts/ch-harrison-1/roles/restic/`, uncommitted in the tenant repo):
- `prune.sls` (new, included from `init.sls`): a table of 21 `(profile, repo, password file, OnCalendar)` entries, looped into `/etc/restic/prune_<name>.env.sh` (640, group cwh-backup), `restic-prune@prune_<name>.timer.d/schedule.conf` drop-ins, the permissions of each password file it uses (640, group cwh-backup, never created), and `services.running` with `enable: True` for each timer. Each timer watches its schedule drop-in.
- `runas.sls`: adds `restic-prune@.service.d/runas.conf` (`User=`/`Group=cwh-backup`).
- Password files are not in Salt. Verified on ch-harrison-1 that every repository opens with the password file assigned to it (`cat config --no-lock`). The maintainer copied `pw-cwhphoto-docs.txt` from ch-parkes-2.
- Before any prune: no file in any of the 21 repositories is owned by anyone but cwh-backup, and every directory is owner-writable.
- `state.test` on ch-harrison-1: 48 file changes and 21 timers to start, nothing failing. The only failure is the pre-existing `git.latest` deploy-key error (salt-deploy-path 06). Unrelated pending changes are `journald.conf` and the `odrest.ddns.net` known_hosts entry.

Blocked on the maintainer:
- [x] `state.apply` on ch-harrison-1, then `systemctl daemon-reload` (Salt does not reload for the service drop-in). Check `systemctl show -p User restic-prune@prune_01.service` and `systemctl list-timers 'restic-prune@*'`.
- [x] Install the new `restic-prune@.service` on ch-harrison-1 (manual `make install-systemd`, since Salt cannot deploy the repo). Until then there is no lock, and the 3 h stagger is the only separation.
- [x] Review the dry-run prune for restic-01, run one real prune through the unit, then `restic check` and the ownership check. If apply happens before Sunday 09:00, `prune_01` runs on schedule before the review.

### Resolution (2026-11-29)

The maintainer reports the HITL steps done: Salt applied, dry-run reviewed, real prune, `restic check`. Verified on ch-harrison-1 afterwards:
- All 21 `restic-prune@prune_*.timer` are active with the staggered schedule (`systemctl list-timers`).
- `restic-prune@prune_01.service` resolves `User=cwh-backup` from `restic-prune@.service.d/runas.conf`.
- The installed `restic-prune@.service` has the `flock` lock.
- All password files are `root:cwh-backup` 0640, and no file under `/mnt/btrfs_raid/backups` is owned by anyone but cwh-backup.
- The journal shows no run of `restic-prune@prune_01.service` yet, so the real prune ran outside the unit. The unit's first run is the timer at Sun 2026-11-29 09:08 PST.
