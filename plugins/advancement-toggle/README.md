---
name: AdvancementToggle
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/advancement-toggle/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/advancement-toggle/AdvancementToggle-1.0.0.jar
summary: Suppress or filter advancement broadcast spam by frame type or world on Paper 26.x.
---
# AdvancementToggle

A lightweight Paper 26.x plugin to reduce advancement chat spam by filtering frame types, worlds, or personal broadcasts.

## Features
- Three filter modes: `all` (hide everything), `tasks` (hide normal tasks while keeping goals and challenges), and `none`.
- Per-world suppression list in `config.yml`.
- Players can toggle their own advancement announcements with `/advancementtoggle`.
- Runtime mode switching and configuration reload via `/advancementtoggle mode` and `/advancementtoggle reload`.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/advancementtoggle` | Toggle your own advancement broadcasts | `advancementtoggle.use` | `true` |
| `/advancementtoggle mode <all\|tasks\|none>` | Set the server filter mode | `advancementtoggle.admin` | `op` |
| `/advancementtoggle reload` | Reload `config.yml` | `advancementtoggle.admin` | `op` |

## Default Configuration

```yaml
# AdvancementToggle configuration
# mode:
#   all   - hide all advancement announcements
#   tasks - hide normal TASK advancements, keep GOAL and CHALLENGE announcements
#   none  - allow all advancement announcements
mode: "tasks"

# Optional list of world names where advancements are always hidden
disabled-worlds: []

messages:
  toggled-on: "<green>Your advancement announcements are now enabled.</green>"
  toggled-off: "<yellow>Your advancement announcements are now hidden.</yellow>"
  mode-set: "<green>Advancement filter mode set to:</green> <white><mode></white>"
  invalid-mode: "<red>Invalid mode. Use: all, tasks, or none.</red>"
  reloaded: "<green>AdvancementToggle configuration reloaded.</green>"
  player-only: "<red>Only players can use this command.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<yellow>Usage: /advancementtoggle [mode <all|tasks|none>|reload]</yellow>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
