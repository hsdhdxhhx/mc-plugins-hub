---
name: NickLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/nick-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/nick-lite/NickLite-1.0.0.jar
summary: Custom player nicknames with color code support and persistent storage.
---
# NickLite

NickLite allows players and staff to set custom nicknames with legacy color codes and persistent storage across sessions.

## Features
- Set or reset nicknames with `/nick <name|off|reload> [player]`
- Supports `&` color codes with a dedicated `nicklite.color` permission
- Configurable maximum nickname length (excluding color codes)
- Persists nicknames in `nicks.yml` and applies to display name and tab list

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/nick <name>` | Set your nickname | `nicklite.use` |
| `/nick off` | Reset your nickname | `nicklite.use` |
| `/nick <name\|off> <player>` | Set or reset another player's nickname | `nicklite.others` |
| `/nick reload` | Reload `config.yml` | `nicklite.reload` |

## Default Configuration
```yaml
prefix: "&8[&6Nick&8] &r"
max-length: 16
update-tab-list: true
nick-prefix: "~"
messages:
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can use this command."
  player-not-found: "&cPlayer not found or offline."
  too-long: "&cNickname exceeds the maximum length of {max} characters."
  nick-set: "&aNickname set to {nick}&a."
  nick-reset: "&eNickname has been reset."
  reloaded: "&aNickLite configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
