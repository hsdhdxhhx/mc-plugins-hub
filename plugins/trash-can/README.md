---
name: TrashCan
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/trash-can/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/trash-can/TrashCan-1.0.0.jar
summary: "Lightweight disposal GUI plugin for Paper 26.1-26.4 with configurable size, title, sound, and clear confirmation."
---
TrashCan is a lightweight disposal GUI plugin for Paper servers. Players can open a chest-style menu with `/trash` to discard unwanted items, which are cleared when the menu closes.

## Features

- Opens a disposal inventory using `/trash`, `/bin`, or `/disposal`.
- Clears all placed items automatically when the player closes the inventory.
- Configurable inventory size (9 to 54 slots) and MiniMessage title.
- Optional chat clear confirmation with stack and item counts, plus an optional disposal sound.
- Live configuration reload with `/trash reload`.

## Commands & Permissions

| Command | Aliases | Description | Permission | Default |
| --- | --- | --- | --- | --- |
| `/trash` | `/bin`, `/disposal` | Open the disposal GUI | `trashcan.use` | `true` |
| `/trash reload` | - | Reload `config.yml` | `trashcan.reload` | `op` |

## Configuration

```yaml
# TrashCan configuration

gui:
  # Inventory size in slots. Must be a multiple of 9 between 9 and 54.
  size: 27
  # Inventory title in MiniMessage format.
  title: "<dark_gray>Trash Can</dark_gray>"

clear-confirmation:
  # Send a chat message when items are cleared on inventory close.
  enabled: true
  # Available placeholders: <stacks>, <items>
  message: "<gray>Cleared <white><stacks></white> stack(s) (<white><items></white> item(s)).</gray>"

sound:
  # Play a sound when items are cleared on inventory close.
  enabled: true
  # Namespaced sound key from the Minecraft sound registry.
  key: "minecraft:block.composter.empty"
  volume: 0.8
  pitch: 1.0

messages:
  no-permission: "<red>You do not have permission to do that.</red>"
  players-only: "<red>Only players can open the trash menu.</red>"
  reloaded: "<green>TrashCan configuration reloaded.</green>"
  usage: "<red>Usage: /trash [reload]</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
