---
name: PistonGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/piston-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/piston-guard/PistonGuard-1.0.0.jar
summary: "Prevents piston-based TNT, rail, carpet, coral, gravity block, chunk-boundary, and portal duplication exploits."
---
PistonGuard prevents common piston-based item and block duplication exploits on Paper servers. It inspects piston extend and retract events to block restricted block movements, oversized push chains, chunk-boundary crossings, and portal interactions.

## Features

- Blocks piston movement of TNT, rails, carpets, coral fans, and custom restricted materials.
- Prevents gravity blocks from being pushed or pulled alongside slime or honey blocks.
- Enforces a configurable maximum block push/pull limit per piston event.
- Protects chunk boundaries and Nether/End portals from piston manipulation.
- Sends rate-limited alerts to staff with `pistonguard.notify` and supports live reloads.

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/pistonguard reload` (`/pg reload`) | Reloads `config.yml` without restarting. | `op` |
| `pistonguard.admin` | Grants access to `/pistonguard`. | `op` |
| `pistonguard.notify` | Receives rate-limited alerts when a piston is blocked. | `op` |

## Default `config.yml`

```yaml
# PistonGuard Configuration

enabled: true

# Maximum number of blocks a single piston can push or pull (0 or negative to disable).
max-push-blocks: 12

# Protection rules
protections:
  block-tnt: true
  block-rails: true
  block-carpets: true
  block-coral-fans: true
  block-gravity-with-slime-honey: true
  block-chunk-boundary: true
  block-portal-interaction: true

# Additional block materials to prevent pistons from moving (matched via Material.matchMaterial).
restricted-blocks:
  - TNT

# Worlds where PistonGuard checks are skipped.
exempt-worlds: []

# Staff notifications
notifications:
  notify-admins: true
  log-blocked: false
  cooldown-seconds: 10
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
