---
name: PermLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/perm-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/perm-lite/PermLite-1.0.0.jar
summary: Lightweight YAML-backed permission and group manager for Paper 26.x servers.
---
# PermLite

PermLite is a lightweight, zero-dependency permission and group manager for Paper servers. It stores groups, inheritance, and player nodes in YAML and applies them through native Paper permission attachments.

## Features
- YAML-based group and player permission storage in `data.yml`
- Multi-parent group inheritance with cycle protection
- Supports negated permission nodes using a leading `-`
- Automatic attachment lifecycle on player join and quit
- Live reload and immediate attachment re-application via command

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/permlite user <player> <add\|remove\|group\|info> [value]` | Manage a player's group or nodes | `permlite.admin` |
| `/permlite group <name> <create\|delete\|add\|remove\|parent\|info> [value]` | Manage permission groups | `permlite.admin` |
| `/permlite apply` | Re-apply permissions to online players | `permlite.admin` |
| `/permlite reload` | Reload `config.yml` and `data.yml` | `permlite.admin` |

## Default `config.yml`

```yaml
default-group: "default"
auto-save: true
messages:
  prefix: "[PermLite] "
  no-permission: "You do not have permission to run this command."
  reloaded: "Configuration and permission data reloaded."
  applied: "Re-applied permissions to all online players."
  usage: "Usage: /permlite <user|group|apply|reload>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
