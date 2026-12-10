---
name: PortalTrapFix
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/portal-trap-fix/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/portal-trap-fix/PortalTrapFix-1.0.0.jar
summary: "Rescue players trapped in Nether portals via sneak-to-rescue, /portalrescue, and exit obstruction checks."
---
PortalTrapFix rescues players trapped inside Nether portals when the exit is blocked by obsidian or other solid blocks. It provides automatic sneak-to-rescue, a manual rescue command, and optional portal exit obstruction detection.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Features

- **Automatic Sneak-to-Rescue**: Players standing inside a Nether portal who sneak continuously for a configurable duration (default 3 seconds) are moved to a nearby safe block, their pre-portal location, or world spawn.
- **Manual Rescue Command**: Players can run `/portalrescue` (or `/pr`) to escape a trapped portal, and staff can rescue other players by name.
- **Exit Obstruction Check**: Inspects the destination after a Nether portal teleport and relocates or notifies the player if all exits are walled in.
- **Action Bar Progress & Cooldowns**: Displays remaining sneak time on the action bar and prevents command spam with configurable per-player cooldowns.

## Commands & Permissions

| Command | Alias | Description | Permission | Default |
| :--- | :--- | :--- | :--- | :--- |
| `/portalrescue [player]` | `/pr` | Rescue yourself or another player from a portal | `portaltrapfix.rescue` | `true` |
| `/portaltrapfix reload` | `/ptf reload` | Reload `config.yml` | `portaltrapfix.reload` | `op` |
| `/portaltrapfix status` | `/ptf status` | View plugin settings and rescue statistics | `portaltrapfix.admin` | `op` |

`portaltrapfix.admin` also grants permission to rescue other players and bypass rescue cooldowns.

## Default Configuration

```yaml
sneak-rescue:
  enabled: true
  duration-seconds: 3.0
  check-interval-ticks: 4
  show-actionbar-progress: true

command-rescue:
  require-inside-portal: true

rescue-cooldown-seconds: 10

safe-location:
  search-radius-horizontal: 8
  search-radius-vertical: 4
  fallback-pre-portal-location: true
  fallback-world-spawn: true

exit-obstruction-check:
  enabled: true
  auto-relocate: true
  notify-on-obstruction: true

sound:
  enabled: true
  key: "minecraft:entity.enderman.teleport"
  volume: 0.8
  pitch: 1.0
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
