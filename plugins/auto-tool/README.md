---
name: AutoTool
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/auto-tool/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/auto-tool/AutoTool-1.0.0.jar
summary: "Automatically switches to the best hotbar tool when mining blocks, with per-player toggles and enchantment awareness."
---
AutoTool switches your active hotbar slot to the most effective tool when you start mining a block. It respects enchantments, durability limits, and per-player preferences without extra dependencies.

## Features
- Switches to the best matching hotbar tool on block left-click based on Paper block tags and destroy speed.
- Respects Silk Touch, Fortune, and configurable minimum remaining durability thresholds.
- Ignores players in Creative mode by default.
- Stores per-player toggle states persistently across restarts.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/autotool` | Toggle AutoTool for yourself | `autotool.use` | `true` |
| `/autotool toggle` | Toggle AutoTool for yourself | `autotool.use` | `true` |
| `/autotool on` | Enable AutoTool for yourself | `autotool.use` | `true` |
| `/autotool off` | Disable AutoTool for yourself | `autotool.use` | `true` |
| `/autotool reload` | Reload `config.yml` | `autotool.reload` | `op` |

## Configuration

```yaml
# Default AutoTool state for players who have not toggled it yet.
default-enabled: true

# Skip tool switching when the player is in Creative mode.
ignore-creative: true

# Only switch if the currently held item is not already a valid tool for the block.
only-when-holding-non-tool: false

# Prioritize tools enchanted with Silk Touch when applicable.
respect-silk-touch: true

# Prioritize tools enchanted with Fortune when applicable.
respect-fortune: true

# Prefer Silk Touch over Fortune if both are available in the hotbar.
prefer-silk-touch-over-fortune: false

# Prefer tools with higher remaining durability when speed and enchantments tie.
prefer-high-durability: true

# Skip tools with remaining durability at or below this value (0 to disable).
min-durability-remaining: 2

messages:
  prefix: "<gray>[<gold>AutoTool</gold>]</gray> "
  enabled: "<green>AutoTool enabled.</green>"
  disabled: "<red>AutoTool disabled.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can toggle AutoTool.</red>"
  usage: "<yellow>Usage: /autotool [toggle|on|off|reload]</yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
