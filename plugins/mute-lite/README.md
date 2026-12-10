---
name: MuteLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/mute-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/mute-lite/MuteLite-1.0.0.jar
summary: Lightweight player mute and chat command restriction plugin for Paper 26.x.
---
# MuteLite

MuteLite is a lightweight mute and temporary mute plugin for Paper servers. It blocks public chat through Paper's `AsyncChatEvent` and restricts configurable messaging commands.

## Features
- Permanent and temporary mutes (`10m`, `1h`, `7d`, `perm`)
- Persistent UUID-based storage in `mutes.yml`
- Blocks public chat via `AsyncChatEvent`
- Blocks configurable private-message commands (`/msg`, `/tell`, `/w`, `/me`)
- Permission bypass (`mutelite.bypass`) and live config reload

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/mute <player> [duration] [reason]` | Mute a player | `mutelite.admin` |
| `/unmute <player>` | Unmute a player | `mutelite.admin` |
| `/mutelist` | List active mutes | `mutelite.admin` |
| `/mutelite reload` | Reload `config.yml` and `mutes.yml` | `mutelite.admin` |
| Bypass | Bypass mute restrictions | `mutelite.bypass` |

## Default `config.yml`

```yaml
default-reason: "Muted by an administrator."
notify-player: true
blocked-commands:
  - msg
  - tell
  - w
  - whisper
  - r
  - reply
  - me
messages:
  prefix: "[MuteLite] "
  no-permission: "You do not have permission to run this command."
  reloaded: "Configuration and mute records reloaded."
  muted-notice: "You are muted ({expires}). Reason: {reason}"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
