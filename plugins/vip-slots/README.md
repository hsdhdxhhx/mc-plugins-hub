---
name: VipSlots
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/vip-slots/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/vip-slots/VipSlots-1.0.0.jar
summary: "Lightweight Paper plugin for reserved VIP slots, extra capacity bypass, and configurable full-server kicks."
---
VipSlots is a lightweight, zero-dependency Paper plugin that manages reserved and extra player slots for VIP accounts during login. It evaluates `PlayerLoginEvent` permissions and supports configurable full-server handling.

## Features

- Two slot modes: `RESERVED` (holds N slots inside `max-players` for VIPs) and `EXTRA` (lets VIPs join above `max-players`).
- Optional kick of one online non-VIP player to free a slot when a VIP connects to a full server.
- Customizable MiniMessage kick and server-full messages.
- In-game `/vipslots status` and `/vipslots reload` commands with tab completion.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/vipslots status` | Shows current mode, online players, VIP count, and slot limits. | `vipslots.admin` (op) |
| `/vipslots reload` | Reloads `config.yml` without restarting the server. | `vipslots.admin` (op) |
| `vipslots.vip` | Allows joining via reserved or extra slots and protects from being kicked for another VIP. | op |
| `vipslots.admin` | Allows using `/vipslots` commands and includes `vipslots.vip`. | op |

## Default `config.yml`

```yaml
# Slot mode:
#   RESERVED - Reserves N slots out of max-players for VIPs.
#              Public players can join while online < (max-players - reserved-slots).
#   EXTRA    - Allows VIPs to join beyond max-players when the server is full.
mode: RESERVED

# Number of slots reserved for VIPs in RESERVED mode.
reserved-slots: 5

# Maximum additional slots above max-players allowed for VIPs in EXTRA mode.
# Set to 0 for unlimited extra VIP slots.
extra-slots: 10

# When the server reaches max-players and a VIP joins, kick one online player
# without vipslots.vip or vipslots.admin to free a slot.
kick-non-vip-when-full: false

# Messages use MiniMessage format.
messages:
  full: "<red>The server is currently full. Reserved slots are available for VIP players.</red>"
  kicked: "<red>You were disconnected to free a slot for a VIP player.</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
