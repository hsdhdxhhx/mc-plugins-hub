---
name: PvpToggle
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/pvp-toggle/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/pvp-toggle/PvpToggle-1.0.0.jar
summary: "Personal PvP toggle with cooldowns, world filtering, and persistent player state."
---
Personal PvP toggle plugin for Paper 26.x servers. Players can enable or disable their own PvP state, while the plugin blocks incoming and outgoing PvP damage when either participant has PvP disabled.

- Persists each player's PvP state in their `PersistentDataContainer` across relogs and server restarts
- Blocks melee, projectile, splash/lingering potion, firework, lightning, TNT, and player-attributed end crystal PvP damage when either player has PvP disabled
- Configurable default PvP state for new players and toggle cooldown with bypass permission
- Optional world blacklist or whitelist to restrict where PvP toggle protection applies
- Configurable MiniMessage feedback and admin commands for toggling others or reloading configuration

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/pvp` (alias `/pvptoggle`) | Toggle your own PvP state | `pvptoggle.use` | `true` |
| `/pvp status [player]` | Check your own or another player's PvP status | `pvptoggle.status` / `pvptoggle.status.others` | `true` |
| `/pvp toggle <player>` | Toggle another player's PvP state | `pvptoggle.admin` | `op` |
| `/pvp reload` | Reload `config.yml` | `pvptoggle.admin` | `op` |
| - | Bypass toggle cooldown | `pvptoggle.bypass.cooldown` | `op` |

## Default `config.yml`

```yaml
# Default PvP state for players joining for the first time
default-pvp-enabled: true

# Cooldown in seconds between /pvp toggles (0 to disable)
toggle-cooldown-seconds: 30

# World filter settings
# mode: none, blacklist, or whitelist
# - none: PvP toggle applies in all worlds
# - blacklist: PvP toggle is ignored in listed worlds (standard server PvP rules apply)
# - whitelist: PvP toggle only applies in listed worlds
world-filter:
  mode: none
  worlds: []

# Whether to notify the attacker when PvP damage is blocked
notify-blocked-attack: true

# Messages support MiniMessage formatting
messages:
  prefix: "<gray>[<gold>PvP</gold>]</gray> "
  pvp-enabled: "<green>Your PvP is now enabled.</green>"
  pvp-disabled: "<red>Your PvP is now disabled.</red>"
  cooldown-active: "<red>You must wait <yellow><seconds>s</yellow> before toggling PvP again.</red>"
  status-self: "<gray>Your PvP is currently <state>.</gray>"
  status-other: "<yellow><player></yellow> <gray>currently has PvP <state>.</gray>"
  state-enabled: "<green>enabled</green>"
  state-disabled: "<red>disabled</red>"
  blocked-self-disabled: "<red>You cannot attack <yellow><victim></yellow> while your PvP is disabled.</red>"
  blocked-target-disabled: "<red><yellow><victim></yellow> has PvP disabled.</red>"
  admin-toggled-sender: "<gray>Set <yellow><player></yellow>'s PvP to <state>.</gray>"
  admin-toggled-target: "<gray>An administrator set your PvP to <state>.</gray>"
  player-not-found: "<red>Player <yellow><player></yellow> is not online.</red>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  reloaded: "<green>PvpToggle configuration reloaded.</green>"
  usage: "<gray>Usage: <yellow>/pvp [status [player] | toggle <player> | reload]</yellow></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

Support: Bitcoin `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
