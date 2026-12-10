---
name: AnimalCap
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/animal-cap/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/animal-cap/AnimalCap-1.0.0.jar
summary: Monitor nearby breedable animals within a configurable radius and notify or block breeding above the cap.
---
# AnimalCap

AnimalCap monitors nearby breedable animals within a configurable radius, notifying players and optionally cancelling breeding when the local animal count reaches the configured cap.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Features

- Checks nearby `Animals` within a configurable spherical radius on both feeding and `EntityBreedEvent`
- Notifies players in ActionBar or chat with current nearby count vs cap
- Optional `block-over-cap` setting to cancel over-cap breeding and feeding
- Bypass permission for staff or automated setups

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/animalcap [check]` | Show nearby animal count vs the configured cap | `animalcap.use` (`true`) |
| `/animalcap reload` | Reload `config.yml` | `animalcap.reload` (`op`) |
| `animalcap.use` | Allows checking nearby animal counts with `/animalcap check` | `true` |
| `animalcap.bypass` | Allows breeding animals even when above the cap | `op` |
| `animalcap.reload` | Allows reloading the plugin configuration | `op` |

## Configuration

```yaml
# AnimalCap Configuration

# Radius (in blocks) around the breeding animal or player to count nearby Animals.
radius: 16.0

# Maximum number of Animals allowed within the radius before triggering cap notifications/blocking.
cap: 20

# Cancel breeding and feeding when the nearby animal count is at or above the cap.
block-over-cap: true

# Where to send cap notifications: "actionbar" or "chat".
display-mode: "actionbar"

# MiniMessage templates. Placeholders: <count>, <cap>, <radius>
messages:
  over-cap-blocked: "<red>Breeding blocked: <count>/<cap> animals within <radius> blocks.</red>"
  over-cap-warn: "<yellow>Animal cap reached: <count>/<cap> animals within <radius> blocks.</yellow>"
  check-status: "<gold>Nearby animals:</gold> <white><count>/<cap></white> <gray>(radius: <radius> blocks)</gray>"
  reloaded: "<green>AnimalCap configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to use that command.</red>"
  players-only: "<red>Only players can check nearby animals.</red>"
  usage: "<gray>Usage: /animalcap <check|reload></gray>"
```

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
