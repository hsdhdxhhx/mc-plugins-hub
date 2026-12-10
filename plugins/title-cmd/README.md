---
name: TitleCmd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/title-cmd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/title-cmd/TitleCmd-1.0.0.jar
summary: Send colored titles and subtitles to individual players or all online players via command.
---
# TitleCmd

TitleCmd lets administrators send formatted titles and subtitles to a specific player or everyone online using a single command.

## Features
- Send titles and optional subtitles separated by `|` using `/titlecmd send <player|all> <title> [| <subtitle>]`
- Supports `&` color codes via Paper Adventure Title API
- Configurable default fade-in, stay, and fade-out durations in ticks
- Tab completion and `/titlecmd reload` support

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/titlecmd send <player\|all> <title> [\| <subtitle>]` | Send a title to a player or all players | `titlecmd.send` |
| `/titlecmd reload` | Reload `config.yml` | `titlecmd.reload` |

## Default Configuration
```yaml
prefix: "&8[&bTitleCmd&8] &r"
fade-in-ticks: 10
stay-ticks: 70
fade-out-ticks: 20
messages:
  no-permission: "&cYou do not have permission to do that."
  player-not-found: "&cPlayer not found or offline."
  sent: "&aTitle sent to {target}."
  reloaded: "&aTitleCmd configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
