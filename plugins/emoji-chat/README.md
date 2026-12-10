---
name: EmojiChat
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/emoji-chat/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/emoji-chat/EmojiChat-1.0.0.jar
summary: "Converts chat shortcodes like :smile: and :star: into configurable symbols on Paper 26.x."
---
# EmojiChat

A lightweight Paper 26.x plugin that replaces `:shortcode:` tags in chat with configurable symbols and emoticons.

## Features
- Converts `:shortcode:` patterns (such as `:smile:`, `:heart:`, `:star:`) in `AsyncChatEvent`.
- Supports Unicode escape sequences (`\u263A`) and ASCII/kaomoji strings in `config.yml`.
- Permission-gated usage (`emojichat.use`).
- Built-in `/emojichat list` command to view configured shortcodes and `/emojichat reload` for runtime updates.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/emojichat list` | List all configured shortcodes | `emojichat.list` | `true` |
| `/emojichat reload` | Reload `config.yml` | `emojichat.admin` | `op` |
| — | Use shortcodes in chat | `emojichat.use` | `true` |

## Default Configuration

```yaml
# EmojiChat configuration
# Map shortcodes (written as :code: in chat) to replacement symbols or emoticons.
# You can use Unicode escape sequences or plain text symbols.
symbols:
  smile: "\u263A"
  heart: "\u2665"
  star: "\u2605"
  check: "\u2714"
  cross: "\u2716"
  music: "\u266A"
  sun: "\u2600"
  cloud: "\u2601"
  shrug: "\\_(o_o)_/"
  tableflip: "(╯°□°）╯︵ ┻━┻"
  sword: "\u2694"

messages:
  list-header: "<gold>Available shortcodes (<count>):</gold>"
  list-entry: "<gray> - </gray><yellow>:<code:></yellow> <gray>-></gray> <white><symbol></white>"
  reloaded: "<green>EmojiChat configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<yellow>Usage: /emojichat <list|reload></yellow>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
