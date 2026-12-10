---
name: NameTagFree
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/name-tag-free/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/name-tag-free/NameTagFree-1.0.0.jar
summary: "Rename held name tags with a command without needing an anvil, with optional XP cost and color codes."
---
# NameTagFree

NameTagFree lets players rename a held Name Tag directly with a command without needing an anvil.

## Features

- Rename held Name Tags in-place using `/nametag <name>` or `/nametagfree rename <name>`.
- Configurable maximum visible character length.
- Optional XP level cost per rename (bypassed in Creative mode).
- Optional `&` color code support gated by `nametagfree.color`.
- Live configuration reload via `/nametagfree reload`.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/nametag <name>` | Rename the held Name Tag | `nametagfree.use` | `true` |
| `/nametagfree rename <name>` | Rename the held Name Tag | `nametagfree.use` | `true` |
| `/nametagfree reload` | Reload `config.yml` | `nametagfree.reload` | `op` |
| — | Use `&` color codes in names | `nametagfree.color` | `op` |

Aliases: `/nt` for `/nametag`, `/ntf` for `/nametagfree`.

## Configuration

```yaml
max-length: 50
xp-cost: 0
allow-colors: true

messages:
  renamed: "&aName tag renamed to: &r{name}"
  not-holding-tag: "&cYou must hold a Name Tag in your main hand."
  empty-name: "&cPlease provide a non-empty name."
  too-long: "&cName exceeds the maximum length of {max} characters."
  not-enough-xp: "&cYou need {cost} XP levels to rename a name tag."
  reloaded: "&aNameTagFree configuration reloaded."
  no-permission: "&cYou do not have permission to use that command."
  player-only: "&cThis command can only be used by a player."
  usage-nametag: "&eUsage: /nametag <name>"
  usage-nametagfree: "&eUsage: /nametagfree <rename <name>|reload>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
