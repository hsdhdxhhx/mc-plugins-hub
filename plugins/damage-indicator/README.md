---
name: DamageIndicator
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/damage-indicator/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/damage-indicator/DamageIndicator-1.0.0.jar
summary: Floating damage and healing numbers rendered with Paper TextDisplay entities.
---
DamageIndicator displays floating damage and healing numbers above entities using Paper `TextDisplay` entities. It supports configurable decimal precision, damage color thresholds, entity filters, and per-player visibility toggles.

- Renders floating damage and healing numbers with `TextDisplay` entities and upward float animation.
- Supports configurable decimal precision, MiniMessage formatting, and damage-based color thresholds.
- Includes entity filters for players only, mobs, and excluding armor stands.
- Cleans up all active `TextDisplay` entities automatically after expiration and on plugin disable.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/damageindicator toggle` (`/di toggle`) | Toggle personal damage indicator visibility | `damageindicator.use` | `true` |
| `/damageindicator reload` (`/di reload`) | Reload `config.yml` | `damageindicator.reload` | `op` |
| — | Grants all DamageIndicator permissions | `damageindicator.admin` | `op` |

## Configuration

```yaml
# DamageIndicator Configuration

# Enable or disable indicators globally
enabled: true

# Number of decimal places to display (e.g., 1 -> 4.5, 0 -> 5)
decimal-places: 1

# Minimum damage or healing amount required to spawn an indicator
minimum-amount: 0.1

# Animation and display settings
display:
  duration-ticks: 24
  float-height: 0.85
  horizontal-offset: 0.35
  vertical-offset: 0.2
  scale: 1.0
  see-through: false
  shadowed: true
  background-alpha: 0
  view-range: 1.0

# Entity filtering
filters:
  players-only: false
  include-players: true
  include-mobs: true
  exclude-armor-stands: true

# Healing indicator settings
healing:
  enabled: true
  format: "<#55FF55>+{amount}</#55FF55>"

# Damage indicator formats and thresholds
# Thresholds are evaluated from highest to lowest
damage:
  default-format: "<#FF5555>-{amount}</#FF5555>"
  thresholds:
    high:
      min-damage: 10.0
      format: "<#AA0000><bold>-{amount}</bold></#AA0000>"
    medium:
      min-damage: 5.0
      format: "<#FF5555>-{amount}</#FF5555>"
    low:
      min-damage: 0.0
      format: "<#FFAA00>-{amount}</#FFAA00>"

messages:
  prefix: "<#AAAAAA>[<#FF5555>DamageIndicator</#FF5555>]</#AAAAAA> "
  toggle-on: "<#55FF55>Damage indicators enabled.</#55FF55>"
  toggle-off: "<#FF5555>Damage indicators disabled.</#FF5555>"
  reloaded: "<#55FF55>Configuration reloaded.</#55FF55>"
  no-permission: "<#FF5555>You do not have permission to use this command.</#FF5555>"
  players-only: "<#FF5555>This subcommand can only be used by a player.</#FF5555>"
  usage: "<#AAAAAA>Usage: /damageindicator <toggle|reload></#AAAAAA>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
