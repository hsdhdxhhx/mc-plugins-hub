---
name: SlabBreak
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/slab-break/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/slab-break/SlabBreak-1.0.0.jar
summary: Break only the top or bottom half of double slabs by sneaking or toggling precision mode.
---
# SlabBreak

SlabBreak lets players break only the targeted top or bottom half of a double slab instead of both halves at once. Precision breaking works while sneaking or whenever toggled on with `/slabbreak toggle`.

## Features

- Breaks only the top or bottom half of any `Tag.SLABS` double slab using ray-traced hit coordinates.
- Drops 1 slab and damages the held tool in survival mode, or leaves the remaining half cleanly in creative mode.
- Supports both sneak-to-break and a persistent per-player `/slabbreak toggle` mode.
- Configurable ray-trace distance, sneak requirement, and MiniMessage feedback.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/slabbreak toggle` | Toggle precision slab breaking on or off for yourself. Alias: `/sb`. | `slabbreak.use` |
| `/slabbreak reload` | Reload `config.yml` from disk. | `slabbreak.reload` |
| `slabbreak.use` | Allows precision breaking of double slabs. | `true` |
| `slabbreak.reload` | Allows reloading the configuration. | `op` |

## Configuration

```yaml
# SlabBreak Configuration

settings:
  # Allow precision slab breaking while sneaking.
  crouch-to-break: true
  # Maximum ray-trace distance in blocks when detecting the targeted slab half.
  ray-trace-distance: 6.0

messages:
  prefix: "<gray>[<gold>SlabBreak</gold>]</gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  usage: "<yellow>Usage: /slabbreak <toggle|reload></yellow>"
  toggle-enabled: "<green>Precision slab breaking enabled.</green>"
  toggle-disabled: "<yellow>Precision slab breaking disabled.</yellow>"
  reloaded: "<green>Configuration reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
