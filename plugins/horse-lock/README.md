---
name: HorseLock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/horse-lock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/horse-lock/HorseLock-1.0.0.jar
summary: "Lock tamed mounts via PersistentDataContainer so other players cannot ride, open, leash, or damage them."
---
# HorseLock

HorseLock lets players lock and unlock their tamed mounts using persistent entity data, preventing other players from riding, opening inventories, leashing, or damaging locked mounts.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Features

- Stores owner UUID and lock state directly on each `AbstractHorse` via `PersistentDataContainer`
- Blocks unauthorized mounting, inventory access, leashing, and player damage (including projectiles)
- Optional automatic locking when a mount is tamed
- Supports targeting a mount while riding or looking at it

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/horselock lock` | Lock the targeted or ridden tamed mount | `horselock.use` (`true`) |
| `/horselock unlock` | Unlock the targeted or ridden tamed mount | `horselock.use` (`true`) |
| `/horselock info` | Show the owner and lock status of a mount | `horselock.use` (`true`) |
| `/horselock reload` | Reload `config.yml` | `horselock.reload` (`op`) |
| `horselock.use` | Allows locking, unlocking, and viewing info on owned mounts | `true` |
| `horselock.bypass` | Allows accessing and managing any locked mount | `op` |
| `horselock.reload` | Allows reloading the plugin configuration | `op` |

## Configuration

```yaml
# HorseLock Configuration

# Automatically lock mounts when a player tames them.
auto-lock-on-tame: true

# Maximum distance (in blocks) to target a mount when not riding it.
target-range: 6

# Prevent other players from damaging locked mounts (including projectiles).
protect-damage: true

# Prevent other players from leashing locked mounts.
protect-leash: true

# Prevent other players from opening the inventory of locked mounts.
protect-inventory: true

# MiniMessage templates. Placeholders: <owner>, <state>, <name>
messages:
  locked: "<green>Locked <name>.</green>"
  unlocked: "<yellow>Unlocked <name>.</yellow>"
  already-locked: "<gray><name> is already locked.</gray>"
  already-unlocked: "<gray><name> is already unlocked.</gray>"
  auto-locked: "<green>Tamed <name> and automatically locked it.</green>"
  mount-is-locked: "<red>This mount is locked by <owner>.</red>"
  info-format: "<gold><name></gold> <dark_gray>|</dark_gray> <aqua>Owner:</aqua> <white><owner></white> <dark_gray>|</dark_gray> <aqua>Status:</aqua> <white><state></white>"
  no-target: "<red>Ride or look directly at a tamed mount within range.</red>"
  not-tamed: "<red>That mount must be tamed before it can be locked.</red>"
  not-owner: "<red>You do not own this mount.</red>"
  reloaded: "<green>HorseLock configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use that command.</red>"
  players-only: "<red>Only players can use mount lock commands.</red>"
  usage: "<gray>Usage: /horselock <lock|unlock|info|reload></gray>"
```

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
