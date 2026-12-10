---
name: ChunkPregen
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/chunk-pregen/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/chunk-pregen/ChunkPregen-1.0.0.jar
summary: "Asynchronous Paper 26.x chunk pre-generator with spiral pattern, MSPT/TPS throttling, and resume support."
---
ChunkPregen is a lightweight asynchronous chunk pre-generator for Paper 26.x servers. It generates chunks in a deterministic spiral pattern around a center coordinate with configurable rate limits, MSPT/TPS throttling, and persistent resume support.

## Features

- Asynchronous chunk generation via Paper's `getChunkAtAsync` API
- Configurable chunks-per-tick rate and maximum in-flight request cap
- Automatic throttling based on server MSPT and 1-minute TPS thresholds
- Deterministic outward spiral pattern with `state.yml` persistence for pause and resume
- Actionbar and console progress reporting

## Commands & Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/pregen start <world> <radius> [centerX] [centerZ]` | Start chunk pre-generation (radius in blocks) | `chunkpregen.command.start` |
| `/pregen pause` | Pause the active pre-generation task | `chunkpregen.command.pause` |
| `/pregen resume` | Resume a paused pre-generation task | `chunkpregen.command.resume` |
| `/pregen cancel` | Cancel the active task and clear saved state | `chunkpregen.command.cancel` |
| `/pregen status` | Display progress, rate, MSPT, and TPS | `chunkpregen.command.status` |
| `/pregen reload` | Reload `config.yml` settings | `chunkpregen.command.reload` |

Granting `chunkpregen.admin` (default: `op`) provides access to all subcommands. Players with `chunkpregen.notify` receive actionbar progress updates.

## Configuration

```yaml
# ChunkPregen configuration

# Maximum number of chunk generation requests dispatched per tick
chunks-per-tick: 4

# Maximum number of concurrent in-flight async chunk requests
max-in-flight: 16

# Pause dispatching new chunks when average MSPT exceeds this value (0 to disable)
mspt-threshold: 45.0

# Pause dispatching new chunks when 1-minute TPS drops below this value (0 to disable)
tps-threshold: 18.0

# Interval in seconds for progress reporting (actionbar and console)
report-interval-seconds: 5

# Send actionbar progress updates to online players with chunkpregen.notify
actionbar-notifications: true

# Log periodic progress updates to the server console
console-progress-logs: true

# Save task progress to state.yml every N completed chunks
save-state-interval-chunks: 250

# Automatically resume an unpaused task from state.yml on server startup
auto-resume-on-startup: false
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
