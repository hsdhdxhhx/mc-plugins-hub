---
name: PortalLink
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/portal-link/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/portal-link/PortalLink-1.0.0.jar
summary: Custom portal linking between worlds with configurable coordinate scales and fixed destination targets.
---
PortalLink lets server administrators link Nether and End portals between specific worlds with configurable coordinate scale ratios or fixed destination coordinates. It supports both player and entity portal travel with live in-game management commands.

## Features

- Link any source world to any destination world for Nether, End, or all portal types.
- Configure custom X/Z coordinate scale multipliers (such as `0.125` for 8:1, `8.0` for 1:8, or `1.0` for 1:1) with optional bidirectional reverse routing.
- Define named source-region portals or fixed target coordinates for direct hub and custom world teleportation.
- Route non-player entities through custom portal links when `link-entities` is enabled.
- Manage, inspect, and reload portal links in-game with `/portallink` and tab completion.

## Commands and Permissions

| Command / Permission | Description | Default |
|---|---|---|
| `/portallink list` | List all configured portal links | `op` (`portallink.admin`) |
| `/portallink add <name> <from> <to> [scale] [type] [bidirectional]` | Add a scaled world-to-world portal link | `op` (`portallink.admin`) |
| `/portallink addfixed <name> <from> <to> <x> <y> <z> [type]` | Add a fixed-destination portal link | `op` (`portallink.admin`) |
| `/portallink remove <name>` | Remove a configured portal link | `op` (`portallink.admin`) |
| `/portallink info <name>` | View details for a portal link | `op` (`portallink.admin`) |
| `/portallink reload` | Reload `config.yml` from disk | `op` (`portallink.admin`) |
| `portallink.admin` | Access all `/portallink` subcommands | `op` |
| `portallink.use` | Travel through custom-linked portals | `true` |

Alias: `/plink`

## Default Configuration

```yaml
# PortalLink configuration

# Whether non-player entities (mobs, items, minecarts) also use custom portal links.
link-entities: true

# Default search and creation radii for scaled portal links.
default-search-radius: 128
default-creation-radius: 16

# Log portal link resolutions to console for troubleshooting.
debug: false

links: {}

messages:
  prefix: "<gray>[<aqua>PortalLink</aqua>]</gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  reloaded: "<green>Configuration reloaded. Loaded <white>{count}</white> portal link(s).</green>"
  list-empty: "<yellow>No portal links are configured.</yellow>"
  list-header: "<aqua>Configured Portal Links (<white>{count}</white>):</aqua>"
  list-entry: "<gray>-</gray> <white>{name}</white><gray>: {from} -> {to} ({type}, {mode})</gray>"
  added: "<green>Added portal link <white>{name}</white> ({from} -> {to}).</green>"
  removed: "<green>Removed portal link <white>{name}</white>.</green>"
  not-found: "<red>Portal link <white>{name}</white> was not found.</red>"
  already-exists: "<red>Portal link <white>{name}</white> already exists.</red>"
  world-not-found: "<red>World <white>{world}</white> is not loaded.</red>"
  invalid-number: "<red>Invalid number: <white>{value}</white>.</red>"
  invalid-type: "<red>Invalid portal type <white>{value}</white>. Use NETHER, END, or ANY.</red>"
  usage: "<yellow>Usage: /portallink <list|add|addfixed|remove|info|reload></yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
