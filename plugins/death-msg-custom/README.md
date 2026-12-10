---
name: DeathMsgCustom
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/death-msg-custom/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/death-msg-custom/DeathMsgCustom-1.0.0.jar
summary: Customizable MiniMessage death messages by damage cause and killer for Paper 26.x.
---
# DeathMsgCustom

A lightweight Paper 26.x plugin for customizing player death messages using MiniMessage templates.

## Features
- Maps damage causes and PvP kills to configurable MiniMessage template pools.
- Supports `<player>`, `<killer>`, `<weapon>` (with item hover tooltip), `<cause>`, and `<world>` placeholders.
- Optional same-world-only death message broadcasting.
- Players can toggle death message visibility with `/deathmsg toggle`.
- Reload configuration at runtime with `/deathmsg reload`.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/deathmsg toggle` | Toggle personal death message visibility | `deathmsgcustom.toggle` | `true` |
| `/deathmsg reload` | Reload `config.yml` | `deathmsgcustom.admin` | `op` |

## Default Configuration

```yaml
# DeathMsgCustom configuration
enabled: true
same-world-only: false

# Placeholders: <player>, <killer>, <weapon>, <cause>, <world>
pvp-messages:
  - "<red><player></red> <gray>was defeated by</gray> <yellow><killer></yellow> <gray>using</gray> <aqua><weapon></aqua>"
  - "<red><player></red> <gray>could not survive</gray> <yellow><killer></yellow>"

causes:
  fall:
    - "<red><player></red> <gray>fell from a high place in</gray> <white><world></white>"
  lava:
    - "<red><player></red> <gray>tried to swim in lava</gray>"
  drowning:
    - "<red><player></red> <gray>ran out of air</gray>"
  void:
    - "<red><player></red> <gray>fell into the void</gray>"
  fire:
    - "<red><player></red> <gray>burned to ashes</gray>"
  fire_tick:
    - "<red><player></red> <gray>burned to ashes</gray>"
  entity_attack:
    - "<red><player></red> <gray>was slain by</gray> <yellow><killer></yellow>"
  projectile:
    - "<red><player></red> <gray>was shot by</gray> <yellow><killer></yellow>"
  default:
    - "<red><player></red> <gray>died (<cause>)</gray>"

messages:
  reloaded: "<green>DeathMsgCustom configuration reloaded.</green>"
  toggled-on: "<green>Death messages are now visible to you.</green>"
  toggled-off: "<yellow>Death messages are now hidden for you.</yellow>"
  player-only: "<red>Only players can use this command.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<yellow>Usage: /deathmsg <toggle|reload></yellow>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
