---
name: InvisFrame
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/invis-frame/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/invis-frame/InvisFrame-1.0.0.jar
summary: Toggle item frame invisibility with crouch-click or a simple command on Paper 26.x.
---
# InvisFrame

InvisFrame is a lightweight Paper plugin that lets players toggle visibility on normal and glow item frames. Players can crouch and right-click a frame or use `/invisframe` while looking at one.

## Features

- Toggle invisibility on both regular item frames and glow item frames via crouch + right-click or command.
- Configurable item requirement for crouch-clicking: any hand (`NONE`), empty hand (`EMPTY_HAND`), or shears (`SHEARS`).
- Automatically restores visibility to empty invisible frames when their item is removed.
- Optional item-in-frame check before hiding a frame, plus toggle sound effects.
- MiniMessage formatting for all plugin messages and live config reloading.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/invisframe <toggle\|on\|off>` | Toggle, hide (`on`), or show (`off`) the targeted item frame. Aliases: `/if`, `/iframe`. | `invisframe.use` |
| `/invisframe reload` | Reload `config.yml` from disk. | `invisframe.reload` |
| `invisframe.use` | Allows toggling item frame invisibility. | `true` |
| `invisframe.reload` | Allows reloading the configuration. | `op` |

## Configuration

```yaml
# InvisFrame Configuration

interaction:
  # Allow toggling invisibility by crouching and right-clicking an item frame.
  crouch-right-click: true
  # Item requirement for crouch + right-click: NONE, EMPTY_HAND, or SHEARS.
  require-item: NONE
  # Apply to glow item frames in addition to regular item frames.
  allow-glow-frames: true
  # Require the item frame to already hold an item before making it invisible.
  require-item-in-frame: false
  # Make an invisible item frame visible again when its item is removed.
  reveal-when-emptied: true
  # Play a subtle sound when toggling an item frame.
  play-sound: true

messages:
  prefix: "<gray>[<aqua>InvisFrame</aqua>]</gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  usage: "<yellow>Usage: /invisframe <toggle|on|off|reload></yellow>"
  no-target-frame: "<red>Look at an item frame within 5 blocks.</red>"
  glow-disabled: "<red>Glow item frames are disabled in the configuration.</red>"
  frame-empty-required: "<red>Place an item in the frame before making it invisible.</red>"
  toggled-invisible: "<green>Item frame is now invisible.</green>"
  toggled-visible: "<yellow>Item frame is now visible.</yellow>"
  already-invisible: "<gray>That item frame is already invisible.</gray>"
  already-visible: "<gray>That item frame is already visible.</gray>"
  reloaded: "<green>Configuration reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
