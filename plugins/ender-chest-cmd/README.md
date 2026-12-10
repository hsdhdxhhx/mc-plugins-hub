---
name: EnderChestCmd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/ender-chest-cmd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/ender-chest-cmd/EnderChestCmd-1.0.0.jar
summary: "Open your Ender Chest or another player's Ender Chest from anywhere with /enderchest or /ec."
---
# EnderChestCmd

A lightweight Paper plugin that lets players open their Ender Chest from anywhere with `/enderchest` or `/ec`. Server staff with permission can also inspect another online player's Ender Chest and reload the configuration without restarting.

## Features

- Open your own Ender Chest anywhere using `/enderchest` or `/ec`
- View another online player's Ender Chest with `/enderchest <player>`
- Optional configurable sound effect when opening an Ender Chest
- Tab completion for online player names and the `reload` subcommand
- Zero external dependencies and MiniMessage-formatted chat messages

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/enderchest` (`/ec`) | Open your own Ender Chest | `enderchestcmd.use` | Everyone |
| `/enderchest <player>` | Open another online player's Ender Chest | `enderchestcmd.others` | OP |
| `/enderchest reload` | Reload `config.yml` | `enderchestcmd.reload` | OP |

## Configuration

```yaml
sound:
  enabled: true
  name: block.ender_chest.open
  volume: 0.5
  pitch: 1.0

messages:
  no-permission: "<red>You do not have permission to use this command."
  player-only: "<red>Only players can open an Ender Chest."
  player-not-found: "<red>Player '<player>' is not online."
  opened-other: "<green>Opened <player>'s Ender Chest."
  reloaded: "<green>EnderChestCmd configuration reloaded."
  usage: "<yellow>Usage: /enderchest [player|reload]"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
