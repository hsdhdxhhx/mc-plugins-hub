---
name: PlaytimeTrack
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/playtime-track/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/playtime-track/PlaytimeTrack-1.0.0.jar
summary: "Tracks player online playtime in seconds with YAML persistence, leaderboard, and tab-completed commands."
---
# PlaytimeTrack

PlaytimeTrack records online player playtime in seconds and stores totals in `playtime.yml`. It provides commands and tab completion to check individual playtime and view the server leaderboard.

## Features

- Tracks online playtime in seconds per player UUID, including active sessions.
- Persists player totals and last known usernames to `playtime.yml` on quit, plugin disable, and a configurable auto-save interval.
- Provides `/playtime` (alias `/pt`) with self-lookup, player lookup, leaderboard, and configuration reload subcommands.
- Includes permission-aware tab completion for subcommands and known player names.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/playtime` | Check your own total playtime | `playtimetrack.use` | `true` |
| `/playtime <player>` | Check another player's total playtime | `playtimetrack.others` | `op` |
| `/playtime top` | View the top playtime leaderboard | `playtimetrack.top` | `true` |
| `/playtime reload` | Reload `config.yml` and update auto-save | `playtimetrack.reload` | `op` |

## Configuration

```yaml
# Interval in seconds for automatic saving of playtime data to playtime.yml.
# Set to 0 to disable periodic auto-save (data still saves on quit and disable).
auto-save-interval-seconds: 300

# Maximum number of players shown in /playtime top.
top-limit: 10

messages:
  prefix: "&8[&bPlaytimeTrack&8] &r"
  no-permission: "&cYou do not have permission to use this command."
  player-only: "&cOnly players can check their own playtime without specifying a target."
  player-not-found: "&cNo playtime record found for player &e{player}&c."
  self-playtime: "&7Your total playtime: &b{time}"
  other-playtime: "&7Playtime for &e{player}&7: &b{time}"
  top-header: "&8--- &bTop {limit} Playtime &8---"
  top-entry: "&7#{rank} &e{player}&7: &b{time}"
  top-empty: "&7No playtime records found yet."
  reloaded: "&aConfiguration reloaded."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
