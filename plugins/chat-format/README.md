---
name: ChatFormat
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chat-format/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chat-format/ChatFormat-1.0.0.jar
summary: Lightweight MiniMessage chat formatting and permission-based prefix plugin for Paper.
---
ChatFormat is a lightweight chat formatting and prefix management plugin for Paper servers. It formats chat messages using Adventure MiniMessage with permission-based group prefixes, per-player overrides, hover text, and click-to-suggest commands.

## Features

- Formats server chat using Paper's `AsyncChatEvent` and `ChatRenderer` with Adventure MiniMessage.
- Supports priority-ordered permission group prefixes and per-player prefix overrides.
- Adds configurable hover tooltips and click-to-suggest commands on player names.
- Includes `/chatformat` management commands with tab completion and live config reloading.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/chatformat reload` | Reload `config.yml` from disk | `chatformat.reload` | `op` |
| `/chatformat setprefix <player> <prefix>` | Set a custom MiniMessage prefix for a player | `chatformat.setprefix` | `op` |
| `/chatformat clearprefix <player>` | Remove a player's custom prefix override | `chatformat.setprefix` | `op` |
| `/chatformat help` | Display available commands | `chatformat.admin` | `op` |
| - | Allow MiniMessage tags in chat messages | `chatformat.minimessage` | `op` |

## Configuration

```yaml
# ChatFormat configuration
# Uses Adventure MiniMessage format: https://docs.advntr.dev/minimessage/format.html
# Available placeholders in default-format: <prefix>, <player>, <displayname>, <message>

default-format: "<prefix><player><dark_gray>: <white><message>"

# Hover text shown when hovering over the player name (leave empty "" to disable)
hover-text: "<gray>Player: <white><player>\n<gray>Click to message"

# Command suggested in chat when clicking the player name (leave empty "" to disable)
click-suggest-command: "/msg <player> "

# Fallback prefix when no player override or group permission matches
default-prefix: "<gray>[Member] "

# Permission-based group prefixes, evaluated from highest priority to lowest
groups:
  admin:
    permission: "chatformat.group.admin"
    priority: 100
    prefix: "<red>[Admin] "
  moderator:
    permission: "chatformat.group.moderator"
    priority: 80
    prefix: "<blue>[Mod] "
  vip:
    permission: "chatformat.group.vip"
    priority: 50
    prefix: "<gold>[VIP] "

# Per-player prefix overrides (managed via /chatformat setprefix and /chatformat clearprefix)
players: {}
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
