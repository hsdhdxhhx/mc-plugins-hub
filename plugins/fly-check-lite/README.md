---
name: FlyCheckLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/fly-check-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/fly-check-lite/FlyCheckLite-1.0.0.jar
summary: Lightweight movement check that detects sustained unauthorized flight and alerts staff.
---
# FlyCheckLite

FlyCheckLite detects sustained unauthorized mid-air hovering or ascending, alerts staff, and optionally sets players back to their last safe ground position.

## Features
- Tracks consecutive unsupported air movement ticks
- Respects creative/spectator mode, flight permission, elytra gliding, riptide, climbables, liquids, and levitation/slow-falling effects
- Optional setback to last safe ground location
- Staff alert toggle and per-player violation lookup

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/flychecklite alerts` | Toggle staff alert notifications | `flychecklite.notify` | OP |
| `/flychecklite violations <player>` | View recorded violations for a player | `flychecklite.admin` | OP |
| `/flychecklite reload` | Reload `config.yml` | `flychecklite.reload` | OP |

## Default Configuration

```yaml
# FlyCheckLite configuration
max-air-ticks: 30
alert-cooldown-seconds: 10
setback-on-flag: true

messages:
  prefix: "&8[&eFlyCheckLite&8] &r"
  flag: "&f{player} &7triggered flight check (VL &e{vl}&7) at &f{world} {x},{y},{z}&7."
  violations: "&f{player} &7has &e{vl} &7recorded flight violations."
  alerts-on: "&aStaff alerts enabled."
  alerts-off: "&7Staff alerts muted."
  player-not-found: "&cPlayer not found."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can toggle personal alerts."
  reloaded: "&aFlyCheckLite configuration reloaded."
  usage: "&7Usage: /flychecklite <alerts|violations <player>|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
