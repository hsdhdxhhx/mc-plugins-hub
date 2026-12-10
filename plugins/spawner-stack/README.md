---
name: SpawnerStack
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/spawner-stack/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/spawner-stack/SpawnerStack-1.0.0.jar
summary: Stack identical mob spawners into a single block to reduce server entity and tile load.
---
# SpawnerStack

SpawnerStack lets players combine identical mob spawners into a single block to reduce tile entity and farm clutter. Stacked spawners scale spawn output based on configurable limits and drop one spawner at a time when broken.

## Features
- Sneak and right-click an existing spawner with a matching spawner item to stack up to the configured limit.
- Stores stack counts inside the spawner's PersistentDataContainer with no external database.
- Scales entity spawns per cycle with a configurable extra-spawn cap.
- Breaking a stacked spawner decrements the stack by one and drops a single spawner of that mob type.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/spawnerstack info` | Show the type and stack count of the targeted spawner | `spawnerstack.use` | `true` |
| `/spawnerstack reload` | Reload `config.yml` | `spawnerstack.admin` | `op` |

## Configuration
```yaml
# SpawnerStack configuration
max-stack: 64
require-sneak: true
require-silk-touch: false
spawn-multiplier-per-stack: 1.0
max-extra-spawns: 16

messages:
  stacked: "<green>Spawner stacked to <white>{count}/{max}</white>.</green>"
  max-reached: "<red>This spawner has reached the maximum stack of {max}.</red>"
  unstacked: "<yellow>Removed 1 spawner. Remaining stack: <white>{count}</white>.</yellow>"
  info: "<gray>Spawner type: <white>{type}</white> | Stack: <white>{count}/{max}</white></gray>"
  not-spawner: "<red>Look at a mob spawner within 5 blocks.</red>"
  reloaded: "<green>SpawnerStack configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
