---
name: RainCauldron
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/rain-cauldron/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/rain-cauldron/RainCauldron-1.0.0.jar
summary: Fill sky-exposed cauldrons faster during rain and thunderstorms.
---
# RainCauldron

RainCauldron accelerates water collection in sky-exposed cauldrons during rain and thunderstorms on Paper 26.x servers. It samples loaded chunks on a configurable interval with separate fill probabilities for rain and thunder.

## Features
- Configurable fill interval, rain probability, and thunderstorm probability
- Sky-access check so covered cauldrons remain dry
- Lightweight random chunk sampling to avoid scanning every block
- Admin command to inspect settings and reload `config.yml`

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/raincauldron status` | Show current fill rates | `raincauldron.admin` | `op` |
| `/raincauldron reload` | Reload `config.yml` | `raincauldron.admin` | `op` |

## Default Configuration

```yaml
fill:
  interval-ticks: 100
  rain-chance: 0.35
  thunder-chance: 0.65
  samples-per-chunk: 3
  require-sky-access: true

messages:
  prefix: "&8[&9RainCauldron&8]&r "
  status: "&7Interval: &f%interval%t &8| &7Rain: &f%rain% &8| &7Thunder: &f%thunder%"
  reloaded: "&aRainCauldron configuration reloaded."
  no-permission: "&cYou do not have permission to run this command."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
