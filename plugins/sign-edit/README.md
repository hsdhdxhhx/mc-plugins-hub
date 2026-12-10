---
name: SignEdit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sign-edit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sign-edit/SignEdit-1.0.0.jar
summary: "Edit placed signs in place by right-clicking, with optional color formatting."
---
# SignEdit

SignEdit lets players edit placed signs in place by sneak-right-clicking them without breaking the block. It supports both front and back sign faces and optional `&` color codes.

## Features
- Opens the native sign editor for the face the player is looking at.
- Configurable sneak requirement to prevent accidental edits while building or dyeing.
- Respects waxed signs by default with an option to allow editing them.
- Optional `&` legacy color code formatting via Adventure serializers.

## Commands and Permissions
| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/signedit reload` | Reload `config.yml` | `signedit.admin` | `op` |
| — | Edit placed signs on right-click | `signedit.use` | `true` |
| — | Use `&` color codes on signs | `signedit.color` | `op` |

## Configuration
```yaml
# SignEdit configuration
require-sneak: true
allow-waxed: false
allow-colors: true

messages:
  waxed: "<red>This sign is waxed and cannot be edited.</red>"
  reloaded: "<green>SignEdit configuration reloaded.</green>"
  no-permission: "<red>You do not have permission to do that.</red>"
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
