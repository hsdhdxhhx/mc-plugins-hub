---
name: IgnoreList
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/ignore-list/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/ignore-list/IgnoreList-1.0.0.jar
summary: Lightweight player ignore list that hides chat from ignored players on Paper 26.x.
---
# IgnoreList

A lightweight Paper 26.x plugin that lets players hide chat messages from specific players.

## Features
- Ignore and unignore players with `/ignore` and `/unignore`.
- View ignored players with `/ignorelist`.
- Filters messages using Paper's `AsyncChatEvent` viewer list.
- Persists ignore lists per player UUID in `ignores.yml`.
- Staff bypass permission to prevent ignoring moderators or admins.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/ignore <player>` | Hide chat messages from a player | `ignorelist.use` | `true` |
| `/unignore <player>` | Stop ignoring a player | `ignorelist.use` | `true` |
| `/ignorelist` | List ignored players | `ignorelist.use` | `true` |
| `/ignorelist reload` | Reload `config.yml` | `ignorelist.admin` | `op` |
| — | Prevent other players from ignoring you | `ignorelist.bypass` | `op` |

## Default Configuration

```yaml
# IgnoreList configuration
messages:
  player-only: "<red>Only players can use this command.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-not-found: "<red>Player not found:</red> <white><target></white>"
  cannot-ignore-self: "<red>You cannot ignore yourself.</red>"
  cannot-ignore-staff: "<red>You cannot ignore this player.</red>"
  ignored: "<green>You are now ignoring</green> <white><target></white><green>.</green>"
  already-ignored: "<yellow>You are already ignoring</yellow> <white><target></white><yellow>.</yellow>"
  unignored: "<green>You are no longer ignoring</green> <white><target></white><green>.</green>"
  not-ignored: "<yellow>You are not ignoring</yellow> <white><target></white><yellow>.</yellow>"
  list-empty: "<gray>Your ignore list is empty.</gray>"
  list-header: "<gold>Ignored players (<count>):</gold> <white><players></white>"
  reloaded: "<green>IgnoreList configuration reloaded.</green>"
  usage-ignore: "<yellow>Usage: /ignore <player></yellow>"
  usage-unignore: "<yellow>Usage: /unignore <player></yellow>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
