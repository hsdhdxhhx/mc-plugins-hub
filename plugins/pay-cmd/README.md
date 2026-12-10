---
name: PayCmd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/pay-cmd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/pay-cmd/PayCmd-1.0.0.jar
summary: Zero-dependency /pay command for Paper 26.x with standalone balances and optional TinyEconomy reflection bridge.
---
# PayCmd

PayCmd adds a zero-dependency player-to-player `/pay` command for Paper 26.x servers. It runs standalone with its own `balances.yml` storage and automatically bridges to `TinyEconomy` via reflection if installed.

## Features

- Standalone economy storage in `balances.yml` with configurable starting balance
- Optional runtime reflection bridge to `TinyEconomy` with zero compile-time dependencies
- Configurable minimum/maximum transfer limits, optional transfer tax percentage, and command cooldown
- MiniMessage-formatted chat feedback with tab completion for `/pay` and `/paycmd`

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/pay <player> <amount>` | Send money to an online player | `paycmd.pay` | `true` |
| `/paycmd balance [player]` | Check your own or another player's balance | `paycmd.balance` | `true` |
| `/paycmd reload` | Reload configuration and economy backend | `paycmd.reload` | `op` |

## Default Configuration

```yaml
# PayCmd Configuration

# Currency formatting
currency-symbol: "$"
currency-decimals: 2

# Standalone economy settings (used when TinyEconomy is not present or bridge is disabled)
starting-balance: 100.0

# Transfer rules
min-transfer: 1.0
# Set to 0 to disable maximum transfer limit
max-transfer: 1000000.0
# Optional tax percentage deducted from each transfer (0.0 to disable, must be < 100.0)
tax-percent: 0.0
# Cooldown between /pay commands in seconds (0 to disable)
cooldown-seconds: 5
# Allow players to pay themselves
allow-self-pay: false

# Optional TinyEconomy runtime bridge via reflection (no compile-time dependency)
tiny-economy-bridge: true

# Messages (MiniMessage format)
messages:
  prefix: "<gray>[<gold>PayCmd</gold>]</gray> "
  pay-usage: "<red>Usage: /pay <player> <amount></red>"
  paycmd-usage: "<red>Usage: /paycmd <balance|reload></red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can use this command.</red>"
  player-not-found: "<red>Player <white><player></white> is not online.</red>"
  cannot-pay-self: "<red>You cannot pay yourself.</red>"
  invalid-amount: "<red>Please enter a valid positive amount.</red>"
  below-min: "<red>Minimum transfer amount is <white><min></white>.</red>"
  above-max: "<red>Maximum transfer amount is <white><max></white>.</red>"
  insufficient-funds: "<red>Insufficient balance. You have <white><balance></white>.</red>"
  cooldown: "<red>Please wait <white><seconds></white>s before paying again.</red>"
  transfer-failed: "<red>Transfer failed. Your balance has not been changed.</red>"
  pay-sent: "<green>Sent <white><amount></white> to <white><player></white>.</green>"
  pay-sent-taxed: "<green>Sent <white><amount></white> to <white><player></white> (<gray>tax: <tax></gray>, <gray>received: <received></gray>).</green>"
  pay-received: "<green>Received <white><amount></white> from <white><player></white>.</green>"
  balance-self: "<green>Your balance: <white><balance></white>.</green>"
  balance-other: "<green><white><player></white>'s balance: <white><balance></white>.</green>"
  reloaded: "<green>PayCmd configuration reloaded. Backend: <white><backend></white>.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
