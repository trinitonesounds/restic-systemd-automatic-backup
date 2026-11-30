---
id: 2956c54a-ff9c-44a2-837e-5929f0666905
title: "Salt schedules and enables every host's backups without overlap"
type: issue
status: blocked
blocked_by:
  - 01-deploy-current-scripts-and-units.md
date: 2026-11-29
labels: []
---

**What to build:** Every server's restic backups run again, each at its own slot, and no two backups overlap. Each host's pillar has one schedule file (a profile to OnCalendar table, like `prune.sls` on ch-harrison-1) that Salt turns into `restic-backup@<profile>.timer.d/schedule.conf` drop-ins and enabled timers. Stock timer units stay untouched.

Agreed plan (America/Vancouver, start of slot):

| Start | restic-01 (30 min) | restic-homes (1 h) | Other (1 h) |
|---|---|---|---|
| 23:00 | ch-salt3k-1 | ch-parkes-2 default | |
| 23:30 | ch-mail-1 | | |
| 00:00 | ch-git-2 | ch-parkes-2 etc | |
| 00:30 | ch-haproxy-2 | | |
| 01:00 | ch-haproxy-3 | ch-harrison-1 default | ch-parkes-2 cwhphoto_docs |
| 01:30 | ch-web-2 | | |
| 02:00 | ch-web-3 | ch-harrison-1 etc | ch-parkes-2 weekly #1 |
| 02:30 | ch-nextcloud-2 | | |
| 03:00 | ch-hvz-1 (the ch-hvz-2 machine) | | ch-harrison-1 music, ch-parkes-2 weekly #2 |
| 04:00 | | | ch-parkes-2 weekly #3 (Sat, Sun) |

ch-parkes-2 weekly profiles: Mon cwhphoto, cwhphoto_200x; Tue cwhphoto_2010_3, cwhphoto_2014_6; Wed cwhphoto_2017_9, cwhphoto_2020_2; Thu cwhphoto_curtis, cwhphoto_kids; Fri cwhphoto_nancy, cwhphoto_other; Sat parkes_theology_videos, parkes_videos_2004_09, parkes_videos_2010_12; Sun parkes_videos_2013_16, parkes_videos_2017_20, parkes_videos_2021_24.

Every drop-in names the zone in OnCalendar (`... America/Vancouver`), sets `RandomizedDelaySec=300` and keeps `Persistent=true` (a missed backup catches up right away; a catch-up overlap just waits on the lock). ch-hvz-1's pillar stays under its current minion id (see 07). ch-laptop-2 and cp-curtis-workstation-2 are out of scope (see 08). ch-harrison-1's existing hand-made `restic-backup@.timer.d` and `restic-backup@music.timer.d` drop-ins and the `restic-backup@music.timer` instance file are replaced by the Salt-managed ones.

HITL: the maintainer runs `state.apply`.

## Acceptance criteria

- [x] Each listed host has a Salt-managed schedule file; `init.sls` only includes it
- [x] `state.test` on every reachable host shows the expected drop-ins and timers, nothing else unexpected
- [ ] After apply, `systemctl list-timers` on every host matches the table (next run times recorded under Comments)
- [x] No two slots for the same repository or the same host overlap, checked mechanically from the pillar data
- [ ] The first night after apply, every backup exits 0 and none waited on a repository lock (journal checked, recorded under Comments)

Context (2026-11-29): every restic backup timer was disabled during the shared-repo restart loop. The loop is fixed and canary tests passed; the maintainer has pulled the latest repo on each server. Decisions from the 2026-11-29 grilling: no two backups run at once into the same repository or on the same host (see **Overlap** in GLOSSARY.md); all scheduled backups fall in the backup window 23:00-08:00 America/Vancouver; slots are 30 min for restic-01 backups and 1 h for everything else; each profile keeps its daily or weekly frequency.

## Comments

### Progress (2026-11-29): built and tested, waiting on apply

Salt tenant (`/srv/tower/tenant`, uncommitted):
- `hosts/<minion>/roles/restic/schedule.sls` on 11 hosts. Each holds a `(profile, repository, OnCalendar)` table, looped into `restic-backup@<profile>.timer.d/schedule.conf` drop-ins (`OnCalendar=` reset, then `<time> America/Vancouver`, `RandomizedDelaySec=300`; `Persistent=true` comes from the stock or existing timer) and `services.running` with `enable: True`, each timer watching its drop-in.
- `init.sls` now only includes, following the maintainer's convention. Profile data moved from `init.sls` to `config.sls` (ch-salt3k-1, ch-mail-1, ch-git-2, ch-haproxy-2, ch-web-2, ch-web-3, ch-nextcloud-2, ch-parkes-2), and `backup_exclude.txt` to `excludes.sls` (following the maintainer's split on ch-parkes-2).
- ch-parkes-2: the maintainer added the `restic` role grain. Its role pillar had never applied before. `config-cwhphoto.sls` holds all 11 cwhphoto profiles, taken verbatim from the host (no secrets; password files stay unmanaged), so 9 are unchanged and `cwhphoto_200x`/`cwhphoto_2010_3` only lose a leading blank line. Its `etc` and `parkes_*` profiles are still hand-made, not in pillar.
- ch-harrison-1: also removes its hand-made `restic-backup@.timer.d/schedule.conf` (01:45 for every profile) and the `restic-backup@music.timer` instance unit (`files_absent`, with `onlyif: test -e`; the objects formula needs at least one argument per entry).
- ch-hvz-1 (the ch-hvz-2 machine): its host pillar is under `hosts/ARCHIVED/`, which tower does not load, so a new `hosts/ch-hvz-1.curtishildebrand.net/roles/restic/` holds only `init.sls` + `schedule.sls`. Ticket 07 moves it.
- ch-haproxy-3 (offline): `schedule.sls` is included; its existing commented-out includes were left as found.

