---
name: SpawnerCampGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/spawner-camp-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/spawner-camp-guard/SpawnerCampGuard-1.0.0.jar
summary: "Prevent spawner camping and AFK mob farms with per-spawner caps, movement checks, and drop scaling."
---
# SpawnerCampGuard

SpawnerCampGuard prevents spawner camping and AFK mob farm abuse on Paper servers using configurable mob caps, player movement checks, and spawner-mob drop scaling.

## Features

- Per-spawner radius and per-chunk mob caps checked on `SpawnerSpawnEvent`.
- Anti-camp AFK detection that pauses spawns when nearby players remain stationary too long or exceed consecutive stationary spawn limits.
- `PersistentDataContainer` tagging for spawner-spawned mobs with configurable XP multipliers, item drop chances, and player-kill requirements.
- Entity type exemptions via Minecraft registry keys and a bypass permission for staff or testing.
- Runtime configuration reload and live spawn/block statistics via `/spawnercampguard`.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/spawnercampguard reload` | Reload `config.yml` without restarting | `spawnercampguard.reload` |
| `/spawnercampguard stats` | View allowed and blocked spawn counts | `spawnercampguard.admin` |
| `/spawnercampguard status` | Alias for `stats` | `spawnercampguard.admin` |
| `spawnercampguard.admin` | Access all plugin commands | `op` |
| `spawnercampguard.reload` | Permission to run the `reload` subcommand | `op` |
| `spawnercampguard.bypass` | Exempt nearby spawners from AFK and stationary checks | `false` |

Aliases: `/scg`, `/spawnerguard`

## Configuration

```yaml
# SpawnerCampGuard configuration

mob-cap:
  per-spawner-enabled: true
  per-spawner-max: 8
  spawner-radius: 16.0
  per-chunk-enabled: true
  per-chunk-max: 24
  match-entity-type: true
  count-only-spawner-mobs: false

anti-camp:
  enabled: true
  activation-radius: 16.0
  afk-threshold-seconds: 120
  min-move-distance: 0.5
  block-when-all-nearby-afk: true
  max-consecutive-spawns-while-stationary: 6
  respect-bypass-permission: true

drops:
  enabled: true
  xp-multiplier: 0.5
  item-drop-chance: 1.0
  require-player-kill: true

exempt-entities: []
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
