---
name: DurabilityShow
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/durability-show/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/durability-show/DurabilityShow-1.0.0.jar
summary: Displays held item durability with color grading in the actionbar and per-player toggle support.
---
Displays the remaining durability of your held tool or armor in the actionbar with configurable color grading. Each player can toggle the display on or off at any time.

## Features

- Actionbar display for main-hand and optional off-hand damageable items
- Four-tier color grading based on remaining durability percentage
- Per-player toggle preference saved across server restarts
- Configurable MiniMessage format, refresh interval, and thresholds

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/durabilityshow` | Toggle durability display | `durabilityshow.use` | `true` |
| `/durabilityshow toggle` | Toggle durability display | `durabilityshow.use` | `true` |
| `/durabilityshow status` | Check current display state | `durabilityshow.use` | `true` |
| `/durabilityshow reload` | Reload `config.yml` | `durabilityshow.admin` | `op` |

## Default Configuration

```yaml
default-enabled: true
update-interval-ticks: 10
check-offhand: true
show-on-full: true

format: "<gray><item> <dark_gray>| <color><remaining>/<max> (<percent>%)"

thresholds:
  high: 60
  medium: 30
  low: 15

colors:
  high: "<green>"
  medium: "<yellow>"
  low: "<gold>"
  critical: "<red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
