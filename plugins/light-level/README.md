---
name: LightLevel
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/light-level/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/light-level/LightLevel-1.0.0.jar
summary: "Real-time Actionbar display of block light, sky light, and mob spawn risk for Paper 26.x."
---
LightLevel displays real-time block light and sky light levels on the player Actionbar along with hostile mob spawn risk. It supports both feet-level and crosshair-target block inspection with zero external dependencies.

## Features

- Live Actionbar readout separating block light (`0-15`) and sky light (`0-15`).
- Mob spawn risk indicator (`Safe`, `Spawnable (Night)`, `Spawnable (Always)`) following modern Minecraft spawning rules.
- Two inspection modes: `feet` (block at player feet) and `target` (block above crosshair target).
- Configurable MiniMessage formatting, update interval, raycast distance, and default join state.
- Permission checks, tab completion, and live configuration reload via `/lightlevel reload`.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/lightlevel` | Toggle the Actionbar light level display | `lightlevel.use` | `true` |
| `/lightlevel toggle` | Toggle the Actionbar light level display | `lightlevel.use` | `true` |
| `/lightlevel mode <feet\|target>` | Switch between feet and target inspection | `lightlevel.use` | `true` |
| `/lightlevel reload` | Reload `config.yml` | `lightlevel.admin` | `op` |

Alias: `/ll`

## Default Configuration

```yaml
update-interval-ticks: 5
default-enabled: false
default-mode: "feet"
max-target-distance: 16
actionbar-format: "<gray>[<mode>]</gray> <gold>Block: <block></gold> <gray>|</gray> <aqua>Sky: <sky></aqua> <gray>|</gray> <risk>"
actionbar-no-target: "<gray>[Target]</gray> <dark_gray>No block in range</dark_gray>"
risk-labels:
  safe: "<green>Safe</green>"
  night-only: "<yellow>Spawnable (Night)</yellow>"
  always: "<red>Spawnable (Always)</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
