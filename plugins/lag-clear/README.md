---
name: LagClear
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/lag-clear/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/lag-clear/LagClear-1.0.0.jar
summary: Lightweight scheduled ground item cleaner for Paper 26.x with countdown warnings and configurable exclusions.
---
LagClear is a lightweight, zero-dependency Paper plugin that clears ground item entities on a configurable schedule. It broadcasts countdown warnings before each clear and supports exclusions for worlds, materials, newly dropped items, and custom-named items.

## Features

- Scheduled ground item clearing with multi-stage countdown warnings.
- Chat and ActionBar notifications using MiniMessage formatting.
- Configurable world and material exclusion lists.
- Optional protection for newly dropped items (`min-ticks-lived`) and custom-named items.
- Admin command `/lagclear <now|reload|status>` with tab completion.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/lagclear now` | Immediately clear eligible ground items | `lagclear.admin` | `op` |
| `/lagclear reload` | Reload `config.yml` and reset the timer | `lagclear.admin` | `op` |
| `/lagclear status` | Show remaining time and exclusion counts | `lagclear.admin` | `op` |

## Default Configuration

```yaml
# Interval in seconds between automatic item clears.
interval-seconds: 300

# Seconds before clearing when a countdown warning is broadcast.
countdown-seconds:
  - 60
  - 30
  - 10
  - 5
  - 4
  - 3
  - 2
  - 1

# Minimum age in ticks before a dropped item can be cleared (20 ticks = 1 second).
# Set to 0 to disable age filtering.
min-ticks-lived: 200

# Skip dropped items that have a custom entity name or item display name.
exclude-custom-named: true

# World names to exclude from automatic and manual clearing.
excluded-worlds: []

# Material names to exclude from clearing (e.g., NETHER_STAR, ELYTRA, SHULKER_BOX).
excluded-materials:
  - NETHER_STAR
  - BEACON
  - ELYTRA

# Where countdown and clear notifications are sent.
broadcast:
  chat: true
  actionbar: true

# Messages support MiniMessage formatting.
messages:
  prefix: "<gray>[<gold>LagClear</gold>]</gray> "
  warning: "<yellow>Ground items will be cleared in <red>{seconds}</red> second(s).</yellow>"
  cleared: "<green>Cleared <white>{count}</white> ground item(s).</green>"
  actionbar-warning: "<gold>Item clear in <red>{seconds}s</red></gold>"
  actionbar-cleared: "<green>Cleared {count} ground item(s)</green>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<yellow>Usage: /lagclear <now|reload|status></yellow>"
  status: "<gray>Next clear in <white>{seconds}s</white> | Excluded worlds: <white>{worlds}</white> | Excluded materials: <white>{materials}</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
