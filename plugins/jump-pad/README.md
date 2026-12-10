---
name: JumpPad
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/jump-pad/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/jump-pad/JumpPad-1.0.0.jar
summary: "Lightweight configurable jump pads with velocity, sound, particle effects, and fall-damage immunity."
---
JumpPad is a lightweight Paper plugin that launches players forward and upward when they step on configured pressure plates, base blocks, or per-location jump pads. It includes configurable sound and particle effects along with temporary fall-damage immunity.

## Features

- Trigger launches from configurable pressure plates, base blocks, or per-location jump pads.
- Set custom forward and vertical velocity per location with `/jumppad set`.
- Apply temporary fall-damage immunity after each launch to prevent accidental fall deaths.
- Customize launch cooldowns, sound effects, particle effects, and messages in `config.yml`.
- Zero external dependencies.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/jumppad set [forward] [vertical]` | Set a jump pad at your current block with optional velocities. | `op` (`jumppad.admin`) |
| `/jumppad remove` | Remove the jump pad at your current block. | `op` (`jumppad.admin`) |
| `/jumppad list` | List all configured per-location jump pads. | `op` (`jumppad.admin`) |
| `/jumppad reload` | Reload `config.yml` and saved jump pads. | `op` (`jumppad.admin`) |
| `jumppad.use` | Allows using jump pads. | `true` |
| `jumppad.admin` | Grants access to all `/jumppad` subcommands. | `op` |

## Default Configuration

```yaml
# Default JumpPad configuration

defaults:
  forward-velocity: 1.4
  vertical-velocity: 1.1
  cooldown-ms: 500
  fall-immunity-seconds: 5

triggers:
  # Pressure plates that act as jump pads when placed on a configured base block
  pressure-plates:
    - LIGHT_WEIGHTED_PRESSURE_PLATE
    - HEAVY_WEIGHTED_PRESSURE_PLATE
    - STONE_PRESSURE_PLATE
  # Base blocks required underneath a pressure plate (leave empty to allow any block underneath)
  base-blocks:
    - EMERALD_BLOCK
    - GOLD_BLOCK
    - SLIME_BLOCK
  # If true, stepping directly onto a configured base block without a plate also launches the player
  trigger-on-base-block: false

effects:
  sound:
    enabled: true
    # Supported presets: BAT_TAKEOFF, FIREWORK_LAUNCH, SLIME_JUMP, PISTON_EXTEND, WIND_CHARGE
    type: BAT_TAKEOFF
    volume: 1.0
    pitch: 1.1
  particles:
    enabled: true
    # Supported presets: CLOUD, FIREWORK, FLAME, HAPPY_VILLAGER, GUST
    type: CLOUD
    count: 16

messages:
  prefix: "&8[&aJumpPad&8] &r"
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can run this command."
  usage: "&7Usage: &e/jumppad <set [forward] [vertical] | remove | list | reload>"
  invalid-number: "&cVelocity values must be valid numbers."
  pad-set: "&aJump pad set at &f%world% (%x%, %y%, %z%) &7[forward=%forward%, vertical=%vertical%]"
  pad-removed: "&aJump pad removed at &f%world% (%x%, %y%, %z%)"
  pad-not-found: "&cNo jump pad found at your location."
  list-header: "&aConfigured Jump Pads (&f%count%&a):"
  list-empty: "&7No per-location jump pads configured."
  list-entry: "&7- &f%world% &7(&e%x%, %y%, %z%&7) &8[&fforward=%forward%, vertical=%vertical%&8]"
  reloaded: "&aConfiguration reloaded."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
