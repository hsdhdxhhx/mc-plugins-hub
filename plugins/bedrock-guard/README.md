---
name: BedrockGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/bedrock-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/bedrock-guard/BedrockGuard-1.0.0.jar
summary: Prevents bedrock-breaking exploits and restricts Nether roof access on Paper 26.x servers.
---
BedrockGuard prevents bedrock-breaking exploits and optionally restricts player access to the Nether roof on Paper 26.x servers. It requires no external dependencies and uses configurable event checks to protect world boundaries.

## Features

- Blocks headless piston exploits, piston push/pull bedrock removal, and explosion damage to bedrock.
- Prevents huge mushroom, tree, portal, entity, and fluid/dragon-egg bedrock replacement.
- Optional Nether roof protection at configurable Y-levels with automatic safe teleportation below the roof and ender-pearl/building restrictions.
- Configurable staff bypass permission (`bedrockguard.bypass`), optionally restricted to Creative mode.
- Runtime status inspection and configuration reloading via `/bedrockguard`.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/bedrockguard status` (`/bg status`) | View active protection settings and blocked attempt counts. | `op` (`bedrockguard.admin`) |
| `/bedrockguard reload` (`/bg reload`) | Reload `config.yml` without restarting the server. | `op` (`bedrockguard.reload`) |
| `bedrockguard.admin` | Access `/bedrockguard status` and administrative subcommands. | `op` |
| `bedrockguard.reload` | Permission to reload the plugin configuration. | `op` |
| `bedrockguard.bypass` | Bypass bedrock and Nether roof restrictions. | `op` |

## Configuration

```yaml
# BedrockGuard Configuration

# Bypass rules for staff with the bedrockguard.bypass permission
bypass:
  enabled: true
  require-creative: true

# Protection against bedrock-breaking exploits
protection:
  prevent-block-break: true
  prevent-piston-exploits: true
  prevent-headless-pistons: true
  prevent-explosions: true
  prevent-structure-growth: true
  prevent-portal-replacement: true
  prevent-entity-changes: true
  prevent-fluid-and-egg-transfer: true

# Optional Nether roof protection (Y >= y-level in Nether worlds)
nether-roof:
  enabled: true
  y-level: 127
  teleport-down: true
  prevent-building: true
  prevent-pearl-glitch: true

# Minimum interval in milliseconds between warning messages sent to the same player
notify-cooldown-ms: 3000

messages:
  prefix: "&8[&7BedrockGuard&8] &r"
  bedrock-protected: "&cYou cannot break or alter bedrock."
  nether-roof-blocked: "&cAccess to the Nether roof is disabled."
  nether-roof-teleported: "&eYou have been moved below the Nether roof."
  nether-roof-build-blocked: "&cBuilding on the Nether roof is disabled."
  no-permission: "&cYou do not have permission to use this command."
  reloaded: "&aConfiguration reloaded."
  usage: "&7Usage: /bedrockguard <reload|status>"
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
