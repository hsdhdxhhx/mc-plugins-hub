---
name: HatSwap
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/hat-swap/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/hat-swap/HatSwap-1.0.0.jar
summary: Equip held blocks or items as a hat with /hat and swap with your current helmet.
---
HatSwap lets players wear the block or item in their main hand as a hat using `/hat`, swapping any existing helmet back into their inventory. It is lightweight, requires no external dependencies, and supports configurable restrictions and MiniMessage formatting.

- Swap your held item with your helmet slot, or take off your current hat with an empty hand.
- Handle stack sizes larger than 1 safely by equipping a single item and keeping the remainder in hand.
- Respect Curse of Binding on equipped helmets unless the player is in Creative mode or has bypass permission.
- Toggle between block-only mode and any-item mode, and reload changes with `/hat reload`.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/hat` | Equip the held item as a hat or swap with the current helmet | `hatswap.use` (`true`) |
| `/hat reload` | Reload `config.yml` from disk | `hatswap.reload` (`op`) |
| `hatswap.use` | Allows using `/hat` | `true` |
| `hatswap.reload` | Allows using `/hat reload` | `op` |
| `hatswap.bypass.binding` | Allows swapping out a helmet with Curse of Binding | `op` |

## Configuration

```yaml
# HatSwap Configuration

# When true, only placeable block items can be worn with /hat.
# When false, any item can be worn in the helmet slot.
blocks-only: false

# When true, holding a stack of more than 1 item equips only 1 item
# and keeps the rest in your hand (moving any swapped helmet to your inventory).
# When false, the entire held stack is swapped into the helmet slot.
wear-single-item: true

# Messages support MiniMessage formatting.
messages:
  prefix: "<gray>[<gold>HatSwap</gold>]</gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can use /hat.</red>"
  empty-hand: "<yellow>Hold an item in your main hand to wear it as a hat.</yellow>"
  blocks-only: "<red>Only block items can be worn as a hat.</red>"
  curse-of-binding: "<red>Your current helmet has Curse of Binding and cannot be removed.</red>"
  hat-equipped: "<green>Equipped your held item as a hat.</green>"
  hat-swapped: "<green>Swapped your hat with your held item.</green>"
  hat-swapped-dropped: "<yellow>Swapped your hat. Your inventory was full, so the previous helmet was dropped nearby.</yellow>"
  hat-removed: "<green>Moved your current hat back to your hand.</green>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<yellow>Usage: /hat [reload]</yellow>"
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
