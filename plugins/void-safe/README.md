---
name: VoidSafe
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/void-safe/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/void-safe/VoidSafe-1.0.0.jar
summary: Rescues players who fall into the void with configurable per-world Y thresholds and rescue modes.
---
# VoidSafe

VoidSafe rescues players who fall below configurable per-world Y-level thresholds in the void. It tracks each player's last safe grounded position and supports multiple rescue modes with fall distance reset and cooldown controls.

## Features

- Per-world Y-level rescue thresholds (for example, `-64` in Overworld/Nether and `-10` in the End)
- Automatic tracking of each player's last safe, solid, hazard-free grounded location
- Three configurable rescue modes: `last-safe`, `world-spawn`, and `bounce-up`
- Resets fall distance and downward velocity on rescue to prevent fatal landing damage
- Configurable per-player cooldown and `voidsafe.bypass` permission

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/voidsafe reload` (`/vs reload`) | Reloads `config.yml` | `voidsafe.reload` (OP) |
| `/voidsafe status` (`/vs status`) | Displays active settings and world thresholds | `voidsafe.admin` (OP) |
| `voidsafe.use` | Allows void rescue for the player | `true` |
| `voidsafe.bypass` | Exempts the player from void rescue | `false` |
| `voidsafe.reload` | Grants access to `/voidsafe reload` | `op` |
| `voidsafe.admin` | Grants access to all `/voidsafe` subcommands | `op` |

## Configuration

```yaml
enabled: true
rescue-mode: "last-safe"
bounce-velocity: 2.2
reset-fall-distance: true
cooldown-seconds: 5
ignore-spectator: true

worlds:
  world: -64.0
  world_nether: -64.0
  world_the_end: -10.0

protect-unlisted-worlds: false
default-threshold: -64.0

messages:
  prefix: "&8[&bVoidSafe&8] &r"
  rescued-last-safe: "&aYou were rescued to your last safe location."
  rescued-world-spawn: "&aYou were rescued to world spawn."
  rescued-bounce-up: "&aYou were launched out of the void."
  cooldown-active: "&cVoid rescue is on cooldown for &e{seconds}s&c."
  no-permission: "&cYou do not have permission to do that."
  reloaded: "&aConfiguration reloaded."
  usage: "&eUsage: /voidsafe <reload|status>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
