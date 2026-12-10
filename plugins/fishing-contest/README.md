---
name: FishingContest
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/fishing-contest/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/fishing-contest/FishingContest-1.0.0.jar
summary: "Timed fishing competition with configurable item points, BossBar timer, and winner rewards."
---
# FishingContest

A lightweight timed fishing competition plugin for Paper 26.x servers. Players earn configurable points for catching fish and treasures during a scheduled contest.

## Features
- Configurable point values per caught item key
- Live BossBar countdown timer visible to all online players
- ActionBar catch notifications and top-5 leaderboard command
- Optional console reward commands for the contest winner

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/fishingcontest top` | View the current leaderboard | `fishingcontest.use` |
| `/fishingcontest start [seconds]` | Start a fishing contest | `fishingcontest.admin` |
| `/fishingcontest stop` | Stop the active contest | `fishingcontest.admin` |
| `/fishingcontest reload` | Reload `config.yml` | `fishingcontest.admin` |

## Configuration

```yaml
default-duration-seconds: 300
default-catch-points: 1

catch-points:
  cod: 2
  salmon: 3
  tropical_fish: 6
  pufferfish: 5
  nautilus_shell: 8
  name_tag: 10
  saddle: 10
  enchanted_book: 15

rewards:
  first-place-commands:
    - "give %player% emerald 5"

messages:
  prefix: "&9[FishingContest] &r"
  bossbar-title: "&9FishingContest &7- &f%time%s"
  contest-started: "&aFishingContest started for %time% seconds!"
  contest-ended: "&aFishingContest ended! Top anglers:"
  contest-ended-none: "&eFishingContest ended with no catches."
  catch-actionbar: "&a+%points% pts &7(%item%) | Total: &f%total%"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
