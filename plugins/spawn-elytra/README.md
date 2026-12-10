---
name: SpawnElytra
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/spawn-elytra/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/spawn-elytra/SpawnElytra-1.0.0.jar
summary: Allow players to glide from world spawn with double-jump or midair sneak without needing an elytra equipped.
---
SpawnElytra lets players within a configurable radius of world spawn glide without equipping an elytra. Players can launch with double-jump or midair sneak, use optional in-flight boosts, and land safely without fall damage.

## Features

- Configurable spawn glide radius (2D horizontal or 3D spherical) and per-world enable list
- Supports double-jump, midair sneak, or both to start gliding
- Optional launch velocity and cooldown-based in-flight boost
- Automatic glide termination on ground or water contact with fall damage protection
- Personal and global toggle commands with live configuration reload

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/spawnelytra status` | Show global, personal, and spawn zone status | `spawnelytra.use` | `true` |
| `/spawnelytra toggle` | Toggle personal spawn glide preference | `spawnelytra.use` | `true` |
| `/spawnelytra toggle global` | Toggle spawn glide globally | `spawnelytra.toggle.global` | `op` |
| `/spawnelytra reload` | Reload `config.yml` | `spawnelytra.reload` | `op` |
| — | Allow using in-flight glide boosts | `spawnelytra.boost` | `true` |
| — | Grants all admin permissions | `spawnelytra.admin` | `op` |

## Default Configuration

```yaml
enabled: true

worlds:
  - world

radius: 64.0
use-3d-distance: false
trigger-mode: BOTH

launch-boost:
  enabled: true
  forward-velocity: 1.25
  upward-velocity: 0.45

in-flight-boost:
  enabled: true
  trigger: SWAP_HAND
  cooldown-seconds: 3.0
  power: 1.4
  max-boosts-per-flight: 2

disable-fall-damage: true
end-on-ground: true

effects:
  sound-enabled: true
  launch-sound: entity.firework_rocket.launch
  boost-sound: entity.firework_rocket.blast
  particle-enabled: true
  launch-particle: firework
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development with Bitcoin:

`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
