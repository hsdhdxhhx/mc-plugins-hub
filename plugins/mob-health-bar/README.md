---
name: MobHealthBar
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/mob-health-bar/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/mob-health-bar/MobHealthBar-1.0.0.jar
summary: Displays temporary health bars on damaged mobs with auto-hide and per-player toggle for Paper 26.x.
---
# MobHealthBar

MobHealthBar displays a temporary segmented health bar above mobs when they take damage and hides it after a configurable delay.

## Features
- Displays formatted health bars above damaged mobs using entity custom names.
- Automatically restores original mob names or hides the bar after a timeout.
- Skips custom-named mobs and excluded entity types by configuration.
- Includes a per-player toggle command and live config reload.

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/mobhealthbar toggle` | Toggle mob health bar display | `mobhealthbar.use` |
| `/mobhealthbar reload` | Reload `config.yml` | `mobhealthbar.admin` |

## Default Configuration
```yaml
display-duration-seconds: 5
bar-length: 10
bar-filled-symbol: "|"
bar-empty-symbol: "|"
bar-format: "&f{mob} &8[{bar}&8] &c{health}/{max}"
ignore-named-mobs: true
excluded-entities:
  - armor_stand
  - ender_dragon
  - wither
messages:
  reloaded: "&aMobHealthBar configuration reloaded."
  toggled-on: "&aMob health bars enabled."
  toggled-off: "&eMob health bars disabled."
  players-only: "&cThis command can only be used by players."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /mobhealthbar <toggle|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
