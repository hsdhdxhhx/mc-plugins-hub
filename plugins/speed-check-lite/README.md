---
name: SpeedCheckLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/speed-check-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/speed-check-lite/SpeedCheckLite-1.0.0.jar
summary: "Lightweight horizontal speed check that accounts for potions, ice, and teleports while alerting staff."
---
# SpeedCheckLite

SpeedCheckLite monitors horizontal player movement speed and notifies staff on sustained threshold violations.

## Features
- Consecutive-tick horizontal speed check to reduce single-tick false positives
- Accounts for Speed, Dolphin's Grace, ice blocks, teleports, and knockback velocity
- Optional setback and configurable alert cooldown
- Staff alert toggle and per-player violation lookup

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/speedchecklite alerts` | Toggle staff alert notifications | `speedchecklite.notify` | OP |
| `/speedchecklite violations <player>` | View recorded violations for a player | `speedchecklite.admin` | OP |
| `/speedchecklite reload` | Reload `config.yml` | `speedchecklite.reload` | OP |

## Default Configuration

```yaml
# SpeedCheckLite configuration
base-max-horizontal-speed: 0.72
consecutive-flags-required: 4
alert-cooldown-seconds: 10
setback-on-flag: false

messages:
  prefix: "&8[&dSpeedCheckLite&8] &r"
  flag: "&f{player} &7triggered speed check (VL &d{vl}&7, dist &f{dist}&7) at &f{world} {x},{y},{z}&7."
  violations: "&f{player} &7has &d{vl} &7recorded speed violations."
  alerts-on: "&aStaff alerts enabled."
  alerts-off: "&7Staff alerts muted."
  player-not-found: "&cPlayer not found."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can toggle personal alerts."
  reloaded: "&aSpeedCheckLite configuration reloaded."
  usage: "&7Usage: /speedchecklite <alerts|violations <player>|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
