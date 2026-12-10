---
name: CmdCooldown
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/cmd-cooldown/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/cmd-cooldown/CmdCooldown-1.0.0.jar
summary: "Lightweight, zero-dependency command cooldown manager for Paper 26.x with per-command overrides and bypass permissions."
---
CmdCooldown is a lightweight, zero-dependency Paper plugin that adds configurable cooldowns to any server command. It supports base commands, argument prefixes, namespace prefixes, bypass permissions, and runtime management.

## Features

- Configure a global default cooldown and per-command cooldown overrides in seconds.
- Match base commands, multi-word argument prefixes (such as `warp spawn`), and plugin namespace prefixes.
- Support global (`cmdcooldown.bypass`) and per-command (`cmdcooldown.bypass.<cmd>`) bypass permissions.
- Customize the cooldown notice message with `{time}` and `{command}` placeholders.
- Clear active player cooldowns on demand and automatically remove expired records when players disconnect.

## Commands

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/cmdcooldown set <command> <seconds>` | Set a cooldown in seconds for a command | `cmdcooldown.admin` |
| `/cmdcooldown remove <command>` | Remove a configured command cooldown | `cmdcooldown.admin` |
| `/cmdcooldown clear <player> [command]` | Clear all or a specific active cooldown for a player | `cmdcooldown.admin` |
| `/cmdcooldown list` | List the default cooldown and all configured rules | `cmdcooldown.admin` |
| `/cmdcooldown reload` | Reload `config.yml` from disk | `cmdcooldown.admin` |

## Permissions

| Permission | Description | Default |
| :--- | :--- | :--- |
| `cmdcooldown.admin` | Access `/cmdcooldown` management commands | `op` |
| `cmdcooldown.bypass` | Bypass all command cooldowns | `false` |
| `cmdcooldown.bypass.<cmd>` | Bypass cooldown for a specific command (spaces replaced with `_`) | `false` |

## Configuration

```yaml
# CmdCooldown Configuration

# Default cooldown in seconds applied to any command without a specific rule.
# Set to 0 to disable the global default cooldown.
default-cooldown: 0

# Message sent to players when a command is on cooldown.
# Placeholders: {time} (remaining seconds), {command} (matched command)
# Supports legacy '&' color codes.
cooldown-message: "&cPlease wait {time}s before using /{command} again."

# Per-command cooldowns in seconds.
# Supports base commands, argument prefixes (e.g., "warp spawn"), and namespace prefixes.
# Set a value to 0 to exempt a specific command when default-cooldown is enabled.
cooldowns:
  warp: 5
  tpa: 10
  warp spawn: 3
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
