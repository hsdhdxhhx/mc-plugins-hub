---
name: PrivateMsg
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/private-msg/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/private-msg/PrivateMsg-1.0.0.jar
summary: "Lightweight private messaging with quick reply, toggle, and staff social spy for Paper 26.x."
---
# PrivateMsg

A lightweight private messaging plugin for Paper 26.x with quick replies, incoming message toggles, notification sounds, and staff social spy.

## Features
- Private messaging via `/msg` (aliases: `/tell`, `/w`, `/whisper`, `/pm`) and quick reply via `/r`.
- Players can toggle incoming private messages with `/msgtoggle`.
- Optional Adventure sound alert when receiving a private message.
- Staff `/socialspy` toggle to monitor private messages.
- Configurable MiniMessage formats and `/privatemsg reload` support.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/msg <player> <message>` | Send a private message | `privatemsg.use` | `true` |
| `/r <message>` | Reply to the last messaged player | `privatemsg.use` | `true` |
| `/msgtoggle` | Toggle incoming private messages | `privatemsg.toggle` | `true` |
| `/socialspy` | Toggle private message monitoring | `privatemsg.socialspy` | `op` |
| `/privatemsg reload` | Reload `config.yml` | `privatemsg.admin` | `op` |
| — | Message players who toggled PMs off | `privatemsg.bypass` | `op` |

## Default Configuration

```yaml
# PrivateMsg configuration
sound:
  enabled: true
  key: "entity.experience_orb.pickup"
  volume: 0.7
  pitch: 1.2

formats:
  sender: "<gray>[<gold>Me</gold> -> <yellow><target></yellow>]</gray> <white><message></white>"
  receiver: "<gray>[<yellow><sender></yellow> -> <gold>Me</gold>]</gray> <white><message></white>"
  spy: "<dark_gray>[Spy] <sender> -> <target>: <message></dark_gray>"

messages:
  player-only: "<red>Only players can use this command.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-not-found: "<red>Player not found or offline:</red> <white><target></white>"
  cannot-msg-self: "<red>You cannot send a private message to yourself.</red>"
  target-disabled: "<red><target> has private messages disabled.</red>"
  no-reply-target: "<red>You have nobody to reply to.</red>"
  toggle-on: "<green>Private messages are now enabled.</green>"
  toggle-off: "<yellow>Private messages are now disabled.</yellow>"
  spy-on: "<green>Social spy enabled.</green>"
  spy-off: "<yellow>Social spy disabled.</yellow>"
  reloaded: "<green>PrivateMsg configuration reloaded.</green>"
  usage-msg: "<yellow>Usage: /msg <player> <message></yellow>"
  usage-reply: "<yellow>Usage: /r <message></yellow>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
