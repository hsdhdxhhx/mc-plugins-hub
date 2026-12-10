---
name: TreasureHunt
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/treasure-hunt/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/treasure-hunt/TreasureHunt-1.0.0.jar
summary: "Randomly spawns treasure chests with configurable loot, particle beacons, and finder announcements."
---
# TreasureHunt

A lightweight treasure chest event plugin for Paper 26.x servers. Spawns a loot chest at a random surface location within a configured radius and marks it with particles.

## Features
- Random surface chest placement within a configurable radius
- Configurable loot list using standard Minecraft item names
- Periodic particle beacon above unclaimed chests
- Coordinate lookup command and automatic expiration timer

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/treasurehunt locate` | Show the active chest coordinates | `treasurehunt.use` |
| `/treasurehunt start` | Spawn a new treasure chest | `treasurehunt.admin` |
| `/treasurehunt stop` | Remove the active chest | `treasurehunt.admin` |
| `/treasurehunt reload` | Reload `config.yml` | `treasurehunt.admin` |

## Configuration

```yaml
hunt:
  world: "world"
  spawn-radius: 300
  expire-seconds: 600

loot:
  - "diamond:3"
  - "emerald:6"
  - "golden_apple:2"
  - "iron_ingot:12"

messages:
  prefix: "&6[TreasureHunt] &r"
  hunt-started: "&aA treasure chest spawned at &f%x%, %y%, %z% &7in &f%world%&a!"
  chest-claimed: "&6%player% &afound the treasure chest!"
  hunt-expired: "&eThe treasure chest vanished unclaimed."
  hunt-stopped: "&eTreasureHunt stopped."
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
