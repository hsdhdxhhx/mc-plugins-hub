---
name: FireworkJoin
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/firework-join/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/firework-join/FireworkJoin-1.0.0.jar
summary: Launches configurable fireworks and optional welcome messages when players join.
---
# FireworkJoin

A lightweight Paper plugin that launches configurable fireworks at a player's location when they join the server.

## Features

- Launch one or multiple fireworks with configurable delay and interval ticks
- Option to trigger on first join only or on every join, with optional permission check
- Customizable firework shape, flight power, flicker, trail, primary colors, and fade colors
- Optional welcome message sent to the joining player
- Zero external dependencies

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/fireworkjoin test` | Launch the configured firework at your location | `fireworkjoin.test` | `op` |
| `/fireworkjoin reload` | Reload `config.yml` | `fireworkjoin.admin` | `op` |
| — | Required to trigger join fireworks when `require-permission` is enabled | `fireworkjoin.use` | `true` |

## Default Configuration

```yaml
first-join-only: false
require-permission: false
delay-ticks: 10
count: 1
interval-ticks: 5
power: 1
type: BALL_LARGE
flicker: true
trail: true

colors:
  - "#FF5555"
  - "#FFAA00"
  - "#55FFFF"

fade-colors:
  - "#FFFFFF"

welcome-message:
  enabled: false
  text: "&eWelcome to the server, &f{player}&e!"
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, you can support development via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
