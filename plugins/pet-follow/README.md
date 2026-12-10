---
name: PetFollow
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/pet-follow/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/pet-follow/PetFollow-1.0.0.jar
summary: "Teleport non-sitting tamed pets safely with their owner across teleports, worlds, and long distances."
---
# PetFollow

PetFollow automatically teleports your non-sitting tamed pets with you when you teleport, change worlds, or move beyond a configurable distance. It checks for a safe landing block near you and includes a command to summon nearby pets on demand.

## Features

- Teleports non-sitting tamed pets across teleports, world changes, and long distances
- Safe landing check avoids lava, fire, cacti, and non-solid drops
- Per-player toggle stored in persistent player data
- Manual `/petfollow call` command to summon nearby pets

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/petfollow [toggle]` | Toggle automatic pet following on or off | `petfollow.use` (`true`) |
| `/petfollow call` | Summon nearby eligible pets to your location | `petfollow.use` (`true`) |
| `/petfollow reload` | Reload `config.yml` | `petfollow.reload` (`op`) |
| `petfollow.use` | Allows automatic following and `/petfollow toggle` / `call` | `true` |
| `petfollow.reload` | Allows reloading the plugin configuration | `op` |

## Configuration

```yaml
# PetFollow Configuration

# Whether automatic pet following is enabled by default for players.
default-enabled: true

# Teleport non-sitting pets when the owner changes worlds.
cross-world: true

# Teleport pets when the owner teleports at least this many blocks within the same world.
min-teleport-distance: 12.0

# Maximum distance a non-sitting pet may fall behind before being teleported to its owner.
max-follow-distance: 28.0

# Search radius around the owner when scanning for loaded pets to follow or summon.
search-radius: 96.0

# How often (in ticks, 20 ticks = 1 second) to check if pets fell behind max-follow-distance.
check-interval-ticks: 40

# Ignore pets that are currently leashed.
ignore-leashed: true

# Whether /petfollow call also summons sitting pets.
call-includes-sitting: false

# Messages (MiniMessage format)
messages:
  enabled: "<green>PetFollow enabled. Non-sitting pets will teleport with you.</green>"
  disabled: "<red>PetFollow disabled.</red>"
  called: "<green>Summoned <count> pet(s) to your location.</green>"
  none-found: "<yellow>No eligible pets found nearby.</yellow>"
  reloaded: "<green>PetFollow configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  usage: "<gray>Usage: /petfollow <toggle|call|reload></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
