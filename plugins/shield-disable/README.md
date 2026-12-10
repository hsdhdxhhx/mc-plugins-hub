---
name: ShieldDisable
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/shield-disable/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/shield-disable/ShieldDisable-1.0.0.jar
summary: Configurable shield disable cooldown duration on axe and weapon hits for Paper 26.x.
---
# ShieldDisable

ShieldDisable lets server administrators configure how long a player's shield is disabled when hit while blocking. It supports axe hits, custom item triggers, optional chat notifications, and shield break sound effects.

## Features

- Configurable shield cooldown duration in ticks (`disable-ticks`).
- Supports all axes (`Tag.ITEMS_AXES`) and optional custom `extra-items`, or any hit when `require-axe` is `false`.
- Optional chat notifications for both attacker and defender, plus shield break sound playback.
- In-game `/shielddisable set <ticks>` and `/shielddisable reload` commands with tab completion.
- Bypass permission (`shielddisable.bypass`) to exempt specific players from shield disabling.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/shielddisable reload` | Reload `config.yml` from disk | `shielddisable.admin` (`op`) |
| `/shielddisable set <ticks>` | Update and save `disable-ticks` | `shielddisable.admin` (`op`) |
| `shielddisable.admin` | Access `/shielddisable` commands | `op` |
| `shielddisable.bypass` | Prevent the player's shield from being disabled | `false` |

## Configuration

```yaml
# Duration in ticks (20 ticks = 1 second) to disable a blocking player's shield.
disable-ticks: 100

# When true, only axes (Tag.ITEMS_AXES) or items listed in extra-items disable shields.
# When false, any melee hit against a blocking player disables their shield.
require-axe: true

# Additional item material names (e.g., NETHERITE_SWORD, MACE) that can disable shields.
extra-items: []

# Send chat notifications when a shield is disabled.
notify-attacker: true
notify-defender: true

# Play the shield break sound when a shield is disabled.
play-sound: true

messages:
  prefix: "&8[&6ShieldDisable&8] "
  attacker-disabled: "&aDisabled &e{player}&a's shield for &e{seconds}s &7({ticks} ticks)&a."
  defender-disabled: "&cYour shield was disabled by &e{attacker} &cfor &e{seconds}s &7({ticks} ticks)&c."
  reload: "&aConfiguration reloaded."
  set-ticks: "&aShield disable duration set to &e{ticks} &aticks (&e{seconds}s&a)."
  invalid-ticks: "&cPlease enter a valid non-negative integer for ticks."
  no-permission: "&cYou do not have permission to use this command."
  usage: "&cUsage: /shielddisable <reload|set <ticks>>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
