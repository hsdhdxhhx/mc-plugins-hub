---
name: JoinQuitMsg
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/join-quit-msg/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/join-quit-msg/JoinQuitMsg-1.0.0.jar
summary: "Customize Paper join, first-join, and quit messages with MiniMessage or legacy colors and silent permissions."
---
# JoinQuitMsg

JoinQuitMsg lets you customize join, first-join, and quit messages on Paper servers using MiniMessage or legacy `&` color formatting. It also includes permission-based silent joins and quits, live configuration reloading, and in-game message previews.

## Features

- Custom join, first-join, and quit messages (set any message to `""` to suppress it)
- Supports both MiniMessage tags and legacy `&` / `&#RRGGBB` color codes
- Built-in placeholders: `{player}`, `{displayname}`, `{online}`, and `{max}`
- Optional `joinquitmsg.silent` permission to hide join and quit broadcasts for staff or specific groups
- Live `/joinquitmsg reload` and `/joinquitmsg test` commands with tab completion

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/joinquitmsg reload` (`/jqm reload`) | Reloads `config.yml` from disk | `joinquitmsg.admin` |
| `/joinquitmsg test <join\|firstjoin\|quit>` (`/jqm test ...`) | Previews the formatted message to you | `joinquitmsg.admin` |
| `joinquitmsg.admin` | Grants access to `/joinquitmsg` subcommands | `op` |
| `joinquitmsg.silent` | Hides join and quit messages for the player | `false` |

## Default Configuration

```yaml
# JoinQuitMsg Configuration
# Supports MiniMessage (<green>, <#55ff55>, <bold>) and legacy (&a, &#55ff55, &l) formatting.
# Available placeholders: {player}, {displayname}, {online}, {max}
# Set a message to "" to suppress it completely.

silent-permission-enabled: true

join:
  enabled: true
  message: "<dark_gray>[<green>+</green>]</dark_gray> <gray>{player}</gray> <dark_gray>({online}/{max})</dark_gray>"

first-join:
  enabled: true
  message: "<dark_gray>[<gold></gold>]</dark_gray> <yellow>Welcome <white>{player}</white> to the server!</yellow> <dark_gray>(#{online})</dark_gray>"

quit:
  enabled: true
  message: "<dark_gray>[<red>-</red>]</dark_gray> <gray>{player}</gray> <dark_gray>({online}/{max})</dark_gray>"

messages:
  prefix: "<gray>[<aqua>JoinQuitMsg</aqua>]</gray> "
  reloaded: "<green>Configuration reloaded."
  no-permission: "<red>You do not have permission to use this command."
  player-only: "<red>This command can only be run by a player."
  empty-message: "<yellow>That message is currently empty (suppressed)."
  usage: "<yellow>Usage: /joinquitmsg <reload|test <join|firstjoin|quit>>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
