---
name: LoreEdit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/lore-edit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/lore-edit/LoreEdit-1.0.0.jar
summary: Lightweight held-item lore editor for Paper 26.x with MiniMessage and legacy color code support.
---
LoreEdit is a lightweight, zero-dependency Paper plugin for editing held item lore lines directly in-game. It supports both MiniMessage tags and legacy `&` color codes using the Adventure API.

## Features

- Add, set, insert, remove, and clear lore lines on the item in your main hand.
- Supports MiniMessage formatting, hex colors, and legacy `&` color codes.
- Configurable maximum lore line count and maximum visible character length per line.
- Optional removal of Minecraft's default italic styling on lore lines.
- Permission-based access control and tab completion for subcommands and line numbers.

## Commands & Permissions

| Command | Description | Permission | Default |
| :--- | :--- | :--- | :--- |
| `/lore add <text>` | Append a new lore line | `loreedit.use` | `op` |
| `/lore set <line> <text>` | Replace an existing lore line | `loreedit.use` | `op` |
| `/lore insert <line> <text>` | Insert a lore line at a position | `loreedit.use` | `op` |
| `/lore remove <line>` | Remove a specific lore line | `loreedit.use` | `op` |
| `/lore clear` | Clear all lore from the held item | `loreedit.use` | `op` |
| `/lore reload` | Reload `config.yml` | `loreedit.reload` | `op` |
| — | Bypass max lines and max length limits | `loreedit.bypass` | `false` |

## Configuration

```yaml
# LoreEdit Configuration

# Maximum number of lore lines allowed per item (0 = unlimited)
max-lines: 16

# Maximum visible character length per lore line (0 = unlimited)
max-length: 128

# Allow MiniMessage formatting tags (e.g. <green>, <gradient:#ff5555:#5555ff>)
allow-minimessage: true

# Allow legacy ampersand color codes (e.g. &a, &l, &#ff5555)
allow-legacy-codes: true

# Disable Minecraft's default italic styling on lore lines unless explicitly set
disable-default-italic: true

# Messages (supports MiniMessage)
messages:
  prefix: "<dark_gray>[<gold>LoreEdit</gold>]</dark_gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>Only players can edit held item lore.</red>"
  no-item: "<red>Hold an item in your main hand first.</red>"
  usage: "<gray>Usage: <yellow>/lore <add|set|insert|remove|clear|reload></yellow></gray>"
  invalid-line: "<red>Invalid line number. Must be between <yellow>1</yellow> and <yellow><max></yellow>.</red>"
  max-lines-reached: "<red>Lore cannot exceed <yellow><max></yellow> lines.</red>"
  max-length-exceeded: "<red>Line exceeds the maximum length of <yellow><max></yellow> characters.</red>"
  line-added: "<green>Added lore line <yellow>#<line></yellow>.</green>"
  line-set: "<green>Updated lore line <yellow>#<line></yellow>.</green>"
  line-inserted: "<green>Inserted lore at line <yellow>#<line></yellow>.</green>"
  line-removed: "<green>Removed lore line <yellow>#<line></yellow>.</green>"
  lore-cleared: "<green>Cleared all lore from the held item.</green>"
  lore-already-empty: "<yellow>The held item has no lore to clear.</yellow>"
  reloaded: "<green>Configuration reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
