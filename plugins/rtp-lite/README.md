---
name: RtpLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/rtp-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/rtp-lite/RtpLite-1.0.0.jar
summary: "Lightweight random teleportation plugin for Paper 26.x with async chunk loading, safe-spot checks, and cooldowns."
---
# RtpLite

RtpLite is a zero-dependency random teleportation plugin for Paper 26.x servers. It loads target chunks asynchronously and verifies solid ground with two-block air clearance before teleporting players.

## Features

- Configurable minimum and maximum teleport radius around world spawn or fixed coordinates.
- Asynchronous chunk loading via `world.getChunkAtAsync` with safety checks against lava, water, magma, cactus, void, and configured unsafe blocks.
- Configurable cooldown timer and warmup delay with optional movement cancellation.
- Per-world allowlist with optional fallback world, plus `/rtp <world>`, `/rtp <player>`, and `/rtp reload`.
- Tab completion for worlds, online players, and subcommands.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/rtp` | Teleport to a random safe location in the current or default world | `rtplite.use` |
| `/rtp <world>` | Teleport to a random safe location in a specific allowed world | `rtplite.use` |
| `/rtp <player>` | Teleport another online player to a random safe location | `rtplite.others` |
| `/rtp reload` | Reload `config.yml` from disk | `rtplite.reload` |
| `rtplite.use` | Allows using `/rtp` and `/rtp <world>` | `true` |
| `rtplite.others` | Allows teleporting other players with `/rtp <player>` | `op` |
| `rtplite.reload` | Allows reloading configuration with `/rtp reload` | `op` |
| `rtplite.bypass.cooldown` | Bypasses the `/rtp` cooldown | `op` |

## Default Configuration

```yaml
# RtpLite configuration

# Radius bounds around world spawn (or center.x / center.z when use-world-spawn is false)
radius:
  min: 100
  max: 2500

center:
  use-world-spawn: true
  x: 0
  z: 0

# Cooldown between teleports in seconds (0 to disable)
cooldown-seconds: 60

# Warmup delay before teleporting in seconds (0 to disable)
warmup-seconds: 3
cancel-on-move: true

# Maximum attempts to find a safe location per request
max-attempts: 25

# Allowed worlds for /rtp (empty list allows all loaded worlds)
allowed-worlds:
  - world

# Fallback world when /rtp is run from a disallowed world (leave empty to deny instead)
default-world: world

# Blocks that are never considered safe to stand on or inside
unsafe-blocks:
  - LAVA
  - WATER
  - MAGMA_BLOCK
  - CACTUS
  - FIRE
  - SOUL_FIRE
  - CAMPFIRE
  - SOUL_CAMPFIRE
  - SWEET_BERRY_BUSH
  - POWDER_SNOW
  - WITHER_ROSE
  - POINTED_DRIPSTONE

# MiniMessage formatted messages
messages:
  prefix: "<gray>[<aqua>RtpLite</aqua>]</gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>Only players can use /rtp without a target player.</red>"
  player-not-found: "<red>Player not found or offline: <white>{player}</white></red>"
  world-disabled: "<red>Random teleportation is disabled in <white>{world}</white>.</red>"
  world-not-found: "<red>Target world not found: <white>{world}</white></red>"
  cooldown: "<red>Please wait <white>{seconds}s</white> before using /rtp again.</red>"
  warmup-start: "<gray>Teleporting in <white>{seconds}s</white>. Do not move.</gray>"
  warmup-cancelled: "<red>Teleport cancelled because you moved.</red>"
  warmup-already-active: "<red>You already have a pending teleport.</red>"
  searching: "<gray>Searching for a safe location in <white>{world}</white>...</gray>"
  teleported: "<green>Teleported to <white>{x}, {y}, {z}</white> in <white>{world}</white>.</green>"
  teleported-other: "<green>Teleported <white>{player}</white> to <white>{x}, {y}, {z}</white> in <white>{world}</white>.</green>"
  no-safe-location: "<red>Could not find a safe location after {attempts} attempts. Try again.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: <white>/rtp [world|player|reload]</white></gray>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
