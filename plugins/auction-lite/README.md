---
name: AuctionLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/auction-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/auction-lite/AuctionLite-1.0.0.jar
summary: Lightweight zero-dependency GUI auction house for Paper 26.x.
---
# AuctionLite

AuctionLite provides a chest GUI auction house with a built-in virtual currency and no external dependencies.

## Features

- Paginated chest GUI for browsing, buying, and cancelling item listings
- Built-in virtual balance system with player-to-player transfers
- Configurable listing limits, price bounds, and expiration duration
- Persists balances and active listings in local YAML storage

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/ah` | Open the auction house GUI | `auctionlite.use` | `true` |
| `/ah sell <price>` | List the item in your main hand | `auctionlite.use` | `true` |
| `/ah balance` | View your virtual balance | `auctionlite.use` | `true` |
| `/ah pay <player> <amount>` | Send currency to another player | `auctionlite.use` | `true` |
| `/ah reload` | Reload `config.yml` | `auctionlite.admin` | `op` |

## Default Configuration

```yaml
# AuctionLite configuration
currency-symbol: "$"
starting-balance: 100.0
max-listings-per-player: 5
listing-duration-hours: 48
min-price: 1.0
max-price: 1000000.0

gui:
  title: "<dark_gray>Auction House (Page {page})</dark_gray>"

messages:
  prefix: "<gray>[<gold>AuctionLite</gold>]</gray> "
  listed: "<green>Listed item for {currency}{price}.</green>"
  bought: "<green>Purchased item for {currency}{price}.</green>"
  sold-notify: "<green>Your auction item sold for {currency}{price}.</green>"
  cancelled: "<yellow>Cancelled listing and returned item.</yellow>"
  balance: "<aqua>Balance: <white>{currency}{balance}</white></aqua>"
  paid: "<green>Sent {currency}{amount} to {player}.</green>"
  received: "<green>Received {currency}{amount} from {player}.</green>"
  insufficient-funds: "<red>Insufficient balance.</red>"
  hold-item: "<red>Hold an item in your main hand to list it.</red>"
  max-listings: "<red>You reached the maximum active listings ({max}).</red>"
  invalid-amount: "<red>Invalid amount or price.</red>"
  player-not-found: "<red>Player not found.</red>"
  listing-unavailable: "<red>This listing is no longer available.</red>"
  cannot-buy-own: "<yellow>Left-click your own listing in /ah cancel or click to cancel.</yellow>"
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
