---
name: SpawnerSilk
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/spawner-silk/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/spawner-silk/SpawnerSilk-1.0.0.jar
summary: Mine and place mob spawners with Silk Touch while preserving the exact entity type.
---
# SpawnerSilk

SpawnerSilk lets players mine mob spawners with a Silk Touch pickaxe and place them back down while preserving the exact mob type. Vanilla XP drops are cancelled when a spawner is harvested with Silk Touch.

## Features

- Preserves spawner `EntityType` using `PersistentDataContainer` and `BlockStateMeta` via registry keys.
- Cancels vanilla experience drops when mining a spawner with Silk Touch.
- Configurable drop chance, pickaxe requirement, Silk Touch requirement, and item display name.
- Separate permissions for mining, placing, and reloading configuration.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/spawnersilk reload` | Reload `config.yml` from disk | `spawnersilk.reload` |
| `spawnersilk.mine` | Mine spawners with Silk Touch to receive the item | `true` |
| `spawnersilk.place` | Place silk-touched spawners with preserved mob types | `true` |
| `spawnersilk.reload` | Allow reloading plugin configuration | `op` |

## Configuration

```yaml
drop-chance: 1.0
require-pickaxe: true
require-silk-touch: true
cancel-xp-drop: true
item-name: "<yellow><mob> Spawner</yellow>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
