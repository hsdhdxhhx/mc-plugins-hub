---
name: HorseStats
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/horse-stats/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/horse-stats/HorseStats-1.0.0.jar
summary: "Inspect mount speed, jump height, and max health in ActionBar or chat by sneak-right-clicking or mounting."
---
# HorseStats

HorseStats displays a mount's speed in blocks per second, jump height in blocks, and max health in HP and hearts when a player sneak-right-clicks or mounts any horse-type mob.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Features

- Reads `Attribute.MOVEMENT_SPEED`, `Attribute.JUMP_STRENGTH`, and `Attribute.MAX_HEALTH` for all `AbstractHorse` mounts
- Supports sneak-right-click inspection and optional automatic display on mount
- Configurable ActionBar or chat output using MiniMessage formatting
- Per-player toggle stored in persistent player data

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/horsestats [toggle]` | Toggle mount stat display on or off | `horsestats.use` (`true`) |
| `/horsestats reload` | Reload `config.yml` | `horsestats.reload` (`op`) |
| `horsestats.use` | Allows inspecting mount stats and toggling display | `true` |
| `horsestats.reload` | Allows reloading the plugin configuration | `op` |

## Configuration

```yaml
# HorseStats Configuration

# Whether stat display is enabled by default for players.
default-enabled: true

# Require sneaking when right-clicking a mount to inspect its stats.
require-sneak: true

# Cancel the normal interaction (mounting/opening inventory) when inspecting while sneaking.
cancel-interact-on-sneak-inspect: true

# Also display stats automatically when a player mounts an AbstractHorse.
show-on-mount: false

# Where to display stats: "actionbar" or "chat".
display-mode: "actionbar"

# Number of decimal places for speed, jump height, and hearts.
decimal-places: 2

# MiniMessage templates. Placeholders: <name>, <speed>, <jump>, <health>, <hearts>
messages:
  stats-format: "<gold><name></gold> <dark_gray>|</dark_gray> <aqua>Speed:</aqua> <white><speed> b/s</white> <dark_gray>|</dark_gray> <green>Jump:</green> <white><jump> m</white> <dark_gray>|</dark_gray> <red>Health:</red> <white><health> HP (<hearts> hearts)</white>"
  toggled-on: "<green>HorseStats display enabled.</green>"
  toggled-off: "<yellow>HorseStats display disabled.</yellow>"
  reloaded: "<green>HorseStats configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use that command.</red>"
  players-only: "<red>Only players can toggle HorseStats display.</red>"
  usage: "<gray>Usage: /horsestats <toggle|reload></gray>"
```

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
