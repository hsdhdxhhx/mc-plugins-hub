---
name: IpBanLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/ip-ban-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/ip-ban-lite/IpBanLite-1.0.0.jar
summary: Lightweight permanent and temporary IP ban manager for Paper 26.x.
---
# IpBanLite

IpBanLite is a lightweight permanent and temporary IP ban manager for Paper servers. It stores bans in `bans.yml`, enforces them at pre-login, and supports banning directly by IP or online player name.

## Features
- Permanent and temporary IP bans (`30m`, `12h`, `7d`, `perm`)
- Pre-login enforcement via `AsyncPlayerPreLoginEvent`
- Automatic IP resolution and kick for online targets
- Active ban inspection and unban tab completion
- Configuration reload without server restart

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/ipban <ip\|player> [duration] [reason]` | Ban an IP or online player's IP | `ipbanlite.admin` |
| `/ipunban <ip>` | Remove an IP ban | `ipbanlite.admin` |
| `/ipbanlite list` | List active IP bans | `ipbanlite.admin` |
| `/ipbanlite check <ip\|player>` | Check ban status for an IP or player | `ipbanlite.admin` |
| `/ipbanlite reload` | Reload `config.yml` and `bans.yml` | `ipbanlite.admin` |
| Bypass | Exempt online player from kick on IP ban | `ipbanlite.bypass` |

## Default `config.yml`

```yaml
default-reason: "Banned by an administrator."
kick-online-on-ban: true
log-bans: true
ban-screen-format: "Your IP is banned. Reason: {reason} | Expires: {expires}"
messages:
  prefix: "[IpBanLite] "
  no-permission: "You do not have permission to run this command."
  reloaded: "Configuration and IP bans reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
