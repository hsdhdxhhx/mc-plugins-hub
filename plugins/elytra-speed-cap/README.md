---
name: ElytraSpeedCap
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/elytra-speed-cap/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/elytra-speed-cap/ElytraSpeedCap-1.0.0.jar
summary: Enforce configurable elytra flight speed caps with TPS scaling and firework boost restrictions for Paper 26.x.
---
# ElytraSpeedCap

ElytraSpeedCap enforces a configurable speed limit on elytra flight to reduce chunk loading spikes on Paper servers. It supports horizontal or 3D velocity clamping, optional TPS-based speed scaling, and firework boost restrictions.

## Features

- Configurable maximum gliding speed in blocks per second with `HORIZONTAL` or `3D` clamping modes.
- Optional dynamic speed reduction when server TPS drops below a configurable threshold.
- Optional firework rocket boost blocking or per-player cooldown while gliding.
- Configurable action-bar or chat notifications using MiniMessage formatting.
- Permission-based bypass and in-game reload/status commands.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/elytraspeedcap reload` (`/esc reload`) | Reloads `config.yml` from disk | `op` (`elytraspeedcap.reload`) |
| `/elytraspeedcap status` (`/esc status`) | Displays current cap, TPS, and restriction settings | `op` (`elytraspeedcap.admin`) |
| `elytraspeedcap.admin` | Grants access to all plugin commands | `op` |
| `elytraspeedcap.reload` | Grants access to `/elytraspeedcap reload` | `op` |
| `elytraspeedcap.bypass` | Bypasses elytra speed caps and firework restrictions | `false` |

## Default Configuration

```yaml
# ElytraSpeedCap configuration

enabled: true
mode: HORIZONTAL
max-speed-bps: 30.0

tps-scaling:
  enabled: true
  tps-threshold: 18.0
  min-tps: 12.0
  min-scale-factor: 0.5

firework-boost:
  enabled: false
  block-completely: false
  cooldown-seconds: 3.0
  blocked-message: "<red>Firework boosting while gliding is disabled.</red>"
  cooldown-message: "<yellow>Firework boost on cooldown (<white>{remaining}s</white> remaining).</yellow>"

warning:
  type: ACTION_BAR
  cooldown-seconds: 2.0
  message: "<yellow>Elytra speed capped at <white>{speed}</white> bps (TPS: <white>{tps}</white>)</yellow>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
