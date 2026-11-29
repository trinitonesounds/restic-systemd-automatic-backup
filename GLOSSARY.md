# Restic backup scheduling

Scheduled restic backups, forgets and prunes run by systemd timers on several hosts, many of them writing into shared repositories.

## Language

**Profile**:
A named set of settings (repository, password, paths, tag, retention) that one backup, check or prune job runs with.
_Avoid_: config, job

**Repository**:
One restic repository, which one or more hosts' profiles write into.
_Avoid_: repo store, bucket

**Backup window**:
The nightly period, 23:00 to 08:00, in which scheduled backups run. Prunes run outside it.
_Avoid_: maintenance window

**Slot**:
The period reserved for one scheduled backup, check or prune: 30 minutes for a restic-01 backup, 1 hour for any other backup or maintenance job.
_Avoid_: window (that is the backup window), time

**Overlap**:
Two backups running at the same time either into the same repository or on the same host. Backups on different hosts into different repositories running together are not an overlap.
_Avoid_: collision, conflict
