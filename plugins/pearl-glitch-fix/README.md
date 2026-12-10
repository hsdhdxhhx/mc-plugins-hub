---
name: PearlGlitchFix
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/pearl-glitch-fix/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/pearl-glitch-fix/PearlGlitchFix-1.0.0.jar
summary: "Prevents ender pearl wall-clipping, suffocation, and Nether bedrock ceiling glitches on Paper servers."
---
PearlGlitchFix prevents ender pearl wall-clipping, block suffocation, and Nether bedrock ceiling exploits on Paper servers. Unsafe pearl destinations are automatically adjusted to a nearby safe air block or cancelled with an optional pearl refund.

## Features

- Detects ender pearl landings inside solid blocks, slabs, stairs, fences, walls, glass panes, trapdoors, and doors using player bounding-box checks.
- Relocates unsafe landings to the nearest centered safe air block within a configurable search radius.
- Cancels teleports and refunds the ender pearl (outside Creative mode) when no safe destination exists nearby.
- Blocks ender pearl teleports onto or above the Nether bedrock ceiling and prevents throws while the player's head is inside a block.
- Supports per-world disabling, customizable messages, and live configuration reloading.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/pearlglitchfix reload` (`/pgf reload`) | Reloads `config.yml`. | `op` |
| `/pearlglitchfix status` (`/pgf status`) | Displays current settings and session counts. | `op` |
| `pearlglitchfix.admin` | Grants access to all plugin commands. | `op` |
| `pearlglitchfix.reload` | Allows reloading the plugin configuration. | `op` |
| `pearlglitchfix.bypass` | Bypasses all ender pearl checks and adjustments. | `false` |

## Default Configuration

```yaml
# PearlGlitchFix Configuration

enabled: true
adjust-landing: true
search-radius: 2
vertical-search-radius: 1
refund-pearl: true
prevent-bedrock-ceiling: true
nether-ceiling-y: 127.0
prevent-suffocating-throw: true
hitbox-margin: 0.3
disabled-worlds: []

messages:
  prefix: "&8[&bPearlGlitchFix&8] &r"
  adjusted: "&7Your ender pearl landing spot was adjusted to a safe location."
  blocked: "&cEnder pearl teleport blocked because the destination is unsafe."
  refunded: "&cEnder pearl teleport blocked; your pearl has been refunded."
  throw-blocked: "&cYou cannot throw an ender pearl while inside a block."
  reloaded: "&aConfiguration reloaded."
  no-permission: "&cYou do not have permission to use this command."
  usage: "&eUsage: /pearlglitchfix <reload|status>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
