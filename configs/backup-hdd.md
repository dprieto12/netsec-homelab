# Backup HDD Config
Entry for backup-hdd from ```etc/pve/storage.cfg```:

```bash
dir: backup-hdd
        path /mnt/pve/backup-hdd
        content backup
        is_mountpoint 1
        nodes pve
        shared 0
```

## _Related: Backup [Log](../docs/journal/12-21-26.md) and [Runbook](../docs/runbooks/backup-and-restore.md)_