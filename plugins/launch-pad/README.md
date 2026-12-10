---
name: LaunchPad
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/launch-pad/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/launch-pad/LaunchPad-1.0.0.jar
summary: "Directional launch pads with configurable power, vertical boost, and fall-damage immunity."
---
# LaunchPad

A lightweight directional launch pad plugin for Paper 26.x servers. Players stepping on registered pad locations are launched along a fixed yaw or their facing direction with temporary fall-damage protection.

## Features
- Per-location launch pads saved persistently in `pads.yml`
- Configurable horizontal power, vertical boost, and direction mode
- Rocket sound and cloud particle effects on launch
- Configurable cooldown and temporary fall-damage immunity

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/launchpad create [power] [vertical]` | Create a launch pad at your feet | `launchpad.admin` |
| `/launchpad remove` | Remove the launch pad at your feet | `launchpad.admin` |
| `/launchpad list` | List all registered launch pads | `launchpad.admin` |
| `/launchpad reload` | Reload `config.yml` and `pads.yml` | `launchpad.admin` |

## Configuration

```yaml
launchpad:
  default-power: 1.8
  default-vertical: 0.9
  use-player-direction: false
  cooldown-ms: 500
  fall-immunity-ms: 5000

messages:
  prefix: "&6[LaunchPad] &r"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
