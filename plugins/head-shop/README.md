---
name: HeadShop
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/head-shop/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/head-shop/HeadShop-1.0.0.jar
summary: Lightweight GUI and command shop for buying decorative player and custom heads with XP or item currency.
---
# HeadShop

HeadShop is a lightweight Paper plugin that provides a paginated GUI and command shop for buying decorative player heads and custom textured heads. It supports XP levels or any configured item currency with zero external plugin dependencies.

## Features

- Paginated 54-slot chest GUI with live currency balance display
- Supports XP levels or configurable item currencies such as emeralds or diamonds
- Configurable catalog supporting player names, UUIDs, and Base64 skin textures
- Direct `/headshop buy <player>` support for arbitrary player heads
- Live configuration reload via `/headshop reload`

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/headshop` | Open the paginated head shop GUI | `headshop.use` | `true` |
| `/headshop buy <player\|id>` | Purchase a catalog or player head | `headshop.use`, `headshop.buy.custom` | `true` |
| `/headshop list` | List configured catalog heads and prices | `headshop.use` | `true` |
| `/headshop reload` | Reload `config.yml` | `headshop.admin` | `op` |

## Configuration

```yaml
currency:
  type: XP_LEVELS
  item: emerald

custom-player-head:
  enabled: true
  price: 5

gui:
  title: "Head Shop"

heads:
  steve:
    display-name: "Classic Steve"
    player-name: "Steve"
    price: 3
    lore:
      - "Standard player head"
  alex:
    display-name: "Classic Alex"
    player-name: "Alex"
    price: 3
    lore:
      - "Standard player head"
  notch:
    display-name: "Notch"
    player-name: "Notch"
    price: 5
    lore:
      - "Decorative player head"
  jeb:
    display-name: "jeb_"
    player-name: "jeb_"
    price: 5
    lore:
      - "Decorative player head"
  dinnerbone:
    display-name: "Dinnerbone"
    player-name: "Dinnerbone"
    price: 5
    lore:
      - "Decorative player head"
  grumm:
    display-name: "Grumm"
    player-name: "Grumm"
    price: 5
    lore:
      - "Decorative player head"
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
