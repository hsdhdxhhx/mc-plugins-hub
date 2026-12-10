---
name: EntityLimiter
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/entity-limiter/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/entity-limiter/EntityLimiter-1.0.0.jar
summary: Lightweight per-chunk entity and mob limiter for Paper 26.x with per-type caps and configurable exemptions.
---
EntityLimiter is a lightweight, zero-dependency Paper plugin that caps the number of entities and mobs allowed in each chunk. It enforces per-type and total chunk limits on spawn, chunk load, and an optional periodic schedule.

## Features

- Per-chunk default limit, optional total chunk cap, and per-entity-type limits resolved through `Registry.ENTITY_TYPE`.
- Enforcement on `CreatureSpawnEvent`, `EntitiesLoadEvent`, and a configurable periodic task across loaded chunks.
- Configurable exemptions for named entities, tamed animals, leashed entities, and specific spawn reasons such as `SPAWNER_EGG`.
- Admin command `/entitylimiter <check|purge|reload>` with tab completion and per-world disable support.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/entitylimiter check` | Inspect tracked entity counts in the current chunk or all loaded chunks | `entitylimiter.admin` | `op` |
| `/entitylimiter purge` | Remove excess tracked entities across all loaded chunks | `entitylimiter.admin` | `op` |
| `/entitylimiter reload` | Reload `config.yml` and update periodic check settings | `entitylimiter.admin` | `op` |

## Default Configuration

```yaml
# EntityLimiter Configuration

# Default maximum count per entity type in a single chunk.
# Set to -1 to disable the default per-type limit.
default-limit: 32

# Optional maximum total count of all tracked entities in a single chunk.
# Set to -1 to disable the total chunk cap.
total-chunk-limit: -1

# When true, only LivingEntity instances (excluding players) are counted unless
# an entity type is explicitly configured under entity-limits.
only-living-entities: true

# Per-EntityType limits using Minecraft registry keys (lowercase).
entity-limits:
  villager: 16
  iron_golem: 8
  zombie: 24
  skeleton: 24
  creeper: 16
  spider: 16
  cow: 20
  pig: 20
  sheep: 20
  chicken: 20

# Entities matching any enabled exemption are never counted or removed.
exemptions:
  named: true
  tamed: true
  leashed: true
  spawn-reasons:
    - SPAWNER_EGG
    - CUSTOM
    - COMMAND

# Triggers for enforcing chunk limits.
enforcement:
  on-creature-spawn: true
  on-entities-load: true
  # Periodic check interval in ticks (600 ticks = 30 seconds). Set <= 0 to disable.
  periodic-check-interval-ticks: 600

# Worlds where EntityLimiter will not enforce limits.
disabled-worlds: []
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
