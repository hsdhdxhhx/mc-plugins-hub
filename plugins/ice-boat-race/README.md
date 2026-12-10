---
name: IceBoatRace
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/ice-boat-race/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/ice-boat-race/IceBoatRace-1.0.0.jar
summary: "Multi-lap ice boat racing minigame with checkpoints, automatic boat spawning, and race timers."
---
# IceBoatRace

A lightweight multi-lap ice boat racing plugin for Paper 26.x servers. Admins define a start line and ordered checkpoints, and players race in spawned boats with live lap and timer tracking.

## Features
- Persistent track start and ordered checkpoint storage in `track.yml`
- Automatic boat spawning and player mounting on race start
- Live ActionBar lap, checkpoint, and elapsed time display
- Configurable lap count and checkpoint trigger radius

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/iceboatrace join` | Join the race | `iceboatrace.use` |
| `/iceboatrace leave` | Leave the race | `iceboatrace.use` |
| `/iceboatrace setstart` | Set the start location | `iceboatrace.admin` |
| `/iceboatrace addcheckpoint` | Add a checkpoint at your location | `iceboatrace.admin` |
| `/iceboatrace clearcheckpoints` | Clear all saved checkpoints | `iceboatrace.admin` |
| `/iceboatrace start` | Start the race | `iceboatrace.admin` |
| `/iceboatrace stop` | Stop the active race | `iceboatrace.admin` |
| `/iceboatrace reload` | Reload `config.yml` and `track.yml` | `iceboatrace.admin` |

## Configuration

```yaml
race:
  laps: 3
  checkpoint-radius: 4.5

messages:
  prefix: "&3[IceBoatRace] &r"
  joined: "&aJoined the IceBoatRace."
  left: "&eLeft the IceBoatRace."
  race-started: "&aIceBoatRace started! Laps: %laps%"
  finished: "&b#%place% %player% &7finished in &f%time%s"
  race-stopped: "&eIceBoatRace stopped."
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
