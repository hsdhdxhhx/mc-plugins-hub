---
name: XrayAlert
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/xray-alert/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/xray-alert/XrayAlert-1.0.0.jar
summary: Alerts staff when players mine unusual quantities of tracked ores within a configurable time window.
---
# XrayAlert

XrayAlert monitors ore mining rates per player and notifies staff when configured thresholds are exceeded.

## Features
- Sliding time-window counter for configurable ore materials
- Optional Y-level ceiling filter to focus on underground mining
- Per-staff alert mute toggle and cooldown between alerts
- Live inspection command (`/xrayalert check <player>`)

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/xrayalert alerts` | Toggle staff alert notifications | `xrayalert.notify` | OP |
| `/xrayalert check <player>` | Check recent tracked ore count | `xrayalert.admin` | OP |
| `/xrayalert reload` | Reload `config.yml` | `xrayalert.reload` | OP |

## Default Configuration

```yaml
# XrayAlert configuration
window-seconds: 120
alert-threshold: 12
alert-cooldown-seconds: 30
max-y-level: 64

tracked-ores:
  - DIAMOND_ORE
  - DEEPSLATE_DIAMOND_ORE
  - ANCIENT_DEBRIS
  - EMERALD_ORE
  - DEEPSLATE_EMERALD_ORE

messages:
  prefix: "&8[&bXrayAlert&8] &r"
  alert: "&f{player} &7mined &b{count} &7tracked ores (&f{ore}&7) in {window}s at &f{world} {x},{y},{z}&7."
  check-result: "&f{player} &7mined &b{count} &7tracked ores in the last {window}s."
  alerts-on: "&aStaff alerts enabled."
  alerts-off: "&7Staff alerts muted."
  player-not-found: "&cPlayer not found."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can toggle personal alerts."
  reloaded: "&aXrayAlert configuration reloaded."
  usage: "&7Usage: /xrayalert <alerts|check <player>|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
