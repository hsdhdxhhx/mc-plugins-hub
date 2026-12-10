---
name: ItemShow
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/item-show/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/item-show/ItemShow-1.0.0.jar
summary: "Display your held item in chat with its name, amount, and full hover tooltip."
---
# ItemShow

ItemShow lets players type `[item]` in chat to display their held item with its display name, stack amount, and full hover tooltip. Built with Paper's modern `AsyncChatEvent` and Adventure API with zero external dependencies.

## Features

- Replaces a configurable chat placeholder (default `[item]`) with the held item's name, amount, and native hover tooltip.
- Configurable MiniMessage display format, case sensitivity, and per-message replacement limit.
- Per-player cooldown with bypass permission and graceful handling for empty hands.
- `/itemshow reload` command with permission checks and tab completion.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/itemshow reload` | Reloads `config.yml` | `op` (`itemshow.admin`) |
| `itemshow.use` | Allows using the item placeholder in chat | `true` |
| `itemshow.admin` | Allows running `/itemshow reload` | `op` |
| `itemshow.bypass.cooldown` | Bypasses the item display cooldown | `op` |

## Configuration

```yaml
# Placeholder typed in chat to display the held item.
placeholder: "[item]"

# Whether the placeholder match is case-sensitive.
case-sensitive: false

# Cooldown in seconds between item displays per player (0 to disable).
cooldown-seconds: 5

# Maximum number of placeholders replaced in a single chat message (0 for unlimited).
max-replacements-per-message: 3

# Whether to append the stack amount when holding more than 1 item.
show-amount: true

# Format appended after the item name when amount > 1.
amount-format: " x{amount}"

# MiniMessage format for the displayed item in chat.
# Available placeholders: <item>, <amount>
display-format: "<gray>[</gray><aqua><item><amount></aqua><gray>]</gray>"

# Plugin messages (MiniMessage format).
messages:
  empty-hand: "<red>You must hold an item in your main hand to use {placeholder}.</red>"
  cooldown: "<red>Please wait {seconds}s before showing another item.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  reloaded: "<green>ItemShow configuration reloaded.</green>"
  usage: "<yellow>Usage: /itemshow reload</yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
