---
name: LavaGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/lava-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/lava-guard/LavaGuard-1.0.0.jar
summary: Warns players with an actionbar message and sound before they step into or approach nearby lava.
---
LavaGuard warns players with an actionbar message and sound when they walk toward or approach nearby lava. It helps prevent accidental lava deaths during mining and Nether exploration without modifying gameplay mechanics.

## Features

- Detects nearby lava within configurable horizontal and vertical radii
- Triggers alerts via Adventure MiniMessage actionbar text and sound
- Configurable cooldown, approach-only detection, and Creative/Spectator/Fire Resistance bypass
- Per-player alert toggle and live configuration reload

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/lavaguard [toggle\|on\|off]` | Toggle or set personal lava proximity alerts (alias: `/lg`) | `lavaguard.toggle` (true) |
| `/lavaguard reload` | Reload `config.yml` from disk | `lavaguard.reload` (op) |
| `lavaguard.notify` | Receive lava proximity warnings | `true` |
| `lavaguard.toggle` | Use `/lavaguard` to toggle personal alerts | `true` |
| `lavaguard.reload` | Use `/lavaguard reload` | `op` |

## Default Configuration

```yaml
# LavaGuard configuration

enabled: true

detection:
  horizontal-radius: 3
  vertical-radius: 2
  only-when-approaching: true
  ignore-creative-and-spectator: true
  ignore-fire-resistance: true

cooldown-ms: 2000

warning:
  actionbar: "<red><bold>Warning:</bold> Lava nearby!</red>"
  sound:
    enabled: true
    key: "minecraft:block.note_block.pling"
    volume: 0.8
    pitch: 1.2
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
