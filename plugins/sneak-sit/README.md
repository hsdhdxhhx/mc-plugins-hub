---
name: SneakSit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sneak-sit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sneak-sit/SneakSit-1.0.0.jar
summary: "Lightweight plugin that lets players sneak and right-click slabs, stairs, and carpets to sit."
---
SneakSit lets players sit on slabs, stairs, and carpets by sneaking and right-clicking. It has zero external dependencies and cleans up seat entities automatically.

## Features

- Sit on slabs, stairs, and wool carpets using sneak + right-click.
- Automatically orients players when sitting on stairs.
- Cleans up seat entities on dismount, quit, death, block break, and server shutdown.
- Per-player `/sneaksit` toggle and configurable block, hand, and distance rules.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/sneaksit` | Toggle sitting on blocks for yourself | `sneaksit.use` | `true` |
| `/sneaksit reload` | Reload `config.yml` | `sneaksit.reload` | `op` |

## Configuration

```yaml
# SneakSit configuration

# Block types players can sit on
blocks:
  slabs: true
  stairs: true
  carpets: true

# Interaction rules
require-empty-hand: true
require-space-above: true
prevent-occupied: true
max-distance: 4.5

# Fine-tune vertical seat placement (in blocks)
seat-y-offset: 0.0

# Messages (supports & color codes)
messages:
  prefix: "&8[&eSneakSit&8] "
  toggle-enabled: "&aSitting enabled."
  toggle-disabled: "&cSitting disabled."
  occupied: "&eSomeone is already sitting there."
  reloaded: "&aConfiguration reloaded."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can toggle sitting."
  usage: "&eUsage: /sneaksit [reload]"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
