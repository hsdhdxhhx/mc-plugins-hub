---
name: MentionPing
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/mention-ping/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/mention-ping/MentionPing-1.0.0.jar
summary: "Highlights @player mentions in chat with configurable MiniMessage formatting, sound, and actionbar alerts."
---
# MentionPing

MentionPing detects `@player` mentions in chat, highlights them with MiniMessage formatting, and notifies the mentioned player with a sound and optional actionbar alert.

## Features

- Highlights online `@player` mentions in chat using configurable MiniMessage formatting.
- Plays configurable Adventure sound effects to mentioned players.
- Displays an optional actionbar notification showing who mentioned the player.
- Includes a persistent per-player `/mentionping toggle` command and `/mentionping reload`.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/mentionping toggle` (`mentionping.use`) | Toggle personal mention alerts on or off. | `true` |
| `/mentionping reload` (`mentionping.reload`) | Reload `config.yml` from disk. | `op` |
| `mentionping.mention` | Allow mentioning other players in chat with `@player`. | `true` |

Alias: `/mp`

## Default Configuration

```yaml
enabled: true
allow-self-mention: false
require-permission-to-mention: true

# MiniMessage format for highlighted mentions. Placeholder: <player>
highlight-format: "<yellow><bold>@<player></bold></yellow>"

sound:
  enabled: true
  key: "minecraft:entity.experience_orb.pickup"
  source: "PLAYER"
  volume: 1.0
  pitch: 1.2

actionbar:
  enabled: true
  # MiniMessage format for actionbar notification. Placeholder: <sender>
  format: "<gold><sender></gold> <gray>mentioned you in chat</gray>"

messages:
  prefix: "<dark_gray>[<gold>MentionPing</gold>]</dark_gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can toggle mention alerts.</red>"
  toggled-on: "<green>Mention alerts enabled.</green>"
  toggled-off: "<yellow>Mention alerts disabled.</yellow>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: /mentionping <toggle|reload></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
