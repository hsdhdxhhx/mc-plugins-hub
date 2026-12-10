---
name: SignShop
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sign-shop/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sign-shop/SignShop-1.0.0.jar
summary: Lightweight sign-based buy and sell shop with item or virtual currency support for Paper.
---
SignShop is a lightweight, zero-dependency Paper plugin for creating `[Buy]` and `[Sell]` sign shops. It supports both physical item currency (such as emeralds) and a built-in virtual balance stored in `balances.yml`.

## Features

- Create `[Buy]` and `[Sell]` signs using standard Minecraft material names.
- Choose between physical item currency (`EMERALD` by default) or built-in virtual currency in `balances.yml`.
- Built-in `/signshop` economy commands with tab completion and permission checks.
- MiniMessage formatting for sign headers, prices, and player messages.
- Automatic inventory space and balance validation before transactions complete.

## Sign Format

Place a sign with the following four lines on the front side:

1. `[Buy]` or `[Sell]`
2. Amount (e.g. `16`)
3. Material name (e.g. `DIAMOND`)
4. Price (e.g. `10`)

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/signshop balance [player]` | Check your own or another player's balance | `signshop.balance` / `signshop.balance.others` | `true` / `op` |
| `/signshop pay <player> <amount>` | Send virtual currency to another player | `signshop.pay` | `true` |
| `/signshop give <player> <amount>` | Add virtual currency to a player's balance | `signshop.admin` | `op` |
| `/signshop set <player> <amount>` | Set a player's virtual currency balance | `signshop.admin` | `op` |
| `/signshop reload` | Reload `config.yml` and `balances.yml` | `signshop.admin` | `op` |
| Create shop signs | Place `[Buy]` or `[Sell]` signs | `signshop.create` | `op` |
| Use shop signs | Right-click `[Buy]` or `[Sell]` signs | `signshop.use` | `true` |
| Break shop signs | Destroy existing shop signs | `signshop.destroy` | `op` |

## Configuration

```yaml
# Currency mode: "item" (uses a physical item) or "virtual" (stored in balances.yml)
currency:
  mode: "item"
  # Used when mode is "item" (any valid Minecraft item material name)
  item-material: "EMERALD"
  # Used when mode is "virtual"
  virtual-name: "Coins"
  virtual-symbol: "$"
  starting-balance: 100.0

signs:
  buy-header: "<green>[Buy]</green>"
  sell-header: "<gold>[Sell]</gold>"
  price-prefix: "<gray>Price: <white>"

messages:
  prefix: "<gray>[<green>SignShop</green>]</gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  invalid-sign: "<red>Invalid shop sign format. Line 2: amount, Line 3: material, Line 4: price.</red>"
  invalid-material: "<red>Unknown or non-item material: <white><material></white>.</red>"
  sign-created: "<green>Created <type> shop sign for <amount>x <material> at <price>.</green>"
  bought: "<green>Bought <amount>x <material> for <price>.</green>"
  sold: "<green>Sold <amount>x <material> for <price>.</green>"
  insufficient-funds: "<red>You need <price> to buy this.</red>"
  insufficient-items: "<red>You need <amount>x <material> to sell this.</red>"
  inventory-full: "<red>Your inventory does not have enough space.</red>"
  balance-self: "<gray>Your balance: <white><balance></white></gray>"
  balance-other: "<gray><player>'s balance: <white><balance></white></gray>"
  paid-sender: "<green>Sent <amount> to <player>.</green>"
  paid-receiver: "<green>Received <amount> from <player>.</green>"
  admin-give: "<green>Gave <amount> to <player>. New balance: <balance>.</green>"
  admin-set: "<green>Set <player>'s balance to <balance>.</green>"
  virtual-only: "<red>This command is only available when currency.mode is set to virtual.</red>"
  player-not-found: "<red>Player not found: <white><player></white>.</red>"
  invalid-amount: "<red>Please enter a valid positive number.</red>"
  reloaded: "<green>SignShop configuration reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
