---
name: BorderGrow
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/border-grow/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/border-grow/BorderGrow-1.0.0.jar
summary: Dynamically expand or shrink the world border based on online player count.
---
# BorderGrow

BorderGrow dynamically expands and shrinks the world border based on the number of online players. The border size is calculated as `base-size + onlineCount * per-player-blocks`, clamped to an optional maximum size.

## Features

- Scales the world border automatically on player join, player quit (with a 1-tick delay), and plugin startup.
- Supports configurable base size, blocks per online player, maximum cap, and transition duration in seconds.
- Targets specific configured worlds or all loaded worlds when the list is empty.
- Provides `/bordergrow` management commands with tab completion and permission checks.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/bordergrow status` | Show online count, target size, and managed worlds | `bordergrow.status` | `true` |
| `/bordergrow update` | Recalculate and apply the world border immediately | `bordergrow.admin` | `op` |
| `/bordergrow reload` | Reload `config.yml` and update managed borders | `bordergrow.admin` | `op` |

## Configuration

```yaml
# Base world border diameter in blocks when 0 players are online.
base-size: 500.0

# Additional border diameter in blocks added per online player.
per-player-blocks: 100.0

# Maximum world border diameter in blocks (set to 0 or negative to disable the cap).
max-size: 10000.0

# Duration in seconds for the world border to transition to the new size.
# Set to 0 for an instant transition.
transition-seconds: 10

# Target world names to manage. Leave empty ([]) to manage all loaded worlds.
worlds:
  - world
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
