---
name: ChunkWarn
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chunk-warn/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chunk-warn/ChunkWarn-1.0.0.jar
summary: Lightweight Paper plugin that alerts admins when loaded chunks exceed entity or block entity limits.
---
ChunkWarn periodically scans loaded chunks on Paper servers for high entity and block entity counts. When a chunk exceeds the configured threshold, it alerts online administrators and the server console with exact coordinates and a breakdown of the most common types.

## Features
- Scheduled scanning of loaded chunks for entity and block entity (tile entity) counts.
- Detailed warnings showing world name, chunk coordinates, block center coordinates, totals, and top entity types.
- Per-chunk warning cooldown to prevent repeated alerts in chat and logs.
- On-demand `/chunkwarn top` command to list the most populated loaded chunks.
- Configurable world and entity type exclusions without external dependencies.

## Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/chunkwarn scan` | Run an immediate scan of all loaded chunks and list any exceeding thresholds. | `chunkwarn.admin` |
| `/chunkwarn top [limit]` | Show the top loaded chunks sorted by entity count. | `chunkwarn.admin` |
| `/chunkwarn reload` | Reload `config.yml` and restart the scan task. | `chunkwarn.admin` |

## Permissions

| Permission | Description | Default |
| --- | --- | --- |
| `chunkwarn.notify` | Receive automatic chunk warning messages. | `op` |
| `chunkwarn.admin` | Use `/chunkwarn` subcommands (`scan`, `top`, `reload`). | `op` |

## Configuration

```yaml
# ChunkWarn configuration

# How often to scan loaded chunks (in seconds). Minimum 5 seconds.
scan-interval-seconds: 60

# Minimum entities in a single loaded chunk to trigger a warning. Set to -1 to disable.
entity-threshold: 100

# Minimum block entities (hoppers, chests, furnaces, etc.) in a single loaded chunk to trigger a warning. Set to -1 to disable.
tile-entity-threshold: 64

# Cooldown (in seconds) before warning again for the same chunk.
cooldown-seconds: 300

# Maximum number of top entity types to display per chunk warning.
top-types-limit: 3

# Maximum number of chunks to display in /chunkwarn top.
top-chunks-limit: 10

# Whether to log warnings to the server console.
log-to-console: true

# World names to exclude from automatic scans and /chunkwarn top.
ignored-worlds: []

# Entity type keys (e.g. "item" or "minecraft:experience_orb") to exclude from entity counts.
ignored-entities: []
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
