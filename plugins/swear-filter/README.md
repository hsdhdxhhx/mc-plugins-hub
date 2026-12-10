---
name: SwearFilter
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/swear-filter/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/swear-filter/SwearFilter-1.0.0.jar
summary: Lightweight chat profanity filter with censor and block modes for Paper 26.x servers.
---
# SwearFilter

A lightweight Paper 26.x chat profanity filter that can either mask restricted words or block messages entirely.

## Features
- Two configurable modes: censor (replaces matched words with asterisks) or block (cancels the message).
- Supports whole-word matching or substring matching with optional case sensitivity.
- Sends configurable MiniMessage alerts to online staff with notification permission.
- Add, remove, list, and reload filtered words in-game without restarting the server.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/swearfilter reload` | Reload `config.yml` from disk | `swearfilter.admin` | `op` |
| `/swearfilter add <word>` | Add a word to the filter list | `swearfilter.admin` | `op` |
| `/swearfilter remove <word>` | Remove a word from the filter list | `swearfilter.admin` | `op` |
| `/swearfilter list` | Show all filtered words | `swearfilter.admin` | `op` |
| — | Bypass the chat filter | `swearfilter.bypass` | `false` |
| — | Receive staff filter alerts | `swearfilter.notify` | `op` |

## Default Configuration

```yaml
# SwearFilter configuration
# mode: "censor" replaces matched words with mask-char; "block" cancels the chat message
mode: "censor"
mask-char: "*"
whole-word-only: true
case-sensitive: false
notify-staff: true

words:
  - "badword"
  - "exampleword"

messages:
  blocked: "<red>Your message was blocked because it contains restricted language.</red>"
  staff-alert: "<gray>[Filter]</gray> <yellow><player></yellow> <gray>triggered the filter:</gray> <white><message></white>"
  reloaded: "<green>SwearFilter configuration reloaded.</green>"
  added: "<green>Added word to filter:</green> <white><word></white>"
  removed: "<green>Removed word from filter:</green> <white><word></white>"
  not-found: "<red>Word is not in the filter list:</red> <white><word></white>"
  already-exists: "<yellow>Word is already in the filter list:</yellow> <white><word></white>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<yellow>Usage: /swearfilter <reload|add|remove|list> [word]</yellow>"
  list-header: "<gold>Filtered words (<count>):</gold> <white><words></white>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
