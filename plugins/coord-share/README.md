---
name: CoordShare
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/coord-share/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/coord-share/CoordShare-1.0.0.jar
summary: "Share your current world and coordinates with all players, nearby teammates, or a specific player."
---
Share your current world and block coordinates (X, Y, Z) with all players, nearby players, or a specific player in one command. Includes configurable cooldowns, world display names, and MiniMessage formatting.

## Features

- Broadcast coordinates to all online players, nearby players within a radius, or a specific player
- Configurable per-player cooldown with a bypass permission
- Custom world display names and MiniMessage formatting
- Full tab completion for subcommands, radii, and online players

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/coordshare` | Share coordinates with all players | `coordshare.use` | `true` |
| `/coordshare all` | Share coordinates with all players | `coordshare.use` | `true` |
| `/coordshare nearby [radius]` | Share coordinates with nearby players | `coordshare.nearby` | `true` |
| `/coordshare to <player>` | Share coordinates with a specific player | `coordshare.player` | `true` |
| `/coordshare reload` | Reload `config.yml` | `coordshare.admin` | `op` |
| — | Bypass share cooldown | `coordshare.bypasscooldown` | `op` |

## Default Configuration

```yaml
cooldown-seconds: 10
default-nearby-radius: 100
max-nearby-radius: 1000

world-names:
  world: "Overworld"
  world_nether: "Nether"
  world_the_end: "The End"

format: "<dark_gray>[<aqua>Coords<dark_gray>] <white><player> <gray>is at <aqua><world> <white>(<x>, <y>, <z>)"
direct-format: "<dark_gray>[<aqua>Coords<dark_gray>] <white><player> <gray>shared with you: <aqua><world> <white>(<x>, <y>, <z>)"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
