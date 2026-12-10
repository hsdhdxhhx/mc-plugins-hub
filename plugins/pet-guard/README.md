---
name: PetGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/pet-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/pet-guard/PetGuard-1.0.0.jar
summary: "Prevent players from accidentally damaging their own tamed pets with melee, projectiles, or area damage."
---
# PetGuard

PetGuard prevents players from accidentally damaging their own tamed pets. Protection applies to melee hits, projectiles, sweeping attacks, and splash or lingering area damage.

## Features

- Blocks melee, projectile, sweeping, and area damage from an owner to their tamed pets
- Per-player toggle stored in persistent player data
- Configurable actionbar or chat notification with cooldown
- Lightweight and zero-dependency for Paper 26.x

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/petguard [toggle]` | Toggle personal pet protection on or off | `petguard.use` (`true`) |
| `/petguard reload` | Reload `config.yml` | `petguard.reload` (`op`) |
| `petguard.use` | Allows using `/petguard toggle` and enabling protection | `true` |
| `petguard.bypass` | Allows bypassing protection to damage your own pets | `false` |
| `petguard.reload` | Allows reloading the plugin configuration | `op` |

## Configuration

```yaml
# PetGuard Configuration

# Whether pet protection is enabled by default for players who have not toggled it.
default-enabled: true

# Protection types
protect-melee: true
protect-projectiles: true
protect-area-damage: true

# Notification mode when an attack on your own pet is blocked:
# Options: actionbar, chat, none
notify-mode: actionbar

# Minimum interval in milliseconds between block notifications per player.
notify-cooldown-ms: 1500

# Messages (MiniMessage format)
messages:
  blocked: "<yellow>Pet protection blocked damage to your pet.</yellow>"
  enabled: "<green>PetGuard protection enabled.</green>"
  disabled: "<red>PetGuard protection disabled.</red>"
  reloaded: "<green>PetGuard configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  usage: "<gray>Usage: /petguard <toggle|reload></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
