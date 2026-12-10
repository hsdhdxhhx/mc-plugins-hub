---
name: DropHeadsLite
version: 1.0.0
mc: 1.21.x
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/drop-heads-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/drop-heads-lite/DropHeadsLite-1.0.0.jar
summary: Configurable player and vanilla mob head drops on death with Looting enchantment bonus.
---
DropHeadsLite is a lightweight Paper plugin that drops player heads and vanilla mob heads with configurable drop chances and Looting scaling.

## Features

- Drops the victim's `PLAYER_HEAD` on player death with the owning player set.
- Drops vanilla mob heads (`ZOMBIE`, `SKELETON`, `CREEPER`, `WITHER_SKELETON`, `PIGLIN`, `ENDER_DRAGON`) with per-mob drop rates.
- Adds configurable Looting bonus per enchantment level.
- Supports per-world disable list and optional player-kill requirement.

## Commands & Permissions

| Command | Permission | Default | Description |
| --- | --- | --- | --- |
| `/dropheads reload` | `dropheads.admin` | `op` | Reloads `config.yml`. |
| *(passive)* | `dropheads.use` | `true` | Allows a player's kills to roll head drops. |

## Default Configuration

```yaml
require-player-kill: true
player-head-chance: 0.25
looting-bonus-per-level: 0.05

mob-head-chances:
  ZOMBIE: 0.05
  SKELETON: 0.05
  CREEPER: 0.05
  WITHER_SKELETON: 0.05
  PIGLIN: 0.05
  ENDER_DRAGON: 0.50

disabled-worlds: []
```

## Requirements

- Paper or Purpur 1.21+
- Java 21+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
