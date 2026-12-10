---
name: JoinMotd
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/join-motd/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/join-motd/JoinMotd-1.0.0.jar
summary: "Lightweight join title, subtitle, and multi-line chat MOTD plugin for Paper servers."
---
JoinMotd sends a configurable title, subtitle, multi-line chat MOTD, and optional sound when a player joins your Paper server. It uses MiniMessage formatting and requires no external dependencies.

## Features

- Configurable join title and subtitle with fade-in, stay, and fade-out timings
- Multi-line chat MOTD with MiniMessage formatting
- Built-in `{player}`, `{online}`, and `{max_players}` placeholders
- Optional join delay in ticks and configurable Adventure sound key, volume, and pitch
- In-game `/joinmotd preview` and `/joinmotd reload` commands with tab completion

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/joinmotd preview` | Preview the join title, chat MOTD, and sound | `joinmotd.preview` | OP |
| `/joinmotd reload` | Reload `config.yml` from disk | `joinmotd.reload` | OP |
| `/joinmotd` (alias `/jmotd`) | Grants both `preview` and `reload` | `joinmotd.admin` | OP |

## Default Configuration

```yaml
# JoinMotd Configuration
# Formatting uses MiniMessage tags (e.g. <green>, <bold>, <gradient:#55ff55:#00aaaa>).
# Available placeholders: {player}, {online}, {max_players}

# Ticks to wait after a player joins before sending the MOTD (20 ticks = 1 second).
# Set to 0 to send immediately on join.
delay-ticks: 10

title:
  enabled: true
  title: "<gradient:#55ff55:#00aaaa><bold>Welcome, {player}</bold></gradient>"
  subtitle: "<gray>Online players: <white>{online}/{max_players}</white></gray>"
  fade-in-ticks: 10
  stay-ticks: 60
  fade-out-ticks: 20

chat-motd:
  enabled: true
  lines:
    - "<dark_gray><strikethrough>                                        </strikethrough></dark_gray>"
    - "<green><bold>Welcome to the server, {player}!</bold></green>"
    - "<gray>Players online: <white>{online}</white> / <white>{max_players}</white></gray>"
    - "<gray>Use <aqua>/help</aqua> to view server commands.</gray>"
    - "<dark_gray><strikethrough>                                        </strikethrough></dark_gray>"

sound:
  enabled: true
  # Resource key of the sound to play (e.g. minecraft:entity.experience_orb.pickup).
  key: "minecraft:entity.experience_orb.pickup"
  volume: 0.7
  pitch: 1.0

messages:
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can preview the join MOTD.</red>"
  reloaded: "<green>JoinMotd configuration reloaded.</green>"
  usage: "<yellow>Usage: /joinmotd <preview|reload></yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
