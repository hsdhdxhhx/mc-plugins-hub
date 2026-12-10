---
name: LampToggle
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/lamp-toggle/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/lamp-toggle/LampToggle-1.0.0.jar
summary: Right-click redstone lamps to toggle their lit state without redstone power.
---
# LampToggle

LampToggle lets players toggle redstone lamps on or off by right-clicking them without needing levers, buttons, or redstone wiring. Manually toggled lamps stay in their chosen state and can be protected against adjacent redstone updates.

## Features

- Right-click any redstone lamp to toggle its lit state directly.
- Optional empty-hand and sneak requirements for toggling.
- Optional chunk-persisted protection so adjacent redstone updates do not override manually toggled lamps.
- Configurable toggle sound effect using Minecraft sound registry keys.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/lamptoggle reload` (`/lt reload`) | Reloads `config.yml` settings. | OP |
| `lamptoggle.use` | Allows toggling redstone lamps by right-clicking. | Everyone |
| `lamptoggle.admin` | Allows running `/lamptoggle` administration commands. | OP |

## Configuration

```yaml
# LampToggle configuration

# Require the player's main hand to be empty when right-clicking a redstone lamp.
require-empty-hand: true

# Require the player to sneak (crouch) while right-clicking a redstone lamp.
require-sneak: false

# Prevent adjacent redstone updates from overriding manually toggled lamps.
protect-manual-lamps: true

# Sound effect played when a lamp is toggled.
sound:
  enabled: true
  key: "minecraft:block.lever.click"
  volume: 0.6
  pitch: 1.0
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
