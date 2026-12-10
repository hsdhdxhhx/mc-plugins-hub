---
name: BeeSafe
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/bee-safe/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/bee-safe/BeeSafe-1.0.0.jar
summary: Prevents bees from targeting or stinging protected players and calms nearby bees during hive harvesting.
---
BeeSafe prevents bees from targeting or stinging protected players and calms nearby bees when harvesting beehives or bee nests.

## Features
- Cancels bee targeting against protected players and resets bee anger.
- Prevents sting damage and resets `hasStung` so bees do not die after attacking.
- Calms nearby bees within a configurable radius when harvesting honeycomb or honey bottles.
- Optional retaliation mode (`ignore-if-player-attacked`) if players directly hit a bee.
- Global protection toggle (`protect-all`) or permission-based protection (`beesafe.protect`).

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/beesafe reload` | Reload `config.yml` | `beesafe.admin` | `op` |
| — | Protect player from bees | `beesafe.protect` | `true` |

Alias: `/bs`

## Default `config.yml`

```yaml
protect-all: false
prevent-sting: true
calm-on-harvest: true
calm-radius: 16.0
ignore-if-player-attacked: false
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
