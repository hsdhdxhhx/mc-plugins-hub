---
name: GriefAlert
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/grief-alert/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/grief-alert/GriefAlert-1.0.0.jar
summary: "Alerts staff when players rapidly break blocks or place hazardous materials like TNT, fire, or lava."
---
# GriefAlert

GriefAlert notifies staff when players break large numbers of blocks in a short window or place TNT, fire, or lava.

## Features
- Sliding time-window monitor for rapid block destruction
- Optional `Tag.LOGS` and `Tag.LEAVES` exclusion for normal tree harvesting
- Instant staff alerts for TNT, fire, and lava bucket placement
- Per-staff alert mute toggle and configurable cooldown

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/griefalert alerts` | Toggle staff alert notifications | `griefalert.notify` | OP |
| `/griefalert status` | View current alert thresholds | `griefalert.admin` | OP |
| `/griefalert reload` | Reload `config.yml` | `griefalert.reload` | OP |

## Default Configuration

```yaml
# GriefAlert configuration
window-seconds: 15
break-threshold: 40
alert-cooldown-seconds: 20
ignore-logs-and-leaves: true
alert-on-tnt-place: true
alert-on-lava-bucket: true
alert-on-fire-place: true

messages:
  prefix: "&8[&cGriefAlert&8] &r"
  rapid-break: "&f{player} &7broke &c{count} &7blocks in {window}s at &f{world} {x},{y},{z}&7."
  hazard-place: "&f{player} &7placed &c{item} &7at &f{world} {x},{y},{z}&7."
  alerts-on: "&aStaff alerts enabled."
  alerts-off: "&7Staff alerts muted."
  status: "&7Monitoring window: &f{window}s&7, break threshold: &f{threshold}&7, muted staff: &f{muted}&7."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can toggle personal alerts."
  reloaded: "&aGriefAlert configuration reloaded."
  usage: "&7Usage: /griefalert <alerts|status|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
