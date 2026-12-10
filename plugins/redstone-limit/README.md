---
name: RedstoneLimit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/redstone-limit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/redstone-limit/RedstoneLimit-1.0.0.jar
summary: Throttle high-frequency redstone clocks and updates per chunk or block on Paper 26.x servers.
---
RedstoneLimit throttles high-frequency redstone clocks and rapid redstone updates on Paper servers. It tracks redstone activity within a configurable time window per chunk or per block and caps updates once the configured limit is reached.

## Features

- Per-chunk or per-block redstone update tracking within a configurable millisecond window (`window-ms`).
- Non-destructive throttling that cancels excess current changes (`event.setNewCurrent(event.getOldCurrent())`) once `max-updates-per-window` is exceeded.
- Optional automatic block removal and item drop when updates exceed a secondary break threshold.
- Cooldown-protected notifications for online admins (`redstonelimit.notify`) and console logging.
- Live status inspection and configuration reload via `/redstonelimit`.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/redstonelimit status` (`/rl status`) | Show active scope, limits, tracked entries, and total throttled updates. | `redstonelimit.admin` |
| `/redstonelimit reload` (`/rl reload`) | Reload `config.yml` and reset tracking state. | `redstonelimit.admin` |
| `redstonelimit.admin` | Grants access to `/redstonelimit` subcommands. | `op` |
| `redstonelimit.notify` | Receives in-game alerts when redstone activity is throttled. | `op` |

## Configuration

```yaml
# RedstoneLimit configuration

# Tracking scope: "chunk" or "block"
scope: chunk

# Time window in milliseconds for counting redstone updates
window-ms: 1000

# Maximum allowed redstone updates per window before throttling
max-updates-per-window: 128

# Optional block breaking when updates exceed the break threshold
break-on-limit:
  enabled: false
  # Number of updates in a window before the offending block is broken
  threshold: 256
  # Whether the broken block drops its item naturally
  drop-item: true

# Admin notification settings (requires redstonelimit.notify)
notify:
  enabled: true
  # Minimum milliseconds between notifications for the same chunk or block
  cooldown-ms: 10000
  # Also log throttle events to the server console
  log-console: true

# Periodic cleanup interval in seconds for expired tracking entries
cleanup-interval-seconds: 30

# Worlds where redstone limiting is disabled
exempt-worlds: []
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
