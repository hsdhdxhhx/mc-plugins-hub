---
name: CmdBlocker
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/cmd-blocker/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/cmd-blocker/CmdBlocker-1.0.0.jar
summary: "Block specified commands, hide them from tab completion, and manage the list in-game on Paper 26.1-26.4."
---
# CmdBlocker

CmdBlocker blocks specified commands and hides them from tab completion for players without bypass permission. It is a lightweight, zero-dependency plugin for Paper 26.x servers.

## Features

- Blocks configured commands case-insensitively, including `namespace:command` variants.
- Cancels execution in `PlayerCommandPreprocessEvent` and sends a configurable deny message.
- Hides blocked commands from tab completion in `PlayerCommandSendEvent`, with an option to hide all namespaced commands containing `:`.
- Supports adding, removing, listing, and reloading blocked commands in-game and saving changes to `config.yml`.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/cmdblocker add <command>` | Add a command to the blocked list and save config | `cmdblocker.admin` |
| `/cmdblocker remove <command>` | Remove a command from the blocked list and save config | `cmdblocker.admin` |
| `/cmdblocker list` | List all currently blocked commands | `cmdblocker.admin` |
| `/cmdblocker reload` | Reload `config.yml` from disk | `cmdblocker.admin` |
| `cmdblocker.admin` | Access to `/cmdblocker` management subcommands | `op` |
| `cmdblocker.bypass` | Bypass command blocking and tab-completion filtering | `op` |

## Configuration

```yaml
# Message sent when a player without cmdblocker.bypass runs a blocked command.
# Leave empty ("") to suppress the message. Supports '&' color codes.
deny-message: "&cYou do not have permission to use this command."

# Hide all namespaced commands (containing ':') from tab completion for players without cmdblocker.bypass.
# Blocked commands and their namespaced variants are always hidden regardless of this setting.
hide-namespaced-commands: false

# List of commands to block (without leading '/').
# Matching is case-insensitive and also blocks namespace:command variants.
blocked-commands:
  - pl
  - plugins
  - ver
  - version
  - about
  - "?"
  - help
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
