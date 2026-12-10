---
name: EndReset
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/end-reset/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/end-reset/EndReset-1.0.0.jar
summary: "Scheduled End dimension resets with countdown warnings, player evacuation, and seed or dragon options."
---
EndReset automates scheduled resets of the End dimension on Paper servers, evacuating players to the Overworld before regenerating the world.

## Features

- Configurable reset interval in hours with persistent schedule tracking across restarts
- Customizable countdown warning broadcasts before each reset
- Safe player evacuation to the Overworld spawn before unloading and deleting the End world
- Configurable seed mode (`random`, `keep`, or `custom`) and optional Ender Dragon respawn
- Manual reset, countdown inspection, and configuration reload via `/endreset`

## Commands & Permissions

| Command | Description | Permission | Default |
| :--- | :--- | :--- | :--- |
| `/endreset info` | View remaining time until the next End reset | `endreset.info` | All players |
| `/endreset now` | Trigger an immediate End dimension reset | `endreset.now` | OP |
| `/endreset reload` | Reload `config.yml` and update the schedule | `endreset.reload` | OP |
| `/endreset` | Base command access | `endreset.use` | All players |
| — | Grants all EndReset permissions | `endreset.admin` | OP |

## Configuration

```yaml
# EndReset Configuration

# Name of the End world to reset
end-world: "world_the_end"

# Overworld name where players are evacuated before reset
overworld: "world"

# Interval between scheduled resets in hours (set to 0 or less to disable automatic resets)
reset-interval-hours: 168

# Countdown broadcast times in seconds before the reset executes
countdown-warnings-seconds:
  - 300
  - 60
  - 30
  - 10
  - 5
  - 4
  - 3
  - 2
  - 1

seed:
  # Options: "random" (new random seed), "keep" (preserve existing seed), "custom" (use custom-seed)
  mode: "random"
  custom-seed: 0

dragon:
  # Trigger Ender Dragon respawn after the End world is recreated
  respawn-on-reset: true

messages:
  prefix: "<dark_purple>[EndReset]</dark_purple> "
  countdown: "<gray>The End dimension will reset in <light_purple>{time}</light_purple>.</gray>"
  evacuate: "<yellow>You have been teleported to the Overworld because the End is resetting.</yellow>"
  reset-start: "<gray>Resetting the End dimension...</gray>"
  reset-complete: "<green>The End dimension has been reset.</green>"
  info: "<gray>Next End reset in <light_purple>{time}</light_purple> (world: <white>{world}</white>).</gray>"
  info-disabled: "<gray>Scheduled End resets are currently disabled (world: <white>{world}</white>).</gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<gray>Usage: <white>/endreset <now|info|reload></white></gray>"
  already-resetting: "<red>An End reset is already in progress.</red>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
