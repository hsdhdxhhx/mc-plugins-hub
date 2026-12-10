---
name: PerWorldBorder
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/per-world-border/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/per-world-border/PerWorldBorder-1.0.0.jar
summary: Configure and persist independent world border settings per world on Paper 26.x servers.
---
PerWorldBorder lets you configure and persist independent world border settings for each world on your Paper server. Configured borders are applied automatically on startup and whenever a world loads.

## Features

- Independent border size, center coordinates, damage buffer, damage amount, warning distance, and warning time per world
- Automatic application on server startup and `WorldLoadEvent`
- In-game management commands with tab completion that persist directly to `config.yml`
- Zero external dependencies

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/pwb set <world> <size> [x] [z]` | Set border size and optional center coordinates | `perworldborder.command.set` |
| `/pwb center <world> <x> <z>` | Set border center coordinates | `perworldborder.command.center` |
| `/pwb info [world]` | Display border settings for a world | `perworldborder.command.info` |
| `/pwb reset <world>` | Reset a world border to vanilla defaults | `perworldborder.command.reset` |
| `/pwb reload` | Reload `config.yml` and apply borders | `perworldborder.command.reload` |

Granting `perworldborder.admin` (default: `op`) provides access to all subcommands.

## Configuration

```yaml
# PerWorldBorder configuration

# Automatically apply configured borders when a world loads
apply-on-world-load: true

# Default values used when creating new entries or missing fields
defaults:
  center-x: 0.0
  center-z: 0.0
  size: 59999968.0
  damage-buffer: 5.0
  damage-amount: 0.2
  warning-distance: 5
  warning-time: 15

# Per-world border configurations
# Add or edit world sections below, or manage them in-game with /pwb
worlds: {}
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
