---
name: TimeLock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/time-lock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/time-lock/TimeLock-1.0.0.jar
summary: "Lock specific worlds at a fixed time of day using presets or ticks, persisted across restarts."
---
# TimeLock

Lock specific worlds at a fixed time of day on Paper 26.x servers. TimeLock persists locked worlds in `config.yml`, restores them on startup or world load, and toggles `GameRules.ADVANCE_TIME` without background tick tasks.

## Features

- Lock any world using presets (`day`, `noon`, `sunset`, `night`, `midnight`, `sunrise`) or exact ticks (`0-23999`)
- Persists world locks in `config.yml` and applies them on server startup and world load
- Cancels bed night-skip events in locked worlds and restores `GameRules.ADVANCE_TIME` on unlock or disable
- In-game commands with tab completion and hot config reloading

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/timelock set <world> <time>` | Lock a world at a preset or tick time | `timelock.set` |
| `/timelock unlock <world>` | Unlock a world and restore time progression | `timelock.unlock` |
| `/timelock list` | List all locked worlds and target times | `timelock.list` |
| `/timelock reload` | Reload `config.yml` from disk | `timelock.reload` |

Grant `timelock.admin` (default: `op`) to include all subcommand permissions.

## Configuration

```yaml
# TimeLock configuration
# Map world names to a preset (day, noon, sunset, night, midnight, sunrise) or tick (0-23999).

locked-worlds:
  # world: noon
  # world_nether: 18000
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
