---
name: StaffChat
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/staff-chat/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/staff-chat/StaffChat-1.0.0.jar
summary: "Dedicated staff chat channel for Paper servers with toggle mode, MiniMessage formatting, and permission controls."
---
# StaffChat

StaffChat provides a private chat channel for server staff on Paper servers. Staff members can send one-off messages with `/sc` or toggle automatic staff chat mode to route all their messages to staff chat.

## Features

- Dedicated staff chat channel accessible via `/sc <message>` or `/staffchat <message>`
- Toggleable automatic staff chat mode (`/sc toggle`) that intercepts chat events
- Configurable MiniMessage formatting and optional console logging
- Permission-based visibility and live configuration reloading (`/sc reload`)
- Full tab completion for subcommands

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/sc <message>` (alias `/staffchat`) | Send a message to the staff chat channel | `staffchat.use` |
| `/sc toggle` | Toggle automatic staff chat mode for your messages | `staffchat.use` |
| `/sc reload` | Reload `config.yml` from disk | `staffchat.reload` |
| `staffchat.use` | Send and receive staff chat messages and use `/sc toggle` | `op` |
| `staffchat.reload` | Reload the plugin configuration | `op` |

## Configuration

```yaml
# StaffChat Configuration
# Uses MiniMessage formatting: https://docs.advntr.dev/minimessage/format.html

# Format for staff chat messages.
# Available placeholders: <player>, <message>
format: "<dark_gray>[<gold>Staff</gold>]</dark_gray> <yellow><player></yellow><gray>:</gray> <white><message></white>"

# Whether staff chat messages should also be logged to the server console.
log-to-console: true

messages:
  prefix: "<dark_gray>[<gold>StaffChat</gold>]</dark_gray> "
  toggle-enabled: "<green>Staff chat mode enabled. Your chat messages will now go to staff chat.</green>"
  toggle-disabled: "<red>Staff chat mode disabled. Your chat messages will now go to public chat.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can toggle staff chat mode.</red>"
  usage: "<gray>Usage: /sc <message|toggle|reload></gray>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
