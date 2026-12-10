---
name: PriceList
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/price-list/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/price-list/PriceList-1.0.0.jar
summary: Lightweight Paper plugin for viewing and managing server item buy and sell prices via GUI or chat.
---
PriceList is a lightweight, zero-dependency Paper plugin that lets players browse server item buy and sell prices in a chest GUI or paginated chat view. Administrators can add, update, remove, and reload price entries in-game or through `config.yml`.

## Features

- Display item buy and sell prices in a paginated chest GUI or formatted chat list
- Filter entries by item name using `/pricelist <search>`
- Add, update, or remove item prices directly in-game with tab completion
- Configure currency formatting, MiniMessage/legacy colors, and GUI layout in `config.yml`

## Commands and Permissions

| Command | Description | Permission | Default |
| :--- | :--- | :--- | :--- |
| `/pricelist [page\|search]` | View the price list or filter by item name | `pricelist.use` | `true` |
| `/pricelist set <material> <buy> <sell>` | Set buy and sell prices (`-1` to disable) | `pricelist.admin` | `op` |
| `/pricelist remove <material>` | Remove an item from the price list | `pricelist.admin` | `op` |
| `/pricelist reload` | Reload `config.yml` and price entries | `pricelist.admin` | `op` |

## Default Configuration

```yaml
display-mode: gui
currency-symbol: "$"
currency-format: "#,##0.##"

gui:
  title: "<gold>Server Price List <gray>(<page>/<pages>)"
  rows: 6
  filler-material: gray_stained_glass_pane
  prev-material: arrow
  next-material: arrow
  info-material: paper

chat:
  items-per-page: 10
  header: "<gold>--- Price List (Page <page>/<pages>) ---"
  entry: "<yellow><item> <gray>- <green>Buy: <buy> <gray>| <red>Sell: <sell>"
  footer: "<gray>Use <white>/pricelist <next_page></white> for more."

messages:
  prefix: "<gray>[<gold>PriceList</gold>] "
  no-permission: "<red>You do not have permission to do that."
  only-players: "<red>Only players can open the GUI."
  invalid-material: "<red>Unknown item material: <white><material></white>."
  invalid-price: "<red>Invalid price value. Use a non-negative number or -1 to disable."
  price-disabled: "<gray>N/A"
  empty-list: "<yellow>No priced items found."
  set-success: "<green>Set <white><item></white> to Buy: <buy>, Sell: <sell>."
  remove-success: "<green>Removed <white><item></white> from the price list."
  not-found: "<red><white><item></white> is not in the price list."
  reloaded: "<green>Configuration reloaded."

prices:
  diamond:
    buy: 500.0
    sell: 250.0
  emerald:
    buy: 400.0
    sell: 200.0
  gold_ingot:
    buy: 150.0
    sell: 75.0
  iron_ingot:
    buy: 50.0
    sell: 25.0
  oak_log:
    buy: 10.0
    sell: 5.0
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
