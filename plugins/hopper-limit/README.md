---
name: HopperLimit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/hopper-limit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/hopper-limit/HopperLimit-1.0.0.jar
summary: Enforces a configurable maximum number of hoppers per chunk with world exemptions and bypass permissions.
---
HopperLimit enforces a configurable maximum number of hoppers per chunk on Paper servers. It cancels hopper placement when the chunk limit is reached to help keep tile entity counts predictable.

## Features

- Configurable per-chunk hopper limit (`max-hoppers-per-chunk`)
- World exemption list for creative or spawn worlds
- Bypass permission (`hopperlimit.bypass`) for staff or builders
- Live chunk inspection with `/hopperlimit check` and config reloading with `/hopperlimit reload`

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/hopperlimit check` (`/hl check`) | Check the hopper count in your current chunk | `hopperlimit.check` (`true`) |
| `/hopperlimit reload` (`/hl reload`) | Reload `config.yml` from disk | `hopperlimit.admin` (`op`) |
| `hopperlimit.bypass` | Bypass the per-chunk hopper placement limit | `op` |
| `hopperlimit.admin` | Grants `hopperlimit.check` and `hopperlimit.bypass` | `op` |

## Configuration

```yaml
# Maximum number of hoppers allowed in a single chunk.
max-hoppers-per-chunk: 32

# Worlds where the hopper limit is not enforced.
exempt-worlds: []

# Messages use MiniMessage formatting.
messages:
  limit-reached: "<red>This chunk has reached the hopper limit (<current>/<max>).</red>"
  chunk-status: "<gray>Hoppers in this chunk: <white><current>/<max></white></gray>"
  chunk-status-exempt: "<gray>Hoppers in this chunk: <white><current></white> <yellow>(world exempt)</yellow></gray>"
  reloaded: "<green>HopperLimit configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>This subcommand can only be run by a player.</red>"
  usage: "<gray>Usage: <white>/hopperlimit <check|reload></white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
