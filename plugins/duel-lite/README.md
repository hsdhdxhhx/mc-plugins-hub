---
name: DuelLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/duel-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/duel-lite/DuelLite-1.0.0.jar
summary: Lightweight 1v1 duel invitation plugin with arena spawns and state restoration for Paper 26.x.
---
DuelLite is a lightweight 1v1 duel invitation plugin with arena spawns and full player state restoration for Paper 26.x. Players can challenge each other anywhere and return to their exact pre-duel state when the match ends.

## Features

- 1v1 duel invitations with configurable request expiration and countdown timer.
- Saves and restores pre-duel location, inventory, armor, offhand, health, hunger, experience, potion effects, and game mode.
- Configurable arena spawn points (`/duel setspawn <1|2>`) and optional kit mode.
- Handles duel completion on death, disconnect forfeit, match timeout, and plugin disable.
- Isolates active duelists from external PvP interference during matches.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/duel <player>` | Send a 1v1 duel invitation to an online player | `duellite.use` | `true` |
| `/duel accept [player]` | Accept a pending duel invitation | `duellite.use` | `true` |
| `/duel deny [player]` | Decline a pending duel invitation | `duellite.use` | `true` |
| `/duel setspawn <1\|2>` | Set arena spawn 1 or 2 at your current location | `duellite.admin` | `op` |
| `/duel reload` | Reload `config.yml` from disk | `duellite.admin` | `op` |

## Default Configuration

```yaml
request-timeout-seconds: 30
match-timeout-seconds: 180
countdown: 3
keep-inventory: true

kit:
  enabled: false
  items:
    - "minecraft:iron_sword:1"
    - "minecraft:shield:1"
    - "minecraft:cooked_beef:16"
    - "minecraft:golden_apple:2"
  armor:
    helmet: "minecraft:iron_helmet"
    chestplate: "minecraft:iron_chestplate"
    leggings: "minecraft:iron_leggings"
    boots: "minecraft:iron_boots"

spawn1:
  world: ""
  x: 0.0
  y: 64.0
  z: 0.0
  yaw: 0.0
  pitch: 0.0

spawn2:
  world: ""
  x: 0.0
  y: 64.0
  z: 0.0
  yaw: 180.0
  pitch: 0.0

messages:
  prefix: "&8[&6DuelLite&8] &r"
  player-only: "&cOnly players can use this command."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /duel <player|accept|deny|setspawn|reload>"
  player-not-found: "&cPlayer &f{player} &cis not online."
  cannot-duel-self: "&cYou cannot challenge yourself to a duel."
  already-in-duel: "&cYou are already in a duel."
  target-in-duel: "&c{player} is already in a duel."
  spawns-not-configured: "&cArena spawns are not configured. Ask an admin to run /duel setspawn <1|2>."
  request-already-sent: "&cYou already have a pending duel request to {player}."
  request-sent: "&aDuel request sent to &f{player}&a. Expires in {seconds}s."
  request-received: "&f{player} &echallenged you to a duel. Type &a/duel accept {player} &eor &c/duel deny {player} &ewithin {seconds}s."
  no-pending-request: "&cNo pending duel request found."
  request-expired: "&7Your duel request with &f{player} &7expired."
  request-denied-sender: "&c{player} &7declined your duel request."
  request-denied-target: "&7Declined duel request from &f{player}&7."
  countdown-tick: "&eDuel starting in &6{seconds}&e..."
  duel-started: "&aFight! Match ends in {seconds}s."
  duel-won: "&a{winner} &fdefeated &c{loser} &fin a duel."
  duel-timeout: "&eDuel between &f{player1} &eand &f{player2} &etimed out. Both players restored."
  duel-forfeit: "&c{loser} &fdisconnected. &a{winner} &fwins the duel."
  spawn-set: "&aArena spawn {slot} saved at your current location."
  invalid-spawn-slot: "&cInvalid spawn slot. Use 1 or 2."
  reloaded: "&aConfiguration reloaded."
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
