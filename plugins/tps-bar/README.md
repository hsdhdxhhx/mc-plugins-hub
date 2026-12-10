---
name: TpsBar
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/tps-bar/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/tps-bar/TpsBar-1.0.0.jar
summary: "Lightweight zero-dependency Paper plugin that displays real-time TPS, MSPT, and JVM memory in a BossBar."
---
TpsBar is a zero-dependency Paper plugin that displays real-time server TPS, MSPT, and JVM memory usage in an Adventure BossBar. Each player can toggle the bar individually, or receive it automatically on join when granted permission.

## Features

- Live TPS, MSPT, and JVM memory usage (MB and percentage) updated on a configurable tick interval
- Automatic green, yellow, and red BossBar color transitions based on TPS thresholds
- Per-player toggle command with tab completion and optional auto-enable on join
- Customizable MiniMessage format and BossBar overlay style

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/tpsbar [toggle]` | Toggle your TPS BossBar (`tpsbar.use`) | `op` |
| `/tpsbar reload` | Reload `config.yml` (`tpsbar.admin`) | `op` |
| `tpsbar.auto` | Automatically show the TPS BossBar on join | `op` |

## Default `config.yml`

```yaml
# Update interval in server ticks (20 ticks = 1 second).
update-interval-ticks: 20

# Automatically show the TPS BossBar on join for players with the tpsbar.auto permission.
auto-enable-on-join: true

# BossBar overlay style: PROGRESS, NOTCHED_6, NOTCHED_10, NOTCHED_12, NOTCHED_20
overlay: PROGRESS

# TPS thresholds for automatic BossBar color switching (Green / Yellow / Red).
thresholds:
  good-tps: 18.0
  warn-tps: 15.0

# BossBar text format (MiniMessage).
# Placeholders: %tps%, %mspt%, %mem_used%, %mem_max%, %mem_percent%
# Color tags: <tps_color> ... </tps_color>
format: "<gray>TPS: <tps_color>%tps%</tps_color>  |  MSPT: <white>%mspt% ms</white>  |  MEM: <white>%mem_used%/%mem_max% MB (%mem_percent%%)</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
