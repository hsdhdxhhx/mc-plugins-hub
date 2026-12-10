---
name: CodeRedeem
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/code-redeem/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/code-redeem/CodeRedeem-1.0.0.jar
summary: Lightweight promo and gift code redemption plugin for Paper 26.x.
---
# CodeRedeem

CodeRedeem provides configurable promo and gift codes that players can redeem once per account for items, experience, and console commands.

## Features

- Per-player single-use tracking stored in `redeems.yml`
- Optional global maximum redemption limits per code
- Configurable case-sensitivity and item, XP, or command rewards
- In-game commands to create, delete, list, and reload codes

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/redeem <code>` | Redeem a promo code | `coderedeem.use` | `true` |
| `/coderedeem create <code> [maxUses] [item:amount]` | Create a new code | `coderedeem.admin` | `op` |
| `/coderedeem delete <code>` | Delete an existing code | `coderedeem.admin` | `op` |
| `/coderedeem list` | List configured codes | `coderedeem.admin` | `op` |
| `/coderedeem reload` | Reload `config.yml` | `coderedeem.admin` | `op` |

## Default Configuration

```yaml
# CodeRedeem configuration
case-sensitive: false

codes:
  WELCOME:
    enabled: true
    max-uses: 0
    xp: 50
    items:
      - "BREAD:8"
      - "EMERALD:2"
    commands: []
  LAUNCH2026:
    enabled: true
    max-uses: 100
    xp: 100
    items:
      - "DIAMOND:1"
    commands:
      - "say {player} redeemed LAUNCH2026."

messages:
  prefix: "<gray>[<green>CodeRedeem</green>]</gray> "
  redeemed: "<green>Redeemed code <white>{code}</white>.</green>"
  invalid-code: "<red>Invalid or disabled code.</red>"
  already-redeemed: "<yellow>You have already redeemed this code.</yellow>"
  max-uses-reached: "<red>This code has reached its maximum global uses.</red>"
  created: "<green>Created code <white>{code}</white> (max uses: {max}).</green>"
  deleted: "<green>Deleted code <white>{code}</white>.</green>"
  list-header: "<aqua>Active codes: <white>{codes}</white></aqua>"
  list-empty: "<yellow>No codes are currently configured.</yellow>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
