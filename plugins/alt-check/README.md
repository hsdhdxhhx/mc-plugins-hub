---
name: AltCheck
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/alt-check/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/alt-check/AltCheck-1.0.0.jar
summary: Detect and notify staff when multiple Minecraft accounts join from the same IP address.
---
# AltCheck

AltCheck detects when multiple Minecraft accounts join from the same IP address and notifies online staff. It stores UUID-to-IP and IP-to-account mappings in `alts.yml` for quick lookups.

## Features

- Notifies online staff with `altcheck.notify` and the server console when a joining player shares an IP with other recorded accounts.
- Persists UUID-to-IP and IP-to-account mappings in `alts.yml` inside the plugin data folder.
- Supports looking up linked accounts by player name or IP address via `/altcheck check <player|ip>`.
- Includes permission-based exemption (`altcheck.exempt`), configurable ignored IPs, and MiniMessage formatting.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/altcheck check <player\|ip>` | List known IPs and linked accounts for a player or IP | `op` (`altcheck.admin`) |
| `/altcheck reload` | Reload `config.yml` and `alts.yml` | `op` (`altcheck.admin`) |
| `altcheck.admin` | Access `/altcheck` subcommands | `op` |
| `altcheck.notify` | Receive join alerts for shared IP addresses | `op` |
| `altcheck.exempt` | Exempt a player from triggering join alerts | `false` |

## Configuration

```yaml
# AltCheck Configuration

# Whether to also log alt account join notifications to the server console.
notify-console: true

# Minimum total accounts sharing an IP address required to trigger a join notification.
# Default is 2 (the joining player plus at least 1 other known account).
min-accounts-to-notify: 2

# IP addresses to ignore (will not be tracked or trigger notifications).
ignored-ips: []

messages:
  prefix: "<dark_gray>[<aqua>AltCheck<dark_gray>] <reset>"
  no-permission: "<red>You do not have permission to use this command."
  usage: "<yellow>Usage: /altcheck <check <player|ip>|reload>"
  reload: "<green>Configuration and alt data reloaded."
  notify: "<yellow><player> <gray>joined from IP <white><ip> <gray>also used by: <aqua><alts>"
  player-or-ip-not-found: "<red>No records found for <white><target><red>."
  check-player-header: "<aqua>AltCheck results for player <white><player><aqua>:"
  check-ip-header: "<aqua>Accounts associated with IP <white><ip><aqua>:"
  check-ip-entry: "<gray>- IP <white><ip><gray>: <accounts>"
  check-account-entry: "<gray>- <status_color><name> <dark_gray>(<uuid>)"
  check-no-other-accounts: "<gray>No other accounts share an IP with this player."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
