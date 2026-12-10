---
name: ToolWarn
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/tool-warn/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/tool-warn/ToolWarn-1.0.0.jar
summary: "Warns players via actionbar, chat, or sound when tools, weapons, or armor drop below a durability threshold."
---
ToolWarn monitors tools, weapons, and armor durability in real time and alerts players via actionbar, chat, or sound when remaining durability falls below a configured threshold.

## Features
- Supports both fixed durability thresholds and percentage-based thresholds.
- Independent alert channels for actionbar, chat messages, and sound effects using MiniMessage formatting.
- Configurable per-player cooldown to prevent alert spam during mining or combat.
- Category toggles for tools, weapons, armor, and other damageable items, plus a persistent per-player toggle command.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/toolwarn toggle` | Toggle personal durability warnings | `toolwarn.toggle` | `true` |
| `/toolwarn status` | View current warning settings and toggle state | `toolwarn.use` | `true` |
| `/toolwarn reload` | Reload `config.yml` | `toolwarn.admin` | `op` |
| - | Receive durability warnings | `toolwarn.use` | `true` |

## Configuration

```yaml
enabled: true
threshold: 15
percent-threshold: 10.0
cooldown-seconds: 5
monitor:
  tools: true
  weapons: true
  armor: true
  other: true
alerts:
  actionbar: true
  chat: false
  sound: true
  sound-key: "block.note_block.pling"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
