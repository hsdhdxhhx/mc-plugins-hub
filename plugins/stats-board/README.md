---
name: StatsBoard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/stats-board/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/stats-board/StatsBoard-1.0.0.jar
summary: Lightweight sidebar scoreboard and chat leaderboard using built-in Bukkit player statistics.
---
# StatsBoard

StatsBoard provides a lightweight per-player sidebar scoreboard and top-player rankings backed by native Bukkit statistics.

## Features
- Live per-player sidebar showing kills, deaths, and playtime
- Chat leaderboard for kills, deaths, and playtime (`/statsboard top`)
- Per-player toggle with `/statsboard toggle`
- Configurable update interval and title

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/statsboard toggle` | Toggle the sidebar scoreboard | `statsboard.use` | True |
| `/statsboard top <kills|deaths|playtime>` | View top player rankings | `statsboard.use` | True |
| `/statsboard reload` | Reload `config.yml` | `statsboard.reload` | OP |

## Default Configuration

```yaml
# StatsBoard configuration
sidebar-enabled-by-default: true
update-interval-ticks: 40
top-list-limit: 10
sidebar-title: "&6&lServer Stats"

messages:
  prefix: "&8[&6StatsBoard&8] &r"
  toggled-on: "&aSidebar scoreboard enabled."
  toggled-off: "&7Sidebar scoreboard disabled."
  top-header: "&6Top {limit} - {stat}:"
  top-entry: "&7#{rank} &f{player} &8- &e{value}"
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can toggle the sidebar."
  reloaded: "&aStatsBoard configuration reloaded."
  usage: "&7Usage: /statsboard <toggle|top <kills|deaths|playtime>|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
