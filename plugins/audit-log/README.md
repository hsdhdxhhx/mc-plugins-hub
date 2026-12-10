---
name: AuditLog
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/audit-log/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/audit-log/AuditLog-1.0.0.jar
summary: Lightweight administrator and sensitive command audit logger for Paper 26.x.
---
# AuditLog

AuditLog records administrator, console, and sensitive commands to daily log files in `plugins/AuditLog/logs/`. It supports command-prefix filtering, an in-memory recent buffer, and optional live staff notifications.

## Features
- Daily rotating plain-text log files (`logs/audit-YYYY-MM-DD.log`)
- Tracks operator commands, console commands, `auditlog.tracked` holders, and configurable command prefixes
- Asynchronous file writes to avoid main-thread I/O stalls
- In-memory recent buffer accessible via `/auditlog recent [count]`
- Optional live staff alerts via `auditlog.notify`

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/auditlog recent [count]` | Show recent audited commands | `auditlog.admin` |
| `/auditlog status` | Show current tracking settings | `auditlog.admin` |
| `/auditlog reload` | Reload `config.yml` | `auditlog.admin` |
| Staff Alerts | Receive live in-game audit notices | `auditlog.notify` |
| Tracked User | Always audit commands from this player | `auditlog.tracked` |

## Default `config.yml`

```yaml
track-op: true
track-console: true
track-all-commands: false
notify-staff: false
max-recent-buffer: 50
tracked-prefixes:
  - op
  - deop
  - ban
  - pardon
  - kick
  - gamemode
  - give
  - stop
  - whitelist
  - lp
  - execute
  - permlite
  - ipban
  - mute
  - tempwhitelist
ignored-prefixes:
  - auditlog
  - alog
messages:
  prefix: "[AuditLog] "
  no-permission: "You do not have permission to run this command."
  reloaded: "Configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
