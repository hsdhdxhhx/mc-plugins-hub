---
name: CraftCmd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/craft-cmd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/craft-cmd/CraftCmd-1.0.0.jar
summary: Open a virtual crafting table with /craft on Paper 26.1+ servers.
---
CraftCmd lets players open a virtual 3x3 crafting table from anywhere using `/craft` (or `/wb` and `/workbench`). It is a lightweight, zero-dependency plugin built for Paper 26.x servers.

## Features

- Opens a native virtual crafting table with `/craft`, `/wb`, or `/workbench`.
- Configurable MiniMessage feedback and optional open sound in `config.yml`.
- Reload configuration in-game with `/craft reload` and tab completion.
- Built on Paper's `MenuType.CRAFTING` API with no external dependencies.

## Commands & Permissions

| Command | Aliases | Description | Permission | Default |
| --- | --- | --- | --- | --- |
| `/craft` | `/wb`, `/workbench` | Open a virtual crafting table | `craftcmd.use` | `true` |
| `/craft reload` | `/wb reload`, `/workbench reload` | Reload `config.yml` | `craftcmd.reload` | `op` |

## Default Configuration

```yaml
# CraftCmd Configuration

sound:
  enabled: true
  type: "minecraft:ui.button.click"
  volume: 0.6
  pitch: 1.0

messages:
  opened: ""
  reloaded: "<green>CraftCmd configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>Only players can run this command.</red>"
  usage: "<red>Usage: /craft [reload]</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
