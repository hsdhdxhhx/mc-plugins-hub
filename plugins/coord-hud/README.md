---
name: CoordHud
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/coord-hud/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/coord-hud/CoordHud-1.0.0.jar
summary: "Lightweight actionbar coordinate, facing direction, and world-time HUD for players."
---
# CoordHud

CoordHud displays a configurable coordinate, facing direction, and world-time HUD on the player's action bar without requiring client mods. Players can toggle the HUD on or off at any time.

## Features
- Actionbar display with `X`, `Y`, `Z`, 8-way cardinal direction, world name, and 24-hour game time
- Configurable update interval and format template in `config.yml`
- Per-player toggle with `/coordhud` or `/coords`
- Zero external dependencies

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/coordhud` (`/coords`) | Toggle the coordinate HUD | `coordhud.use` | `true` |
| `/coordhud toggle` | Toggle the coordinate HUD | `coordhud.use` | `true` |
| `/coordhud reload` | Reload `config.yml` | `coordhud.reload` | `op` |

## Default Configuration

```yaml
hud:
  enabled-by-default: true
  update-interval-ticks: 10
  format: "&bXYZ: &f%x% %y% %z% &8| &e%dir% &8| &7%time%"

messages:
  prefix: "&8[&bCoordHud&8]&r "
  enabled: "&aCoordinate HUD enabled."
  disabled: "&eCoordinate HUD disabled."
  reloaded: "&aCoordHud configuration reloaded."
  no-permission: "&cYou do not have permission to run this command."
  player-only: "&cOnly players can toggle the coordinate HUD."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
