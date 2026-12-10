---
name: BankLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/bank-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/bank-lite/BankLite-1.0.0.jar
summary: Lightweight Paper bank plugin with periodic interest payouts and configurable item or virtual currency.
---
# BankLite

BankLite is a lightweight, zero-dependency Paper plugin that adds a personal bank with scheduled interest payouts. It supports both item-backed currency (such as emeralds or diamonds) and internal virtual balances stored in `data.yml`.

## Features

- Supports item-backed currency from player inventories or internal virtual wallet and bank balances in `data.yml`.
- Pays configurable periodic interest on bank balances with minimum balance, maximum payout, and online-only options.
- Provides `/bank top` leaderboard, tab completion, and MiniMessage formatting for all messages.
- Reloads configuration and reschedules interest tasks without restarting the server.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/bank` / `/bank balance` | View your bank and wallet balances | `banklite.use` | `true` |
| `/bank deposit <amount\|all>` | Deposit currency into your bank | `banklite.use` | `true` |
| `/bank withdraw <amount\|all>` | Withdraw currency from your bank | `banklite.use` | `true` |
| `/bank top` | View the top bank balances | `banklite.top` | `true` |
| `/bank reload` | Reload `config.yml` and interest schedule | `banklite.admin` | `op` |
| - | Receive periodic bank interest payouts | `banklite.interest` | `true` |

## Configuration

```yaml
# BankLite configuration

currency:
  # Currency mode: "item" (uses an item in player inventory as wallet)
  # or "virtual" (stores both wallet and bank balances in data.yml)
  mode: item
  # Item material used when mode is "item" (e.g., EMERALD, DIAMOND, GOLD_INGOT)
  item: EMERALD
  # Display name used in messages
  name: "Emerald"
  # Starting balances for new players in "virtual" mode
  starting-wallet: 0.0
  starting-bank: 0.0

interest:
  enabled: true
  # Interval in minutes between interest payouts
  interval-minutes: 30
  # Percentage rate applied to bank balance per interval (e.g., 1.5 = 1.5%)
  rate-percent: 1.5
  # Minimum bank balance required to earn interest
  min-balance: 10.0
  # Maximum interest paid per interval (0 = unlimited)
  max-payout: 1000.0
  # Maximum bank balance that can earn interest (0 = unlimited)
  max-balance: 0.0
  # If true, only online players with banklite.interest permission receive interest
  online-only: true

leaderboard:
  # Number of players shown in /bank top
  top-size: 10

messages:
  prefix: "<gold>[BankLite]</gold> "
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>Only players can use this command.</red>"
  invalid-amount: "<red>Please enter a valid positive amount or 'all'.</red>"
  whole-number-required: "<red>Item currency requires a whole number amount.</red>"
  insufficient-wallet: "<red>You do not have enough <currency> in your wallet.</red>"
  insufficient-bank: "<red>You do not have enough <currency> in your bank account.</red>"
  inventory-full: "<red>Your inventory is full. Could not withdraw <currency>.</red>"
  balance: "<gray>Bank: <green><bank> <currency></green> <dark_gray>|</dark_gray> Wallet: <yellow><wallet> <currency></yellow></gray>"
  deposit-success: "<green>Deposited <amount> <currency>.</green> <gray>New bank balance: <white><bank></white></gray>"
  withdraw-success: "<green>Withdrew <amount> <currency>.</green> <gray>New bank balance: <white><bank></white></gray>"
  interest-received: "<green>You earned <amount> <currency> in bank interest!</green> <gray>Balance: <white><bank></white></gray>"
  top-header: "<gold>Top Bank Balances:</gold>"
  top-entry: "<gray>#<rank></gray> <white><player></white> <dark_gray>-</dark_gray> <green><bank> <currency></green>"
  top-empty: "<gray>No bank accounts recorded yet.</gray>"
  reloaded: "<green>BankLite configuration reloaded.</green>"
  usage: "<gray>Usage: <yellow>/bank [balance|deposit <amount|all>|withdraw <amount|all>|top]</yellow></gray>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
