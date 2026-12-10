---
name: ArmorStandPose
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/armor-stand-pose/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/armor-stand-pose/ArmorStandPose-1.0.0.jar
summary: Edit armor stand poses using sneak right-click presets or direct angle commands.
---
# ArmorStandPose

Edit armor stand poses using sneak right-click presets or direct angle commands.

## Features

- Sneak and right-click any armor stand with an empty hand to cycle through pose presets.
- Adjust individual body part angles (head, body, arms, legs) via command.
- Toggle arms, baseplate, and small size on nearby armor stands.
- Includes /armorstandpose reload command and tab completion.

## Commands and Permissions

| Command | Description | Permission |
| --- | --- | --- |
| `/armorstandpose preset <name>` | Apply a built-in pose preset | `armorstandpose.use` |
| `/armorstandpose pose <part> <x> <y> <z>` | Set body part rotation in degrees | `armorstandpose.use` |
| `/armorstandpose <arms|baseplate|small>` | Toggle armor stand properties | `armorstandpose.use` |
| `/armorstandpose reload` | Reload config.yml settings | `armorstandpose.admin` |

## Configuration

```yaml
# ArmorStandPose configuration
enabled: true

# Require sneaking while right-clicking an armor stand with an empty hand to cycle presets
sneak-right-click-cycle: true

# Enable arms automatically when applying a preset
auto-enable-arms: true

# Maximum distance in blocks to target an armor stand with commands
command-range: 6.0

messages:
  no-permission: "You do not have permission to do that."
  no-stand-found: "No armor stand found within range."
  preset-applied: "Applied pose preset: "
  pose-updated: "Updated armor stand pose."
  toggled: "Toggled armor stand property."
  invalid-args: "Invalid arguments. Check command usage."
  reloaded: "ArmorStandPose configuration reloaded."
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
