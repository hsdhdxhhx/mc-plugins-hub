---
name: VillagerLock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/villager-lock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/villager-lock/VillagerLock-1.0.0.jar
summary: Lock villagers to your account so other players cannot trade with or harm them.
---
# VillagerLock

VillagerLock allows players to lock villagers to their account so other players cannot trade with or harm them.

## Features

- Stores villager ownership and lock state in `PersistentDataContainer`.
- Blocks trading and direct or projectile/area damage from other players on locked villagers.
- Lock or unlock villagers by sneak-right-clicking or via `/villagerlock`.
- Configurable per-player lock limit (`-1` for unlimited) and admin bypass permission.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/villagerlock lock` | Lock the villager you are looking at | `villagerlock.use` | `true` |
| `/villagerlock unlock` | Unlock the villager you are looking at | `villagerlock.use` | `true` |
| `/villagerlock info` | Check lock status and owner of a villager | `villagerlock.use` | `true` |
| `/villagerlock reload` | Reload `config.yml` | `villagerlock.reload` | `op` |
| — | Bypass locks for trading, damage, and unlocking | `villagerlock.bypass` | `op` |

Alias: `/vlock`

## Configuration

```yaml
sneak-right-click-toggle: true
max-locks: 10

messages:
  locked: "&aVillager locked."
  unlocked: "&eVillager unlocked."
  already-locked-self: "&eThis villager is already locked by you."
  already-unlocked: "&eThis villager is not locked."
  locked-by-other: "&cThis villager is locked by {owner}."
  cannot-trade: "&cThis villager is locked by {owner}."
  cannot-harm: "&cYou cannot harm a villager locked by {owner}."
  max-locks-reached: "&cYou have reached the maximum of {max} locked villagers."
  no-villager-target: "&cLook at a villager within 5 blocks to use this command."
  info-locked: "&eVillager status: &aLocked &7(Owner: &f{owner}&7)"
  info-unlocked: "&eVillager status: &7Unlocked"
  reloaded: "&aVillagerLock configuration reloaded."
  no-permission: "&cYou do not have permission to use that command."
  player-only: "&cThis command can only be used by a player."
  usage: "&eUsage: /villagerlock <lock|unlock|info|reload>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
