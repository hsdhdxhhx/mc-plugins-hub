---
name: ElevatorBlock
version: 1.0.0
mc: 1.21.x
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/elevator-block/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/elevator-block/ElevatorBlock-1.0.0.jar
summary: Jump to go up and sneak to go down between matching elevator blocks with safety checks.
---
A Paper plugin that turns configured blocks into vertical elevators. Players jump on an elevator block to move up and sneak to move down to the next matching block in the same X/Z column.

## Features

- Jump on an elevator block to teleport up to the next elevator block in the same column.
- Sneak on an elevator block to teleport down to the next elevator block below.
- Verifies two passable, non-liquid blocks above the destination block to prevent suffocation.
- Configurable elevator block list, vertical search range, cooldown, sound toggle, block matching rule, and disabled worlds.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/elevatorblock reload` | Reloads `config.yml`. | OP |
| `elevatorblock.use` | Allows using elevator blocks. | True |
| `elevatorblock.admin` | Allows running `/elevatorblock reload`. | OP |

## Default Configuration

```yaml
elevator-blocks:
  - IRON_BLOCK
min-distance: 2
max-distance: 64
cooldown-ms: 400
play-sound: true
require-same-block-type: true
disabled-worlds: []
```

## Requirements

- Paper or Purpur 1.21+
- Java 21+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
