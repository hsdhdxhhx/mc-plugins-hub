---
name: LastHitCredit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/last-hit-credit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/last-hit-credit/LastHitCredit-1.0.0.jar
summary: Tracks the last player attacker with configurable timeout and kill credit reporting on Paper 26.x.
---
# LastHitCredit

LastHitCredit records the most recent player attacker for living entities with a configurable expiration window and death credit reporting.

## Features
- Tracks the last player attacker per living entity with automatic timeout expiration.
- Resolves projectile shooters and tamed mob owners to the responsible player.
- Reports kill credits on player or mob death.
- Includes a check command for inspecting active hit records and live config reload.

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/lasthitcredit check [player]` | Check active last-hit record | `lasthitcredit.use` |
| `/lasthitcredit reload` | Reload `config.yml` | `lasthitcredit.admin` |

## Default Configuration
```yaml
expire-seconds: 15
track-players-only: false
announce-on-death: true
resolve-projectiles: true
resolve-tamed-mobs: true
messages:
  death-credit: "&e{victim} &7was credited to &a{attacker}&7."
  check-record: "&eLast hit on &f{player}&e: &a{attacker} &7({seconds}s ago)"
  no-record: "&7No active last-hit record for &f{player}&7."
  player-not-found: "&cPlayer not found."
  reloaded: "&aLastHitCredit configuration reloaded."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /lasthitcredit <check [player]|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
