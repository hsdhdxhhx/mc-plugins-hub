---
name: MobHunt
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/mob-hunt/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/mob-hunt/MobHunt-1.0.0.jar
summary: "Timed mob hunting competition with per-mob points, BossBar timer, and reward commands."
---
# MobHunt

A lightweight timed mob hunting competition plugin for Paper 26.x servers. Players earn configurable points for killing mobs during a scheduled hunt, tracked on a live leaderboard.

## Features
- Configurable point values per entity key using Minecraft namespaced IDs
- Live BossBar countdown timer visible to all online players
- ActionBar kill feedback and top-5 leaderboard command
- Optional console reward commands for the first-place winner

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/mobhunt top` | View the current top hunters | `mobhunt.use` |
| `/mobhunt start [seconds]` | Start a mob hunt | `mobhunt.admin` |
| `/mobhunt stop` | Stop the active mob hunt | `mobhunt.admin` |
| `/mobhunt reload` | Reload `config.yml` | `mobhunt.admin` |

## Configuration

```yaml
default-duration-seconds: 300
default-mob-points: 1

mob-points:
  zombie: 2
  skeleton: 2
  spider: 2
  creeper: 4
  enderman: 6
  witch: 5
  blaze: 8
  wither_skeleton: 10
  ender_dragon: 50
  wither: 50

rewards:
  first-place-commands:
    - "give %player% diamond 3"

messages:
  prefix: "&c[MobHunt] &r"
  bossbar-title: "&cMobHunt &7- &f%time%s"
  hunt-started: "&aMobHunt started for %time% seconds!"
  hunt-ended: "&aMobHunt ended! Top hunters:"
  hunt-ended-none: "&eMobHunt ended with no kills recorded."
  kill-actionbar: "&a+%points% pts &7(%mob%) | Total: &f%total%"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
