---
name: BossDmgRank
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/boss-dmg-rank/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/boss-dmg-rank/BossDmgRank-1.0.0.jar
summary: Tracks and announces top player damage rankings when boss mobs are defeated on Paper 26.x.
---
# BossDmgRank

BossDmgRank tracks player damage dealt to configured boss mobs and announces the top damage ranking when the boss dies.

## Features
- Tracks melee, projectile, and tamed-mob damage dealt to configured boss entity types.
- Announces top N attackers with exact damage and percentage share upon boss death.
- Supports global or radius-limited broadcast messages.
- Includes a command to view the most recent fight summary and reload configuration.

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/bossdmgrank top` | Show the last boss ranking | `bossdmgrank.view` |
| `/bossdmgrank reload` | Reload `config.yml` | `bossdmgrank.admin` |

## Default Configuration
```yaml
boss-entities:
  - ender_dragon
  - wither
  - warden
  - elder_guardian
top-count: 5
broadcast-radius: 0.0
messages:
  header: "&6Damage Ranking for {boss}:"
  entry: "&e#{rank} &f{player} &7- &c{damage} &7({percent}%)"
  no-recent: "&7No recent boss fight recorded."
  reloaded: "&aBossDmgRank configuration reloaded."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /bossdmgrank <top|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
