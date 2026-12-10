---
name: ResourceWorld
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/resource-world/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/resource-world/ResourceWorld-1.0.0.jar
summary: Scheduled reset and player evacuation for a dedicated Paper resource world.
---
ResourceWorld manages a dedicated resource-gathering world for Paper servers with scheduled resets and automatic player evacuation. It supports fixed hour intervals or 5-field cron schedules, pre-reset broadcast warnings, and configurable world generation settings.

## Features
- Scheduled resets using either a fixed hour interval or a 5-field cron expression, persisted across restarts in `data.yml`.
- Automatic evacuation of all players in the resource world to a configurable fallback world before unloading, deleting, and regenerating the world.
- Configurable pre-reset warning broadcasts at minute and second thresholds.
- Safe spawn search for Overworld, Nether, and End environments, with optional world border sizing and seed control.
- Zero external dependencies.

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/rw tp` | Teleport to a safe location in the resource world | `resourceworld.tp` | Everyone |
| `/rw info` | View world status, seed, border, and time until next reset | `resourceworld.info` | Everyone |
| `/rw reset` | Immediately evacuate players and reset the resource world | `resourceworld.reset` | OP |
| `/rw reload` | Reload `config.yml` and reschedule the reset timer | `resourceworld.reload` | OP |

Alias: `/resourceworld`

## Configuration

```yaml
# ResourceWorld configuration

world:
  # Name of the dedicated resource world folder
  name: resource_world
  # World environment: NORMAL, NETHER, or THE_END
  environment: NORMAL
  # World type: NORMAL, FLAT, LARGE_BIOMES, or AMPLIFIED
  type: NORMAL
  generate-structures: true
  # Leave blank for a random seed on creation/reset, or set a fixed numeric/string seed
  seed: ""
  # Generate a new random seed on every reset when seed is blank
  random-seed-on-reset: true
  # World border diameter in blocks (0 or negative disables border enforcement)
  border-size: 5000

# World where players are evacuated before a reset
fallback-world: world

schedule:
  # Schedule mode: "interval" or "cron"
  mode: interval
  # Used when mode is "interval" (supports hours, e.g., 168 = 7 days)
  interval-hours: 168
  # Used when mode is "cron" (5-field: minute hour day-of-month month day-of-week)
  # Example: "0 4 * * 1" resets every Monday at 04:00 server time
  cron: "0 4 * * 1"
  # Broadcast warnings before a scheduled reset
  warnings:
    minutes: [60, 30, 10, 5, 1]
    seconds: [30, 10, 5, 4, 3, 2, 1]

messages:
  prefix: "&8[&2ResourceWorld&8] &r"
  no-permission: "{prefix}&cYou do not have permission to use this command."
  player-only: "{prefix}&cOnly players can use this subcommand."
  teleported: "{prefix}&aTeleported to the resource world."
  reset-warning: "{prefix}&eThe resource world will reset in &f{time}&e."
  reset-starting: "{prefix}&cResetting the resource world. Evacuating players..."
  reset-complete: "{prefix}&aThe resource world has been reset. Next reset in &f{next}&a."
  reset-in-progress: "{prefix}&eA resource world reset is already in progress."
  reload-success: "{prefix}&aConfiguration reloaded."
  world-unavailable: "{prefix}&cThe resource world is currently unavailable."
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
