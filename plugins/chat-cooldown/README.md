---
name: ChatCooldown
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chat-cooldown/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chat-cooldown/ChatCooldown-1.0.0.jar
summary: Lightweight anti-spam chat cooldown and duplicate message blocker for Paper servers.
---
ChatCooldown is a lightweight anti-spam plugin for Paper servers that enforces a configurable delay between chat messages and blocks duplicate or similar messages. It uses Paper's `AsyncChatEvent` and Adventure MiniMessage formatting with zero external dependencies.

## Features

- Configurable per-player chat cooldown in seconds (supports decimal values).
- Optional duplicate and similar message detection using configurable time window and similarity threshold.
- Configurable MiniMessage warning with remaining cooldown seconds (`<seconds>`).
- In-game `/chatcooldown reload` and `/chatcooldown set <seconds>` commands with tab completion.
- Permission-based bypass for staff or trusted players.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/chatcooldown reload` (alias `/cc reload`) | Reloads `config.yml` from disk | `op` |
| `/chatcooldown set <seconds>` (alias `/cc set <seconds>`) | Updates and saves the chat cooldown duration | `op` |
| `chatcooldown.bypass` | Bypasses chat cooldown and duplicate message checks | `op` |
| `chatcooldown.admin` | Grants access to all ChatCooldown commands | `op` |
| `chatcooldown.reload` | Grants access to `/chatcooldown reload` | `op` |
| `chatcooldown.set` | Grants access to `/chatcooldown set <seconds>` | `op` |

## Default Configuration

```yaml
# ChatCooldown configuration

# Minimum delay in seconds between chat messages (supports decimals, 0 to disable)
cooldown-seconds: 3.0

# Duplicate and similar message prevention
duplicate-check:
  enabled: true
  # Time window in seconds to compare against a player's previous message (0 = always)
  window-seconds: 30
  # Whether message comparison is case-sensitive
  case-sensitive: false
  # Similarity ratio from 0.0 to 1.0 (1.0 = exact match only, 0.85 = 85% similar or higher)
  similarity-threshold: 0.85

# Messages use Adventure MiniMessage format
messages:
  cooldown: "<red>Please wait <seconds>s before sending another message.</red>"
  duplicate: "<red>Please do not repeat the same or a similar message.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  reloaded: "<green>ChatCooldown configuration reloaded.</green>"
  cooldown-set: "<green>Chat cooldown set to <seconds>s.</green>"
  invalid-number: "<red>Please enter a valid non-negative number of seconds.</red>"
  usage: "<yellow>Usage: /chatcooldown <reload|set <seconds>></yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
