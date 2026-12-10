---
name: FireSpreadOff
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/fire-spread-off/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/fire-spread-off/FireSpreadOff-1.0.0.jar
summary: "Prevent fire spread, block burning, and natural ignition across configured worlds."
---
# FireSpreadOff

Prevent fire spread, block burning, and natural ignition across configured worlds.

## Features

- Block fire and soul fire spread to adjacent blocks.
- Prevent blocks from burning away while keeping decorative fire lit.
- Optional toggles for lava and lightning ignition.
- Per-world filtering and /firespreadoff reload support.

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/firespreadoff <status|reload>` | Show active rules or reload config.yml | `firespreadoff.admin` |

## Configuration

```yaml
# FireSpreadOff configuration
enabled: true

# Worlds where fire spread prevention is active (empty list = all worlds)
worlds: []

# Prevent fire from spreading to adjacent blocks
prevent-spread: true

# Prevent blocks from being destroyed by fire
prevent-burn: true

# Prevent natural fire ignition from lava, lightning, and spread
prevent-lava-ignite: true
prevent-lightning-ignite: true

messages:
  no-permission: "You do not have permission to use this command."
  reloaded: "FireSpreadOff configuration reloaded."
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
