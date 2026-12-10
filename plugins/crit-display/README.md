---
name: CritDisplay
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/crit-display/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/crit-display/CritDisplay-1.0.0.jar
summary: Floating TextDisplay critical hit indicators for Paper 26.x servers.
---
# CritDisplay

CritDisplay spawns temporary floating `TextDisplay` indicators above targets when players land critical hits. Each indicator rises smoothly and is removed automatically without persisting to disk.

- Uses Paper's native `EntityDamageByEntityEvent#isCritical()` check and `TextDisplay` entities with `CENTER` billboard alignment.
- Supports configurable damage formatting, float speed, duration, scale, shadow, see-through, and background transparency.
- Includes a per-player `/critdisplay toggle` command backed by `PersistentDataContainer`.
- Cleans up all active `TextDisplay` entities automatically on plugin disable.

## Commands and Permissions

| Command | Alias | Description | Permission | Default |
| --- | --- | --- | --- | --- |
| `/critdisplay toggle` | `/cd toggle` | Toggle personal critical hit indicators | `critdisplay.toggle` | `true` |
| `/critdisplay reload` | `/cd reload` | Reload `config.yml` from disk | `critdisplay.reload` | `op` |
| — | — | Grants all CritDisplay permissions | `critdisplay.admin` | `op` |

## Configuration

```yaml
# CritDisplay configuration

# Message format shown above the target on a critical hit.
# Supports legacy '&' color codes and the {damage} placeholder.
format: "&6&lCRIT! &c-{damage}"

# Decimal format pattern for {damage} (Java DecimalFormat).
decimal-format: "0.#"

# Duration in ticks (20 ticks = 1 second) before the TextDisplay is removed.
duration-ticks: 20

# Upward movement speed in blocks per tick.
float-speed: 0.03

# Vertical offset above the target's bounding box height.
y-offset: 0.35

# Maximum random horizontal offset (blocks) to prevent overlapping text.
random-offset: 0.25

# Uniform scale applied to the TextDisplay entity.
scale: 1.0

# Whether the floating text renders with a drop shadow.
shadowed: true

# Whether the floating text is visible through blocks.
see-through: false

# Background alpha (0 = transparent, 255 = opaque black).
background-alpha: 0

messages:
  prefix: "&8[&6CritDisplay&8] "
  no-permission: "&cYou do not have permission to use this command."
  player-only: "&cOnly players can toggle critical hit indicators."
  toggled-on: "&aCritical hit indicators enabled."
  toggled-off: "&eCritical hit indicators disabled."
  reloaded: "&aConfiguration reloaded."
  usage: "&7Usage: /critdisplay <toggle|reload>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
