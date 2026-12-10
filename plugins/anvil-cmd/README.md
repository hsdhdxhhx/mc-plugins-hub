---
name: AnvilCmd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/anvil-cmd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/anvil-cmd/AnvilCmd-1.0.0.jar
summary: "Open a virtual anvil anywhere with /anvil, featuring configurable MiniMessage messages and sound effects."
---
AnvilCmd is a lightweight Paper plugin that lets players open a virtual anvil from anywhere using `/anvil`. It has zero external dependencies and uses Paper's native MenuType API.

## Features
- Opens a functional virtual anvil anywhere via `/anvil` (alias `/virtualanvil`).
- Reloads configuration on the fly with `/anvil reload` and tab completion.
- Supports MiniMessage formatting for all plugin messages in `config.yml`.
- Optional sound effect using Paper's sound registry when the anvil opens.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/anvil` | Open a virtual anvil | `anvilcmd.use` | `op` |
| `/anvil reload` | Reload `config.yml` | `anvilcmd.reload` | `op` |

## Configuration

```yaml
# AnvilCmd configuration
# Messages support MiniMessage formatting: https://docs.advntr.dev/minimessage/format.html

messages:
  opened: "<green>Opened virtual anvil.</green>"
  reloaded: "<green>AnvilCmd configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can open a virtual anvil.</red>"
  usage: "<red>Usage: /anvil [reload]</red>"

sound:
  enabled: true
  # Resource key of the sound to play when opening the anvil (e.g. minecraft:block.anvil.place)
  key: "minecraft:block.anvil.place"
  volume: 0.5
  pitch: 1.0
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
