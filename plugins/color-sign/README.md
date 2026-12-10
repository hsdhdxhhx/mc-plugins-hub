---
name: ColorSign
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/color-sign/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/color-sign/ColorSign-1.0.0.jar
summary: Enable legacy ampersand color and formatting codes on signs.
---
# ColorSign

ColorSign allows players with permission to use `&` color and formatting codes when placing or editing signs.

## Features
- Converts `&` color codes on all 4 sign lines via `SignChangeEvent`
- Permission-gated via `colorsign.use`
- Toggleable globally in `config.yml`
- Includes `/colorsign reload` command with tab completion

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/colorsign reload` | Reload `config.yml` | `colorsign.reload` |

## Default Configuration
```yaml
enabled: true
prefix: "&8[&eColorSign&8] &r"
messages:
  no-permission: "&cYou do not have permission to do that."
  reloaded: "&aColorSign configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
