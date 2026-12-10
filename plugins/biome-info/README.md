---
name: BiomeInfo
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/biome-info/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/biome-info/BiomeInfo-1.0.0.jar
summary: "Display current biome name, key, temperature, and humidity with optional entry alerts."
---
# BiomeInfo

BiomeInfo lets players inspect their current biome's name, namespace key, temperature, and humidity on Paper 26.x servers. Players can also toggle automatic actionbar or chat alerts when crossing into a different biome.

## Features
- Inspect current biome name, `NamespacedKey`, world, temperature, and humidity via `/biomeinfo`
- Optional automatic biome-entry alerts via actionbar or chat
- Per-player alert toggle with `/biomeinfo toggle`
- Uses Paper 26.x `NamespacedKey` biome lookups with zero external dependencies

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/biomeinfo` (`/biome`) | Show current biome details | `biomeinfo.use` | `true` |
| `/biomeinfo toggle` | Toggle biome entry alerts | `biomeinfo.use` | `true` |
| `/biomeinfo reload` | Reload `config.yml` | `biomeinfo.reload` | `op` |

## Default Configuration

```yaml
alerts:
  enabled-by-default: false
  display-mode: actionbar
  check-interval-ticks: 20

messages:
  prefix: "&8[&2BiomeInfo&8]&r "
  info-header: "&aBiome: &f%biome% &7(%key%)"
  info-details: "&7World: &f%world% &8| &7Temp: &f%temp% &8| &7Humidity: &f%humidity%"
  alert-format: "&2Entered: &f%biome%"
  alerts-enabled: "&aBiome entry alerts enabled."
  alerts-disabled: "&eBiome entry alerts disabled."
  reloaded: "&aBiomeInfo configuration reloaded."
  no-permission: "&cYou do not have permission to run this command."
  player-only: "&cOnly players can check their current biome."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
