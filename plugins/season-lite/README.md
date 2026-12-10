---
name: SeasonLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/season-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/season-lite/SeasonLite-1.0.0.jar
summary: Lightweight four-season cycle with crop growth modifiers and weather adjustments.
---
# SeasonLite

SeasonLite adds a lightweight four-season cycle (Spring, Summer, Autumn, Winter) to Paper 26.x servers based on world day count. Each season can apply configurable crop growth modifiers and winter weather adjustments.

## Features
- Automatic four-season progression synchronized with world days
- Crop growth boost in Spring and slowdown in Winter using `Tag.CROPS`
- Configurable winter storm probability and season-change broadcasts
- Admin command to set the current season or reload `config.yml`

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/season` (`/season info`) | View current season and day | `seasonlite.use` | `true` |
| `/season set <season>` | Set the active season | `seasonlite.admin` | `op` |
| `/season reload` | Reload `config.yml` | `seasonlite.admin` | `op` |

## Default Configuration

```yaml
world: world
days-per-season: 7
check-interval-ticks: 100
broadcast-season-change: true

effects:
  spring-crop-boost-chance: 0.25
  winter-crop-slow-chance: 0.50
  winter-storm-chance: 0.35

messages:
  prefix: "&8[&6SeasonLite&8]&r "
  info: "&7Current season: &e%season% &8| &7Day &f%day% &7of &f%max_days%"
  changed: "&aSeason changed to &e%season%&a."
  invalid-season: "&cInvalid season. Use: spring, summer, autumn, winter."
  reloaded: "&aSeasonLite configuration reloaded."
  no-permission: "&cYou do not have permission to run this command."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
