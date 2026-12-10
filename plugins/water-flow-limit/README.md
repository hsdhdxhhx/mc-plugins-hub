---
name: WaterFlowLimit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/water-flow-limit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/water-flow-limit/WaterFlowLimit-1.0.0.jar
summary: Limit water spread distance and protect rails and redstone components from water flow.
---
# WaterFlowLimit

Limit water spread distance and protect rails and redstone components from water flow.

## Features

- Cap horizontal water flow level to reduce fluid spread updates.
- Protect rails, redstone dust, repeaters, comparators, levers, and torches from washing away.
- Optional per-world filtering and minimum Y-level restriction.
- Includes /waterflowlimit status and /waterflowlimit reload commands.

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/waterflowlimit <status|reload>` | Show active limits or reload config.yml | `waterflowlimit.admin` |

## Configuration

```yaml
# WaterFlowLimit configuration
enabled: true

# Worlds where water flow limits apply (empty list = all worlds)
worlds: []

# Maximum water flow level allowed (1 to 7; lower values restrict spread distance)
max-flow-level: 4

# Prevent water from washing away rails, redstone dust, repeaters, comparators, and torches
protect-technical-blocks: true

# Minimum Y level where water is allowed to flow (-1000 = no restriction)
min-flow-y: -1000

messages:
  no-permission: "You do not have permission to use this command."
  reloaded: "WaterFlowLimit configuration reloaded."
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
