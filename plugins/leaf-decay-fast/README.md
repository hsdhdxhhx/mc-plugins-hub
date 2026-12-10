---
name: LeafDecayFast
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/leaf-decay-fast/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/leaf-decay-fast/LeafDecayFast-1.0.0.jar
summary: "Accelerate decay of disconnected leaves when logs are chopped, using Paper Tag.LOGS and Tag.LEAVES."
---
# LeafDecayFast

Accelerate decay of disconnected leaves when logs are chopped, using Paper Tag.LOGS and Tag.LEAVES.

## Features

- Supports all vanilla wood and leaf types via Tag.LOGS and Tag.LEAVES, including Pale Oak.
- Preserves player-placed persistent leaves and leaves connected to logs.
- Configurable tick delay, scan radius, batch limit, and break particles.
- Includes /leafdecayfast reload command.

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/leafdecayfast reload` | Reload config.yml settings | `leafdecayfast.admin` |

## Configuration

```yaml
# LeafDecayFast configuration
enabled: true

# Delay in ticks before starting rapid decay after a log or leaf breaks
decay-delay-ticks: 4

# Search radius around broken logs or decaying leaves
search-radius: 5

# Maximum number of leaves decayed per batch
max-leaves-per-batch: 64

# Play leaf break particles when decaying
play-particles: true

messages:
  no-permission: "You do not have permission to use this command."
  reloaded: "LeafDecayFast configuration reloaded."
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
