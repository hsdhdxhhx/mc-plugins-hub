---
name: BackupLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/backup-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/backup-lite/BackupLite-1.0.0.jar
summary: Lightweight asynchronous ZIP backup plugin with scheduled runs and automatic pruning for Paper servers.
---
BackupLite creates scheduled and manual ZIP archives of configured world and server directories without blocking the main server thread. It automatically excludes the backup output directory and lock files such as `session.lock`, and prunes old archives based on a configurable limit.

## Features

- Asynchronous ZIP compression with configurable compression level (`0` to `9`)
- Scheduled interval backups and manual on-demand execution
- Automatic exclusion of the backup directory, `session.lock`, and custom glob patterns
- Automatic pruning of older archives beyond `max-backups`
- Full command tab completion and permission-gated admin notifications

## Commands & Permissions

| Command | Alias | Description | Permission | Default |
| --- | --- | --- | --- | --- |
| `/backuplite now` | `/backup now` | Start an asynchronous backup immediately | `backuplite.admin` | `op` |
| `/backuplite list` | `/backup list` | List stored backup archives and sizes | `backuplite.admin` | `op` |
| `/backuplite reload` | `/backup reload` | Reload `config.yml` and reschedule tasks | `backuplite.admin` | `op` |

## Configuration

```yaml
# BackupLite Configuration

# Directory where backup ZIP archives are stored (relative to the server root, or an absolute path).
backup-folder: backups

# World or server directories/files to include in each backup (relative to the server root).
targets:
  - world
  - world_nether
  - world_the_end

# File or folder name patterns to exclude from backups.
# The backup output folder itself and session.lock are always excluded.
exclude-patterns:
  - session.lock
  - "*.tmp"
  - "*.lck"

# Interval between automatic backups in minutes. Set to 0 to disable scheduled backups.
interval-minutes: 60

# Maximum number of backup archives to keep. Older backups are deleted automatically.
# Set to 0 to keep all backups.
max-backups: 10

# ZIP compression level (0 = store only, 1 = fastest, 6 = balanced, 9 = maximum).
compression-level: 6

# Save loaded worlds before starting a backup.
save-worlds-before-backup: true

# Broadcast backup start and completion messages to online players with backuplite.admin.
broadcast-to-ops: true
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
