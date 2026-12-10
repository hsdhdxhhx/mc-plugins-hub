---
name: TrailEffect
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/trail-effect/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/trail-effect/TrailEffect-1.0.0.jar
summary: Lightweight movement particle trails with persistent player selections and interval throttling.
---
# TrailEffect

A lightweight player movement particle trail plugin for Paper 26.x servers. Players choose from built-in particle presets that spawn as they move, with selections persisted across restarts.

## Features
- Eight particle presets: `flame`, `heart`, `snowflake`, `cloud`, `note`, `end_rod`, `portal`, and `spark`
- Persistent per-player trail selection saved in `players.yml`
- Configurable particle count and spawn interval throttling
- Tab-completed command interface

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/traileffect set <effect>` | Select a movement particle trail | `traileffect.use` |
| `/traileffect off` | Disable your active trail | `traileffect.use` |
| `/traileffect list` | List available trail presets | `traileffect.use` |
| `/traileffect reload` | Reload `config.yml` | `traileffect.admin` |

## Configuration

```yaml
trail:
  interval-ms: 80
  count: 2

messages:
  prefix: "&d[TrailEffect] &r"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
