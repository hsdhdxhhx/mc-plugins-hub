---
name: BroadcastLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/broadcast-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/broadcast-lite/BroadcastLite-1.0.0.jar
summary: Scheduled periodic server broadcasts in sequential or random order.
---
# BroadcastLite

BroadcastLite is a zero-dependency Paper plugin for sending scheduled periodic broadcasts and manual server-wide announcements.

## Features
- Scheduled periodic broadcasts with configurable interval in seconds
- Sequential or random message rotation without back-to-back repeats
- Custom prefix and legacy `&` color code support via Paper Adventure
- Manual broadcast sending, message listing, and live configuration reload

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/broadcast send <message>` | Send an immediate broadcast | `broadcastlite.send` | `op` |
| `/broadcast list` | List configured broadcast messages | `broadcastlite.list` | `op` |
| `/broadcast reload` | Reload `config.yml` and restart scheduler | `broadcastlite.reload` | `op` |

## Default Configuration

```yaml
# Enable or disable automatic scheduled broadcasts
enabled: true

# Interval between scheduled broadcasts in seconds
interval-seconds: 300

# Broadcast order: SEQUENTIAL or RANDOM
order: SEQUENTIAL

# Prefix prepended to all scheduled and manual broadcasts
prefix: "&8[&6Broadcast&8] &r"

# List of scheduled broadcast messages
messages:
  - "&7Welcome to the server. Read the rules with &e/rules&7."
  - "&7Need help? Ask a staff member in chat."
  - "&7Vote daily to support the server and earn rewards."

plugin-messages:
  reloaded: "&aBroadcastLite configuration reloaded."
  no-permission: "&cYou do not have permission to do that."
  empty-list: "&7No broadcast messages are configured."
  list-header: "&6Configured Broadcasts ({count}):"
  list-entry: "&8- &e#{index} &r{message}"
  usage: "&cUsage: /broadcast <send <message>|list|reload>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
