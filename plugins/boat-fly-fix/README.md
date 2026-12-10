---
name: BoatFlyFix
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/boat-fly-fix/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/boat-fly-fix/BoatFlyFix-1.0.0.jar
summary: Prevents boat fly exploits on Paper servers by detecting unsupported upward movement and mid-air hovering.
---
Prevents boat fly exploits on Paper servers by monitoring players riding boats and chest boats for sustained upward velocity or mid-air hovering without supporting blocks or water underneath.

## Features

- Monitors both `Boat` and `ChestBoat` entities through `VehicleMoveEvent` and a scheduled check task.
- Checks a block footprint beneath the boat for water, bubble columns, waterlogged blocks, ice, and solid blocks.
- Allows brief legitimate jumps off blocks or waves using a configurable grace tick window.
- Supports three configurable enforcement actions: `PULL_DOWN`, `EJECT`, and `TELEPORT_BACK`, with optional escalation to ejection.
- Includes bypass permissions and automatic exemptions for Creative and Spectator modes.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/boatflyfix reload` (`/bff reload`) | Reloads `config.yml` and restarts the check task | `op` |
| `/boatflyfix status` (`/bff status`) | Displays current settings, tracked boats, and blocked count | `op` |
| `boatflyfix.admin` | Grants access to `/boatflyfix status` and `reload` | `op` |
| `boatflyfix.reload` | Grants access to `/boatflyfix reload` | `op` |
| `boatflyfix.bypass` | Exempts the player from boat fly checks | `false` |

## Configuration

```yaml
enabled: true
action: PULL_DOWN
grace-ticks: 18
max-upward-delta: 0.04
hover-fall-threshold: -0.06
pull-down-velocity: 0.45
check-interval-ticks: 5
escalate-eject-threshold: 4
notify-player: true
log-violations: false

messages:
  prefix: "[BoatFlyFix] "
  blocked: "Boat flight is not allowed on this server."
  reloaded: "Configuration reloaded."
  no-permission: "You do not have permission to run this command."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
