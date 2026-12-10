---
name: ContainerLock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/container-lock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/container-lock/ContainerLock-1.0.0.jar
summary: "Lock chests, barrels, and other containers using PersistentDataContainer with trust support."
---
# ContainerLock

ContainerLock lets players lock chests, barrels, furnaces, shulker boxes, and other containers using block PersistentDataContainer storage. Supports double chests, trusted players, explosion protection, and hopper extraction prevention.

## Features
- Stores lock ownership and trusted player UUIDs directly in the block's PersistentDataContainer.
- Synchronizes locks across both halves of a double chest.
- Blocks unauthorized opening, breaking, explosions, and hopper item extraction.
- Includes `/lock` and `/unlock` shortcut commands alongside `/containerlock`.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/lock` | Lock the targeted container | `containerlock.use` | `true` |
| `/unlock` | Unlock the targeted container | `containerlock.use` | `true` |
| `/containerlock trust <player>` | Allow a player to access your locked container | `containerlock.use` | `true` |
| `/containerlock untrust <player>` | Remove a trusted player | `containerlock.use` | `true` |
| `/containerlock info` | View lock owner and trusted players | `containerlock.use` | `true` |
| `/containerlock reload` | Reload `config.yml` | `containerlock.admin` | `op` |
| — | Bypass all container locks | `containerlock.bypass` | `op` |

## Configuration
```yaml
# ContainerLock configuration
allow-hoppers: false
protect-explosions: true

messages:
  locked: "<green>Container locked.</green>"
  unlocked: "<yellow>Container unlocked.</yellow>"
  already-locked: "<red>This container is already locked.</red>"
  not-locked: "<red>This container is not locked.</red>"
  not-owner: "<red>Only the owner can manage this lock.</red>"
  denied: "<red>This container is locked by <white>{owner}</white>.</red>"
  not-container: "<red>Look at a container within 5 blocks.</red>"
  trusted: "<green>Added <white>{player}</white> to trusted users.</green>"
  untrusted: "<yellow>Removed <white>{player}</white> from trusted users.</yellow>"
  player-not-found: "<red>Player not found.</red>"
  info: "<gray>Owner: <white>{owner}</white> | Trusted: <white>{trusted}</white></gray>"
  reloaded: "<green>ContainerLock configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
