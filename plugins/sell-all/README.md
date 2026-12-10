---
name: SellAll
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sell-all/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sell-all/SellAll-1.0.0.jar
summary: Minimalist /sellall plugin to sell all sellable inventory items with standalone balances and TinyEconomy hook.
---
# SellAll

SellAll is a lightweight economy plugin for Paper servers that lets players sell all sellable items in their inventory with a single command. It stores balances in `balances.yml` by default and hooks into TinyEconomy via runtime reflection when present.

## Features

- Sells all sellable items across the player's inventory in one command using `config.yml` prices
- Resolves item types with `Material.matchMaterial()` for safe configuration parsing
- Lists configured item prices with `/sellall list` and checks balances with `/sellall balance`
- Standalone `balances.yml` storage with an optional runtime reflection hook to `TinyEconomy`
- Live configuration reload via `/sellall reload`

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/sellall` (`/sa`) | Sell all sellable items in your inventory | `sellall.use` | `true` |
| `/sellall balance` | Check your current balance | `sellall.use` | `true` |
| `/sellall list` | List configured sellable items and prices | `sellall.use` | `true` |
| `/sellall reload` | Reload `config.yml` and prices | `sellall.reload` | `op` |

## Configuration

```yaml
currency-symbol: "$"

prices:
  cobblestone: 0.5
  oak_log: 2.0
  coal: 4.0
  iron_ingot: 10.0
  gold_ingot: 25.0
  diamond: 100.0
  emerald: 120.0

messages:
  prefix: "<gray>[<gold>SellAll</gold>]</gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  players-only: "<red>This command can only be used by players.</red>"
  nothing-to-sell: "<red>No sellable items found in your inventory.</red>"
  sold: "<green>Sold <white><count></white> items for <gold><currency><total></gold>.</green>"
  balance: "<gray>Balance: <gold><currency><balance></gold></gray>"
  list-empty: "<gray>No sellable prices are configured.</gray>"
  list-header: "<gold>Sellable items:</gold>"
  list-entry: "<gray>- <white><material></white>: <gold><currency><price></gold></gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: <white>/sellall [balance | list | reload]</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
