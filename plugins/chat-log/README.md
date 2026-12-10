---
name: ChatLog
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chat-log/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chat-log/ChatLog-1.0.0.jar
summary: "Asynchronously archive player chat, join/quit events, and commands into daily log files."
---
# ChatLog

ChatLog records player chat messages to daily `.log` files inside `plugins/ChatLog/logs/` using an asynchronous background writer.

## Features
- Writes daily log files (`YYYY-MM-DD.log`) asynchronously without blocking the main thread
- Configurable logging for chat messages, join/quit events, and commands
- Customizable timestamp and entry format
- Includes `/chatlog status` and `/chatlog reload` commands

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/chatlog status` | Show current logging status | `chatlog.admin` |
| `/chatlog reload` | Reload `config.yml` | `chatlog.admin` |

## Default Configuration
```yaml
prefix: "&8[&3ChatLog&8] &r"
log-chat: true
log-join-quit: true
log-commands: false
messages:
  no-permission: "&cYou do not have permission to do that."
  reloaded: "&aChatLog configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
