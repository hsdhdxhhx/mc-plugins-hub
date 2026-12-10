---
name: ItemFrameLock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/item-frame-lock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/item-frame-lock/ItemFrameLock-1.0.0.jar
summary: "Lock normal and glow item frames via PersistentDataContainer to prevent unauthorized rotation, theft, or breaking."
---
ItemFrameLock lets players lock normal and glow item frames using `PersistentDataContainer` data so other players cannot rotate, remove items from, or break them. Lock state is stored directly on each frame entity with no external database required.

## Features

- Supports both standard item frames and glow item frames.
- Blocks unauthorized item rotation, item removal, entity breaking, projectiles, and explosions.
- Toggle locks quickly with shift-right-click or via `/framelock` (`/ifl`) commands.
- Inspect frame lock ownership with `/framelock info` and configure all messages with MiniMessage.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/framelock lock` (`/ifl lock`) | Lock the targeted item frame or enter click-to-lock mode | `itemframelock.use` |
| `/framelock unlock` (`/ifl unlock`) | Unlock an owned item frame or enter click-to-unlock mode | `itemframelock.use` |
| `/framelock info` (`/ifl info`) | Show lock status, frame type, and owner | `itemframelock.use` |
| `/framelock reload` (`/ifl reload`) | Reload `config.yml` | `itemframelock.reload` |
| `itemframelock.use` | Lock, unlock, and inspect owned item frames | `true` |
| `itemframelock.bypass` | Modify, unlock, or break any locked item frame | `op` |
| `itemframelock.reload` | Reload plugin configuration | `op` |

## Default Configuration

```yaml
# ItemFrameLock configuration

# Allow players with itemframelock.use to shift-right-click an item frame to lock or unlock it.
allow-shift-right-click: true

# Prevent explosions from breaking locked item frames.
prevent-explosion-break: true

# Prevent non-player projectiles from breaking locked item frames.
prevent-projectile-break: true

# How long (in seconds) a click-to-lock/unlock/info selection stays active after running /framelock.
pending-action-timeout-seconds: 30

# Messages use MiniMessage formatting.
messages:
  prefix: "<dark_gray>[<gold>ItemFrameLock</gold>]</dark_gray> "
  locked: "<green>Item frame locked.</green>"
  unlocked: "<yellow>Item frame unlocked.</yellow>"
  already-locked: "<red>This item frame is already locked by <white><owner></white>.</red>"
  not-locked: "<gray>This item frame is not locked.</gray>"
  not-owner: "<red>You do not own this locked item frame (owner: <white><owner></white>).</red>"
  protected: "<red>This item frame is locked by <white><owner></white>.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  reloaded: "<green>Configuration reloaded.</green>"
  mode-lock: "<aqua>Right-click an item frame within <seconds>s to lock it.</aqua>"
  mode-unlock: "<aqua>Right-click an item frame within <seconds>s to unlock it.</aqua>"
  mode-info: "<aqua>Right-click an item frame within <seconds>s to inspect it.</aqua>"
  mode-expired: "<gray>Item frame selection timed out.</gray>"
  info-locked: "<gray>Status: <green>Locked</green> | Type: <white><type></white> | Owner: <white><owner></white></gray>"
  info-unlocked: "<gray>Status: <yellow>Unlocked</yellow> | Type: <white><type></white></gray>"
  usage: "<gray>Usage: <white>/framelock <lock|unlock|info|reload></white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
