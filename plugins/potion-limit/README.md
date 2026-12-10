---
name: PotionLimit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/potion-limit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/potion-limit/PotionLimit-1.0.0.jar
summary: Restricts or caps maximum potion effect levels per effect type for Paper 26.x.
---
# PotionLimit

PotionLimit restricts or caps maximum potion effect levels per effect type on Paper 26.x servers. It intercepts potion consumption, splash and lingering potions, and general effect applications using Paper's `MOB_EFFECT` registry.

## Features

- Cap any potion effect to a maximum level (for example, `strength: 1` or `speed: 2`)
- Block specific potion effects completely by setting their limit to `0`
- Uses Paper's `RegistryAccess` and snake_case mob effect keys
- Optional player notifications and configurable `players-only` enforcement
- Reload configuration and inspect active limits in-game with `/potionlimit`

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/potionlimit reload` | Reload `config.yml` from disk | `potionlimit.admin` (`op`) |
| `/potionlimit list` | List all configured potion effect limits | `potionlimit.admin` (`op`) |
| `potionlimit.admin` | Access `/potionlimit` subcommands | `op` |
| `potionlimit.bypass` | Bypass all configured potion effect limits | `false` |

## Configuration

```yaml
# Whether limits apply only to players (true) or to all living entities (false).
players-only: true

# Whether to send a chat message to players when an effect is capped or blocked.
notify-player: true

# Maximum allowed potion level per effect (snake_case mob effect keys).
# Use 1 for Level I, 2 for Level II, etc., or 0 to block the effect completely.
limits:
  strength: 1
  speed: 2
  instant_damage: 1

messages:
  prefix: "&8[&6PotionLimit&8] &r"
  effect-capped: "&eYour &f{effect} &eeffect was capped at level &f{limit}&e."
  effect-blocked: "&cThe &f{effect} &ceffect is disabled on this server."
  reloaded: "&aConfiguration reloaded."
  no-permission: "&cYou do not have permission to use this command."
  usage: "&eUsage: /potionlimit <reload|list>"
  list-header: "&6Configured potion limits:"
  list-entry: "&7- &f{effect}&7: &e{limit}"
  list-empty: "&7No potion limits configured."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
