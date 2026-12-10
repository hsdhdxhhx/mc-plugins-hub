---
name: DupeGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/dupe-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/dupe-guard/DupeGuard-1.0.0.jar
summary: "Configurable protection against chested entity, piston, inventory desync, and entity interaction item dupes."
---
DupeGuard protects Paper servers against known Minecraft item duplication vectors with individually toggleable safeguards. Each protection module logs blocked attempts to the console and notifies online staff with permission.

## Features

- **Chested Entity Protection**: Blocks chested animals (donkeys, mules, llamas) from entering portals and closes open viewer inventories on death, unload, or dismount.
- **Piston Dupe Mitigation**: Prevents pistons from moving rails, carpets, TNT, and gravity blocks involved in slime/honey or portal duplication setups.
- **Inventory Desync Prevention**: Automatically closes open external inventories when a player teleports, enters a portal, or when the container chunk unloads.
- **Entity Interaction Cooldown**: Applies a configurable cooldown to item frame and armor stand interactions to block simultaneous interaction exploits.
- **Admin Logging**: Logs blocked duplication attempts to the server console and sends throttled alerts to staff.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/dupeguard status` (alias `/dg`) | Displays the active state of each protection module | `dupeguard.admin` (OP) |
| `/dupeguard reload` | Reloads `config.yml` without restarting the server | `dupeguard.reload` (OP) |
| `dupeguard.admin` | Grants access to all commands and notifications | OP |
| `dupeguard.notify` | Receives in-game alerts when a dupe attempt is blocked | OP |

## Default Configuration

```yaml
chested-entity:
  enabled: true
  block-portal: true
  close-inventory-on-death: true
  close-inventory-on-unload: true
  close-inventory-on-dismount: true

piston:
  enabled: true
  block-rail-dupe: true
  block-carpet-dupe: true
  block-gravity-block-dupe: true
  block-tnt-prime-on-move: true

inventory-desync:
  enabled: true
  close-on-teleport: true
  close-on-portal: true
  close-on-chunk-unload: true

entity-interaction:
  enabled: true
  cooldown-ms: 250
  protect-item-frames: true
  protect-armor-stands: true

logging:
  log-to-console: true
  notify-admins: true
  notify-cooldown-seconds: 3
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
