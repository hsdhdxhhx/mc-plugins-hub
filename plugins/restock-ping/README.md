---
name: RestockPing
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/restock-ping/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/restock-ping/RestockPing-1.0.0.jar
summary: Notifies nearby players or the last interacting player when a villager restocks trades.
---
# RestockPing

RestockPing notifies nearby players or the player who last interacted with a villager whenever that villager restocks its trades. It groups simultaneous trade replenishments per villager so players receive a single clean alert.

## Features

- Notifies players within a configurable radius or the last player who traded with the villager.
- Per-villager cooldown prevents duplicate alerts when multiple trades replenish at once.
- Supports ActionBar, chat, or combined notifications using MiniMessage formatting.
- Optional configurable sound cue on restock.
- Per-player toggle state persisted in player data.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/restockping toggle` | Toggle personal restock notifications on or off | `restockping.use` |
| `/restockping reload` | Reload `config.yml` from disk | `restockping.reload` |
| `restockping.use` | Receive restock notifications and use `/restockping toggle` | `true` |
| `restockping.reload` | Allow reloading plugin configuration | `op` |

## Configuration

```yaml
radius: 16.0
notify-last-interactor: true
last-interactor-max-distance: 64.0
cooldown-ms: 1500
display-mode: ACTION_BAR
message: "<green>Villager (<profession>) restocked trades at <x>, <y>, <z>.</green>"

sound:
  enabled: true
  key: "minecraft:entity.villager.yes"
  volume: 0.7
  pitch: 1.0
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
