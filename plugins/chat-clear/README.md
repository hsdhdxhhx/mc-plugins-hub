---
name: ChatClear
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chat-clear/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chat-clear/ChatClear-1.0.0.jar
summary: Clear global or personal chat with configurable blank lines and staff bypass.
---
# ChatClear

ChatClear is a zero-dependency Paper plugin for clearing global or personal chat with configurable blank lines and staff bypass support.

## Features
- Clear chat for all online players or only for yourself via `/chatclear [all|self|reload]`
- Configurable blank line count and legacy color-coded messages
- Staff bypass permission (`chatclear.bypass`) with optional bypass notice
- Live configuration reload without restarting the server

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/chatclear` / `/chatclear all` | Clear chat for all non-bypass players | `chatclear.all` | `op` |
| `/chatclear self` | Clear your own chat | `chatclear.self` | `true` |
| `/chatclear reload` | Reload `config.yml` | `chatclear.reload` | `op` |
| — | Exempt from global chat clears | `chatclear.bypass` | `op` |

## Default Configuration

```yaml
# Number of blank lines sent when clearing chat
blank-lines: 100

messages:
  cleared-all: "&7Chat has been cleared by &f{player}&7."
  cleared-self: "&7Your chat has been cleared."
  bypass-notice: "&8[&7ChatClear&8] &7{player} cleared global chat (bypassed)."
  reloaded: "&aChatClear configuration reloaded."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can clear their own chat."
  usage: "&cUsage: /chatclear [all|self|reload]"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
