---
name: DayLength
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/day-length/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/day-length/DayLength-1.0.0.jar
summary: Customize day and night duration independently per world by smoothly scaling world time ticks.
---
# DayLength

Customize day and night duration independently per world on Paper 26.x servers. DayLength smoothly scales world time ticks using fractional tick accumulation while disabling vanilla `advance_time` progression only on configured worlds.

## Features

- Independent day (`0-11999`) and night (`12000-23999`) duration in minutes per world
- Smooth fractional tick scaling that preserves world day count and lunar phases
- Uses Paper 26.x `GameRules.ADVANCE_TIME` and restores vanilla progression on reset or disable
- In-game commands with tab completion and hot config reloading

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/daylength status [world]` | Show configured durations and current phase | `daylength.status` |
| `/daylength set <world> <day-minutes> <night-minutes>` | Set custom day and night lengths in minutes | `daylength.set` |
| `/daylength reset <world>` | Restore vanilla daylight progression for a world | `daylength.reset` |
| `/daylength reload` | Reload `config.yml` from disk | `daylength.reload` |

Grant `daylength.admin` (default: `op`) to include all subcommand permissions.

## Configuration

```yaml
# DayLength configuration
# Vanilla Minecraft uses 10.0 minutes for day (0-11999) and 10.0 minutes for night (12000-23999).
# Add worlds below to override their day and night lengths in minutes.

worlds:
  # world:
  #   day-minutes: 20.0
  #   night-minutes: 5.0
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