Checks:
- Plan check (script over the same table): 31 profiles, no overlap by repository or host, every slot inside 23:00-08:00.
- `systemd-analyze calendar` accepts the `Mon *-*-* 02:00:00 America/Vancouver` form.
- `state.test` on all reachable hosts: the schedule drop-ins and timers as listed, plus the expected `_global.env.sh` sync (ticket 02). On ch-parkes-2 it also first applies the restic role: the restic binary mode 0750, root's `restic_backup_rsa.pub` comment, and its profiles and excludes as above. The only failure is the existing `git.latest` deploy-key error (salt-deploy-path 06). Other pending changes are unrelated Salt drift (salt-minion overrides, exporters, postfix, resolved). ch-hvz-1 has 42 of them, likely because its host pillar is archived. Review those before a full highstate there.

Not done yet: the maintainer's `state.apply`, `list-timers` on each host, and the first night's results.

### Progress (2026-11-29, evening): applied, one blocker on SFTP fixed

Applied by the maintainer on ch-hvz-1, ch-harrison-1, ch-git-2, ch-salt3k-1, ch-mail-1, ch-web-2, ch-web-3, ch-nextcloud-2, ch-parkes-2, then ch-haproxy-2 after its haproxy/coraza drift was backported to Salt.

`systemctl list-timers`, next runs after apply (each timer enabled, schedule drop-in in place; times include the up-to-5-min random delay):

| Host | Profile | Next run |
|---|---|---|
| ch-salt3k-1 | default | Sun 23:02 |
| ch-mail-1 | default | Sun 23:33 |
| ch-git-2 | default | Mon 00:04 |
| ch-haproxy-2 | default | Mon 00:34 **PST** (see below) |
| ch-web-2 | default | Mon 01:32 |
| ch-web-3 | default | Mon 02:01 |
| ch-nextcloud-2 | default | Mon 02:30 |
| ch-hvz-1 | default | Mon 03:04 |
| ch-harrison-1 | default / etc / music | Mon 01:04 / 02:03 / 03:03 (shown in PST before its tzdata fix; now UTC-7) |
| ch-parkes-2 | default / etc / cwhphoto_docs | Sun 23:04 / Mon 00:04 / 01:00 |
| ch-parkes-2 | weekly cwhphoto* and parkes_* (16) | each on its planned day at 02:00 / 03:00 / 04:00 |

Found while checking:
- **SFTP was down** for every host writing to ch-harrison-1: sshd refused all `cwh-backup` logins with `bad ownership or modes for chroot directory "/mnt/btrfs_raid/backups"`. The directory's owner had changed to cwh-backup at 2026-11-29 00:25:36 PST. So the `Persistent=` catch-up runs at enable time failed on hvz-1, mail-1, salt3k-1, git-2, web-2, web-3 and all 17 SFTP profiles on parkes-2. The maintainer ran `chown root:root` on it; Salt now keeps it root:root 0755 (`roles/restic/server.sls`, `objects.directories`, sharing one `chroot` variable with `ChrootDirectory`). ch-haproxy-2's catch-up run afterwards saved a snapshot, exit 0.
- **Clock skew:** ch-harrison-1 (fixed by the maintainer) and **ch-haproxy-2 (still)** ran old tzdata with America/Vancouver at UTC-8, the other hosts UTC-7. ch-haproxy-2's 00:30 slot therefore fires at 01:30 on the other hosts' clocks, which is ch-web-2's restic-01 slot: an overlap until its tzdata is updated.
- Stray hand-made `restic-backup@.timer.d/schedule.conf` (template-level, 01:00-04:00) on hvz-1, mail-1, salt3k-1, git-2, web-2, web-3, haproxy-2: the per-profile drop-ins already overrode them; removed by the maintainer. ch-parkes-2's hand-made per-profile `/etc/systemd/system/restic-backup@<profile>.timer` files also still exist (drop-ins override them); the maintainer has the removal command.
- ch-haproxy-3 is not in `G@roles:restic`, so its reserved slot is not applied.
- `Persistent=` catch-up starts every missed timer on a host at once (17 at 15:51 on ch-parkes-2), which is a same-host overlap after downtime. Backups have no host lock like prunes do. Needs its own ticket.

Still open: ch-haproxy-2 tzdata, ch-haproxy-3, and the first night's results.
