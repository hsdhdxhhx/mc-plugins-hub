---
name: SpawnShield
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/spawn-shield/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/spawn-shield/SpawnShield-1.0.0.jar
summary: Temporary spawn and respawn invulnerability shield with ActionBar countdown and attack cancellation.
---
SpawnShield grants players temporary invulnerability after respawning or joining the server. It displays the remaining shield duration in the ActionBar and optionally cancels protection early when the player attacks another entity.

- Grants configurable invulnerability duration on respawn, first join, or every join.
- Displays live remaining shield time in the player's ActionBar using MiniMessage formatting.
- Cancels protection early if the protected player attacks another entity (melee or projectile).
- Notifies attackers when they hit a shielded player.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/spawnshield status` (`/ss status`) | Check personal spawn shield status | `spawnshield.status` | `true` |
| `/spawnshield reload` (`/ss reload`) | Reload `config.yml` | `spawnshield.reload` | `op` |
| — | Grants all SpawnShield permissions | `spawnshield.admin` | `op` |

## Configuration

```yaml
# SpawnShield Configuration

# Enable or disable spawn shields globally
enabled: true

# Duration of the invulnerability shield in seconds
duration-seconds: 5.0

# Triggers for granting the shield
triggers:
  on-respawn: true
  on-first-join: true
  on-every-join: false

# Cancel the shield early if the protected player attacks another entity
cancel-on-attack: true

# ActionBar display settings
actionbar:
  enabled: true
  update-interval-ticks: 5
  format: "<#55FFFF>Spawn Shield: <#FFFFFF>{time}s</#FFFFFF></#55FFFF>"

messages:
  prefix: "<#AAAAAA>[<#55FFFF>SpawnShield</#55FFFF>]</#AAAAAA> "
  shield-expired: "<#AAAAAA>Your spawn shield has expired.</#AAAAAA>"
  shield-cancelled-attack: "<#FFAA00>Your spawn shield ended because you attacked.</#FFAA00>"
  attacker-blocked: "<#FF5555>{player} is protected by a spawn shield ({time}s remaining).</#FF5555>"
  status-active: "<#55FFFF>Spawn shield active: <#FFFFFF>{time}s</#FFFFFF> remaining.</#55FFFF>"
  status-inactive: "<#AAAAAA>You do not have an active spawn shield.</#AAAAAA>"
  reloaded: "<#55FF55>Configuration reloaded.</#55FF55>"
  no-permission: "<#FF5555>You do not have permission to use this command.</#FF5555>"
  players-only: "<#FF5555>This subcommand can only be used by a player.</#FF5555>"
  usage: "<#AAAAAA>Usage: /spawnshield <status|reload></#AAAAAA>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
