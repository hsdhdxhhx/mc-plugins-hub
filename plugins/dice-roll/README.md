---
name: DiceRoll
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/dice-roll/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/dice-roll/DiceRoll-1.0.0.jar
summary: "Roll single or multiple dice in chat with configurable limits, broadcast radius, and cooldowns."
---
# DiceRoll

DiceRoll is a Paper plugin for rolling single or multiple dice in chat. It supports configurable dice limits, broadcast radius, per-player cooldowns, and custom message formatting.

## Features
- Single die rolling (`/roll [sides]`, defaults to 6 sides) and multi-dice notation (`/roll NdM`, such as `/roll 2d6`)
- Configurable maximum dice count and maximum sides per die
- Configurable broadcast radius in blocks (`0` for global broadcast)
- Per-player roll cooldowns and live configuration reloading via `/diceroll reload`

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/roll [sides\|NdM]` | Roll one or more dice | `diceroll.use` | `true` |
| `/diceroll reload` | Reload `config.yml` | `diceroll.reload` | `op` |

## Configuration

```yaml
# Default sides when running /roll without arguments
default-sides: 6

# Maximum number of dice allowed in NdM notation
max-dice-count: 20

# Maximum number of sides per die
max-sides: 1000

# Broadcast radius in blocks (0 = global broadcast to all online players)
broadcast-radius: 0

# Cooldown between rolls in seconds (0 = disabled)
cooldown-seconds: 3

# Messages (supports legacy '&' color codes)
messages:
  single-roll: "&7[&6DiceRoll&7] &e{player} &frolled &a{result} &7(d{sides})."
  multi-roll: "&7[&6DiceRoll&7] &e{player} &frolled &a{total} &7({dice}d{sides}: {rolls})."
  invalid-format: "&cInvalid dice format. Use /roll [sides] or /roll [dice]d[sides]."
  invalid-dice-count: "&cDice count must be between 1 and {max_dice}."
  invalid-sides: "&cSides must be between 2 and {max_sides}."
  cooldown: "&cPlease wait {remaining}s before rolling again."
  no-permission: "&cYou do not have permission to use this command."
  reloaded: "&aDiceRoll configuration reloaded."
  usage-admin: "&cUsage: /diceroll reload"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
