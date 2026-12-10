---
name: StackRefill
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/stack-refill/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/stack-refill/StackRefill-1.0.0.jar
summary: Automatically refills depleted hand stacks from matching inventory items with a per-player toggle.
---
A lightweight, zero-dependency Paper plugin that automatically refills your hand when a block or consumable stack runs out, using matching items from your inventory.

## Features

- Automatic refill for both main hand and off-hand when placing the last block or using the last consumable
- Per-player toggle persisted in `players.yml` (`/stackrefill`, `/sr`, `/refill`)
- Configurable exact metadata matching (`ItemStack#isSimilar`) or material-only matching
- Optional creative mode ignore and pickup sound feedback
- MiniMessage formatting support for all plugin messages

## Commands & Permissions

| Command | Description | Permission | Default |
| :--- | :--- | :--- | :--- |
| `/stackrefill` (`/sr`, `/refill`) | Toggle automatic stack refilling | `stackrefill.use` | `true` |
| `/stackrefill on` | Enable automatic stack refilling | `stackrefill.use` | `true` |
| `/stackrefill off` | Disable automatic stack refilling | `stackrefill.use` | `true` |
| `/stackrefill status` | Check your current refill setting | `stackrefill.use` | `true` |
| `/stackrefill reload` | Reload `config.yml` | `stackrefill.reload` | `op` |

## Default Configuration

```yaml
# Default toggle state for players who have not set a preference
default-enabled: true

# Feature toggles
refill-blocks: true
refill-consumables: true
ignore-creative: true

# When true, only refills with stacks that match item metadata (ItemStack#isSimilar)
# When false, matches any stack of the same Material
match-exact-item: true

# Sound feedback when a stack is refilled
sound:
  enabled: true
  volume: 0.4
  pitch: 1.2

# Plugin messages (MiniMessage)
messages:
  prefix: "<gray>[<aqua>StackRefill</aqua>]</gray> "
  no-permission: "<red>You do not have permission to do that.</red>"
  players-only: "<red>This command can only be used by players.</red>"
  enabled: "<green>Automatic stack refill is now enabled.</green>"
  disabled: "<yellow>Automatic stack refill is now disabled.</yellow>"
  status-enabled: "<gray>Automatic stack refill is currently <green>enabled</green>.</gray>"
  status-disabled: "<gray>Automatic stack refill is currently <yellow>disabled</yellow>.</gray>"
  reloaded: "<green>Configuration reloaded.</green>"
  usage: "<yellow>Usage: /stackrefill [toggle|on|off|status|reload]</yellow>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
