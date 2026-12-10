---
name: NetherRoofBlock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/nether-roof-block/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/nether-roof-block/NetherRoofBlock-1.0.0.jar
summary: "Blocks building, portal creation, and player access above the Nether roof on Paper servers."
---
# NetherRoofBlock

NetherRoofBlock restricts building, portal creation, and player access above a configurable Y-level in Nether worlds. Players who reach the roof can be automatically moved back below the ceiling or to spawn, with optional periodic damage.

## Features

- Blocks block placement and fluid bucket usage at or above the configured Nether roof Y-level.
- Prevents Nether portals from generating on the roof and cancels portal or ender pearl teleports onto the roof.
- Periodically checks online players in Nether worlds and moves non-bypass players below the ceiling or to spawn, with optional roof damage.
- Supports `netherroofblock.bypass` permission, spectator mode exclusion, per-world exclusions, and MiniMessage formatting.
- Includes `/netherroofblock reload` and `/netherroofblock status` commands with tab completion.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/netherroofblock reload` | Reloads `config.yml` and restarts the check task | `op` (`netherroofblock.admin`) |
| `/netherroofblock status` | Displays active settings and session block counters | `op` (`netherroofblock.admin`) |
| `netherroofblock.admin` | Allows running `/netherroofblock` subcommands | `op` |
| `netherroofblock.bypass` | Bypasses all Nether roof building, portal, and access checks | `op` |

Aliases: `/nrb`

## Configuration

```yaml
# NetherRoofBlock configuration

# Minimum Y coordinate considered part of the Nether roof (inclusive).
# In standard Nether worlds, the bedrock ceiling is at Y=127, so Y=128 is the roof surface.
roof-y: 128

# Block placement and fluid bucket restrictions on the Nether roof.
block-place: true
block-buckets: true

# Portal and teleportation restrictions onto the Nether roof.
block-portal-create: true
block-portal-teleport: true
block-all-teleports: true

# Periodic player check for anyone who gets above the Nether roof.
check-players: true
check-interval-ticks: 20

# Action to take when a non-bypass player is detected on the Nether roof.
teleport-off-roof: true
# Valid targets: "below" (find safe spot under the bedrock ceiling, falling back to spawn) or "spawn"
teleport-target: "below"

damage-on-roof: false
damage-amount: 2.0

# Allow players in Spectator mode to pass above the roof without interference.
ignore-spectator: true

# Minimum seconds between warning messages sent to the same player.
message-cooldown-seconds: 3

# Nether world names to exclude from NetherRoofBlock restrictions.
disabled-worlds: []

# MiniMessage formatted messages. Set to "" to disable a message.
messages:
  prefix: "<dark_red>[NetherRoofBlock]</dark_red> "
  block-place: "<red>Building on the Nether roof is disabled.</red>"
  portal-blocked: "<red>Portals cannot be created or used on the Nether roof.</red>"
  teleport-blocked: "<red>Teleporting onto the Nether roof is disabled.</red>"
  recovered: "<yellow>You have been moved off the Nether roof.</yellow>"
  roof-damage: "<red>The Nether roof is restricted. Leave this area immediately.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
