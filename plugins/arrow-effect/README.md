---
name: ArrowEffect
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/arrow-effect/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/arrow-effect/ArrowEffect-1.0.0.jar
summary: Custom particle trails and impact bursts for fired arrows with persistent player selections.
---
# ArrowEffect

A lightweight arrow particle plugin for Paper 26.x servers. Fired arrows leave configurable particle trails in flight and emit a particle burst on impact.

## Features
- Eight particle presets: `flame`, `crit`, `heart`, `snowflake`, `end_rod`, `portal`, `spark`, and `soul_flame`
- Flight particle trail and optional impact burst
- Persistent per-player selection saved in `players.yml`
- Tab-completed command interface

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/arroweffect set <effect>` | Select an arrow particle effect | `arroweffect.use` |
| `/arroweffect off` | Disable your active arrow effect | `arroweffect.use` |
| `/arroweffect list` | List available arrow effects | `arroweffect.use` |
| `/arroweffect reload` | Reload `config.yml` | `arroweffect.admin` |

## Configuration

```yaml
arrow:
  trail-count: 2
  impact-burst: true
  impact-count: 10

messages:
  prefix: "&a[ArrowEffect] &r"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
