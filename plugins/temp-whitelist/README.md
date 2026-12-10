---
name: TempWhitelist
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/temp-whitelist/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/temp-whitelist/TempWhitelist-1.0.0.jar
summary: Time-limited whitelist manager with automatic expiration for Paper 26.x.
---
# TempWhitelist

TempWhitelist provides time-limited whitelist access for Paper servers. Players can be granted access for durations such as `30m`, `12h`, `7d`, or `perm`, with automatic expiration cleanup.

## Features
- Duration-based whitelist entries (`s`, `m`, `h`, `d`, or `perm`)
- Persistent YAML storage in `whitelist.yml`
- Periodic background cleanup for expired entries
- Bypass permission support (`tempwhitelist.bypass`)
- Runtime toggle and configuration reload commands

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/tempwhitelist add <player> [duration]` | Whitelist a player for a duration | `tempwhitelist.admin` |
| `/tempwhitelist remove <player>` | Remove a player from the whitelist | `tempwhitelist.admin` |
| `/tempwhitelist list` | List active whitelist entries | `tempwhitelist.admin` |
| `/tempwhitelist on\|off` | Enable or disable whitelist enforcement | `tempwhitelist.admin` |
| `/tempwhitelist reload` | Reload `config.yml` and `whitelist.yml` | `tempwhitelist.admin` |
| Bypass | Join without an active whitelist entry | `tempwhitelist.bypass` |

## Default `config.yml`

```yaml
enabled: true
default-duration: "24h"
cleanup-interval-seconds: 60
kick-message: "You are not on the whitelist or your access has expired."
messages:
  prefix: "[TempWhitelist] "
  no-permission: "You do not have permission to run this command."
  reloaded: "Configuration and whitelist reloaded."
  enabled: "Temporary whitelist is now enabled."
  disabled: "Temporary whitelist is now disabled."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
