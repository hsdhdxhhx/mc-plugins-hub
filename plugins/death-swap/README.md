---
name: DeathSwap
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/death-swap/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/death-swap/DeathSwap-1.0.0.jar
summary: "Classic DeathSwap minigame with configurable swap intervals, warnings, and elimination tracking."
---
# DeathSwap

A lightweight DeathSwap minigame plugin for Paper 26.x servers. Active players periodically swap locations until only one survivor remains.

## Features
- Configurable minimum and maximum swap intervals
- ActionBar countdown warning before each location swap
- Optional post-swap grace period to prevent instant fall deaths
- Automatic elimination tracking and winner announcement

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/deathswap join` | Join the match queue | `deathswap.use` |
| `/deathswap leave` | Leave the queue or active match | `deathswap.use` |
| `/deathswap start` | Start a DeathSwap match | `deathswap.admin` |
| `/deathswap stop` | Stop the active match | `deathswap.admin` |
| `/deathswap reload` | Reload `config.yml` | `deathswap.admin` |

## Configuration

```yaml
swap:
  min-interval-seconds: 120
  max-interval-seconds: 240
  warning-seconds: 10
  grace-period-seconds: 3

messages:
  prefix: "&5[DeathSwap] &r"
  joined: "&aJoined the DeathSwap queue."
  already-joined: "&eYou are already in the queue."
  left: "&eLeft DeathSwap."
  not-joined: "&cYou are not in DeathSwap."
  already-running: "&cA DeathSwap match is already running."
  not-enough-players: "&cAt least 2 players are required to start DeathSwap."
  game-started: "&aDeathSwap started with %count% players!"
  swap-warning: "&eSwapping in &c%time%s"
  swapped: "&dLocations swapped!"
  eliminated: "&c%player% was eliminated! (%remaining% remaining)"
  winner: "&a%player% won DeathSwap!"
  game-stopped: "&eDeathSwap stopped."
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
