---
name: WeatherVote
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/weather-vote/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/weather-vote/WeatherVote-1.0.0.jar
summary: "Lightweight per-world weather voting with configurable duration, cooldowns, and bossbar or chat announcements."
---
# WeatherVote

WeatherVote provides a lightweight per-world weather voting system for Paper servers. Players can start and vote on clear, rain, or thunder weather changes with configurable timers, pass thresholds, cooldowns, and Adventure bossbar or chat announcements.

## Features

- Per-world weather voting for `clear`, `rain`, and `thunder`
- Configurable vote duration, minimum vote count, minimum pass percentage, and world cooldowns
- Supports `bossbar`, `chat`, or `both` announcement modes using Adventure Components
- Per-world enable and disable lists in `config.yml`
- Live `/weathervote reload` command and full tab completion

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/weathervote <clear\|rain\|thunder>` | Start a weather vote in your current world | `true` |
| `/weathervote <yes\|no>` | Vote in the active weather vote | `true` |
| `/weathervote status` | View the current vote or cooldown status | `true` |
| `/weathervote reload` | Reload `config.yml` | `op` |
| `weathervote.use` | Base permission for `/weathervote` | `true` |
| `weathervote.start` | Allow starting a weather vote | `true` |
| `weathervote.vote` | Allow voting in an active weather vote | `true` |
| `weathervote.status` | Allow checking weather vote status | `true` |
| `weathervote.reload` | Allow `/weathervote reload` | `op` |
| `weathervote.bypasscooldown` | Bypass per-world vote cooldowns | `op` |

## Configuration

```yaml
# WeatherVote Configuration

# Duration of each weather vote in seconds.
vote-duration-seconds: 30

# Minimum percentage of "yes" votes (out of total votes cast) required to pass.
min-pass-percentage: 50

# Minimum number of total votes required for a vote to pass.
min-votes: 1

# Cooldown in seconds between weather votes in the same world.
cooldown-seconds: 120

# How active votes are announced: "bossbar", "chat", or "both".
announcement-mode: "bossbar"

# If non-empty, only worlds in this list allow weather voting.
enabled-worlds: []

# Worlds where weather voting is disabled (ignored if enabled-worlds is non-empty).
disabled-worlds:
  - world_nether
  - world_the_end

# Plugin messages using MiniMessage format.
messages:
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  world-disabled: "<red>Weather voting is disabled in this world.</red>"
  vote-already-active: "<red>A weather vote is already active in this world.</red>"
  no-active-vote: "<gray>There is no active weather vote in this world.</gray>"
  already-voted: "<yellow>You have already voted in this weather vote.</yellow>"
  on-cooldown: "<red>Weather voting is on cooldown for <seconds>s.</red>"
  vote-started-chat: "<aqua><player></aqua> <gray>started a vote for</gray> <yellow><weather></yellow> <gray>(<seconds>s).</gray> <click:run_command:'/weathervote yes'><green>[Yes]</green></click> <click:run_command:'/weathervote no'><red>[No]</red></click>"
  bossbar-title: "<yellow>Weather Vote: <weather></yellow> <gray>|</gray> <green>Yes: <yes></green> <red>No: <no></red> <gray>(<seconds>s)</gray>"
  vote-cast: "<green>Recorded your <choice> vote for <weather>.</green>"
  vote-passed: "<green>Weather vote passed (<yes> yes, <no> no). Setting weather to <weather>.</green>"
  vote-failed: "<red>Weather vote failed (<yes> yes, <no> no).</red>"
  status-active: "<yellow>Active vote for <weather>: <green><yes> yes</green>, <red><no> no</red> (<seconds>s left).</yellow>"
  status-cooldown: "<gray>No active vote. Cooldown remaining: <seconds>s.</gray>"
  status-idle: "<gray>No active weather vote in <world>.</gray>"
  reloaded: "<green>WeatherVote configuration reloaded.</green>"
  usage: "<yellow>Usage: /weathervote <clear|rain|thunder|yes|no|status|reload></yellow>"
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
