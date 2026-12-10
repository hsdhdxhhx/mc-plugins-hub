---
name: DragonEgg
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/dragon-egg/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/dragon-egg/DragonEgg-1.0.0.jar
summary: Respawns the Dragon Egg on the exit portal or gives it to the top damage dealer on every Ender Dragon kill.
---
# DragonEgg

DragonEgg respawns the Dragon Egg on every Ender Dragon kill, even on subsequent fights where vanilla Minecraft does not generate another egg. It supports placing the egg on top of the End exit portal or delivering it to the top damage dealer or killer.

## Features

- Respawns a Dragon Egg on every Ender Dragon defeat in End worlds.
- Supports three delivery modes: `PORTAL` (on top of the exit portal pillar), `INVENTORY` (direct to player), and `DROP` (at player location).
- Tracks player damage during each dragon fight to select either `TOP_DAMAGE` or `KILLER`.
- Configurable MiniMessage broadcast with `%player%` and `%world%` placeholders.
- Includes `/dragonegg reload` and `/dragonegg status` commands with tab completion and permission nodes.

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/dragonegg reload` | Reloads `config.yml` from disk. | `dragonegg.reload` |
| `/dragonegg status` | Displays active settings and egg spawn count. | `dragonegg.status` |

`dragonegg.admin` (default: `op`) grants both `dragonegg.reload` and `dragonegg.status`.

## Configuration

```yaml
spawn-mode: PORTAL
recipient-selection: TOP_DAMAGE
spawn-on-first-kill: false
only-in-end-world: true
spawn-delay-ticks: 20
drop-if-inventory-full: true

broadcast:
  enabled: true
  message: "<dark_purple>[DragonEgg]</dark_purple> <gray>A Dragon Egg has spawned for <light_purple>%player%</light_purple> in <white>%world%</white>.</gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
