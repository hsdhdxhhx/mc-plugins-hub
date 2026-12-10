---
name: BreedTimer
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/breed-timer/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/breed-timer/BreedTimer-1.0.0.jar
summary: Check remaining breeding cooldown or baby growth time on animals with a simple click.
---
# BreedTimer

BreedTimer lets players check the remaining breeding cooldown or baby growth time on any animal by sneak-right-clicking it.

## Features

- Displays remaining breeding cooldown on adult animals (for example, `4m 32s`), or "Ready to breed" when available.
- Displays remaining time to grow up on baby animals.
- Configurable sneak requirement, interaction cancellation, and ActionBar or chat output.
- Per-player toggle command and live configuration reload.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/breedtimer toggle` | Toggle timer display for yourself | `breedtimer.use` | `true` |
| `/breedtimer reload` | Reload `config.yml` | `breedtimer.reload` | `op` |

Alias: `/bt`

## Configuration

```yaml
require-sneak: true
cancel-interact: true
display-mode: "actionbar"

messages:
  cooldown: "&eBreeding cooldown: &f{time}"
  ready: "&aReady to breed"
  growing: "&bGrowing up: &f{time}"
  not-breedable: "&7Cannot breed right now"
  toggled-on: "&aBreedTimer display enabled."
  toggled-off: "&eBreedTimer display disabled."
  reloaded: "&aBreedTimer configuration reloaded."
  no-permission: "&cYou do not have permission to use that command."
  usage: "&eUsage: /breedtimer <toggle|reload>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
