---
name: SellHand
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sell-hand/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sell-hand/SellHand-1.0.0.jar
summary: "Minimalist /sellhand plugin with configurable item prices, standalone balances, and optional TinyEconomy hook."
---
# SellHand

SellHand is a lightweight economy plugin for Paper servers that lets players sell the item stack in their main hand with a single command. It stores balances in `balances.yml` by default and hooks into TinyEconomy via runtime reflection when present.

## Features

- Sells the item stack in the player's main hand using configurable `config.yml` prices
- Resolves item types with `Material.matchMaterial()` for safe configuration parsing
- Standalone `balances.yml` storage with `/sellhand balance`
- Optional runtime reflection hook to `TinyEconomy` when installed
- Live configuration reload via `/sellhand reload`

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/sellhand` (`/sh`) | Sell the item stack in your main hand | `sellhand.use` | `true` |
| `/sellhand balance` | Check your current balance | `sellhand.use` | `true` |
| `/sellhand reload` | Reload `config.yml` and prices | `sellhand.reload` | `op` |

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
  prefix: "<gray>[<gold>SellHand</gold>]</gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  players-only: "<red>This command can only be used by players.</red>"
  empty-hand: "<red>Hold an item in your main hand to sell it.</red>"
  not-sellable: "<red>That item cannot be sold.</red>"
  sold: "<green>Sold <white><amount>x <material></white> for <gold><currency><total></gold>.</green>"
  balance: "<gray>Balance: <gold><currency><balance></gold></gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<gray>Usage: <white>/sellhand [balance | reload]</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
