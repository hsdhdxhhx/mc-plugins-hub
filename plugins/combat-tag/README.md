---
name: CombatTag
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/combat-tag/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/combat-tag/CombatTag-1.0.0.jar
summary: CombatTag prevents combat logging by tagging players when they deal or take PvP damage and enforcing configurable penalties if they disconnect.
---
CombatTag prevents combat logging by tagging players when they deal or take PvP damage and enforcing configurable penalties if they disconnect.

- Tags both attacker and victim on melee or projectile PvP damage for a configurable duration.
- Displays a live countdown timer in the ActionBar, BossBar, or both using MiniMessage formatting.
- Blocks configured teleport and utility commands while tagged.
- Optionally disables flight and elytra gliding during combat.
- Kills players who quit while tagged so their items drop, with an optional server broadcast.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/combattag status` (`/ct status`) | Check your remaining combat tag time | `combattag.use` (all players) |
| `/combattag reload` (`/ct reload`) | Reload `config.yml` | `combattag.reload` (`op`) |
| `combattag.use` | Allows checking your own combat tag status | `true` |
| `combattag.reload` | Allows reloading plugin configuration | `op` |
| `combattag.bypass` | Bypasses tagging, command blocks, flight restrictions, and quit penalties | `op` |

## Default Configuration

```yaml
# CombatTag configuration

# Duration in seconds that a player remains tagged after PvP damage
tag-duration-seconds: 15

# Display mode for the active combat countdown: ACTIONBAR, BOSSBAR, BOTH, or NONE
display-mode: ACTIONBAR

# BossBar appearance when display-mode is BOSSBAR or BOTH
bossbar:
  color: RED
  overlay: PROGRESS

# Restrict flight and elytra gliding while tagged
disable-flight: true
disable-elytra: true

# Kill the player and broadcast a message if they disconnect while tagged
kill-on-quit: true
broadcast-combat-log: true

# Commands blocked while tagged (matched by base command, case-insensitive)
blocked-commands:
  - /home
  - /tpa
  - /tpaccept
  - /spawn
  - /warp
  - /ec
  - /enderchest

messages:
  tagged: "<red>You are now in combat for <time>s. Do not log out.</red>"
  untagged: "<green>You are no longer in combat.</green>"
  countdown: "<red>In Combat: <white><time>s</white></red>"
  command-blocked: "<red>You cannot use that command while in combat (<time>s remaining).</red>"
  elytra-blocked: "<red>You cannot use an elytra while in combat.</red>"
  combat-log-broadcast: "<red><player> logged out during combat and was killed.</red>"
  status-tagged: "<yellow>You are in combat for <white><time>s</white>.</yellow>"
  status-untagged: "<green>You are not in combat.</green>"
  reloaded: "<green>CombatTag configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
  usage: "<yellow>Usage: /combattag <status|reload></yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
