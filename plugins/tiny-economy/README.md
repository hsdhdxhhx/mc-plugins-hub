---
name: TinyEconomy
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/tiny-economy/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/tiny-economy/TinyEconomy-1.0.0.jar
summary: "Standalone YAML-backed economy plugin with /balance, /baltop, and /eco commands for Paper 26.x."
---
# TinyEconomy

TinyEconomy is a standalone, YAML-backed economy plugin for Paper servers. It stores player balances by UUID in `balances.yml` and provides balance lookup, leaderboard, and administration commands.

## Features

- Persistent UUID-keyed balance storage in `balances.yml` with configurable starting balance and formatting.
- Player commands for checking personal or other players' balances (`/balance`, `/bal`) and viewing top balances (`/baltop`).
- Admin command `/eco` to give, take, set, or reset balances and reload configuration.
- Public `EconomyManager` API (`getBalance`, `setBalance`, `deposit`, `withdraw`) accessible from `TinyEconomyPlugin`.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/balance [player]` | Check your balance or another player's balance. Alias: `/bal`. | `tinyeconomy.balance` |
| `/baltop [page]` | View the paginated balance leaderboard. | `tinyeconomy.baltop` |
| `/eco <give\|take\|set\|reset> <player> [amount]` | Modify or reset a player's balance. | `tinyeconomy.admin` |
| `/eco reload` | Reload `config.yml` and `balances.yml` from disk. | `tinyeconomy.reload` |
| `tinyeconomy.balance` | Allows checking your own balance. | `true` |
| `tinyeconomy.balance.others` | Allows checking another player's balance. | `true` |
| `tinyeconomy.baltop` | Allows viewing the balance leaderboard. | `true` |
| `tinyeconomy.admin` | Allows modifying player balances with `/eco`. | `op` |
| `tinyeconomy.reload` | Allows reloading the configuration. | `op` |

## Configuration

```yaml
# TinyEconomy Configuration

economy:
  # Starting balance for new players.
  starting-balance: 0.0
  # Currency symbol displayed before formatted amounts.
  currency-symbol: "$"
  # Number of decimal places to display.
  decimal-places: 2
  # Number of entries per page in /baltop.
  baltop-page-size: 10

messages:
  prefix: "<gray>[<green>TinyEconomy</green>]</gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  player-not-found: "<red>Player <white><player></white> has no recorded balance.</red>"
  invalid-amount: "<red>Enter a valid non-negative number.</red>"
  balance-self: "<gray>Balance: <green><amount></green></gray>"
  balance-other: "<gray><player>'s balance: <green><amount></green></gray>"
  baltop-header: "<gold>Top Balances (Page <page>/<pages>):</gold>"
  baltop-entry: "<gray><rank>. <white><player></white> - <green><amount></green></gray>"
  baltop-empty: "<gray>No player balances recorded yet.</gray>"
  eco-usage: "<yellow>Usage: /eco <give|take|set|reset|reload> [player] [amount]</yellow>"
  eco-give: "<green>Gave <amount> to <player>. New balance: <balance>.</green>"
  eco-take: "<yellow>Took <amount> from <player>. New balance: <balance>.</yellow>"
  eco-take-insufficient: "<red><player> only has <balance>.</red>"
  eco-set: "<green>Set <player>'s balance to <balance>.</green>"
  eco-reset: "<yellow>Reset <player>'s balance to <balance>.</yellow>"
  reloaded: "<green>Configuration reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
