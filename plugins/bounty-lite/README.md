---
name: BountyLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/bounty-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/bounty-lite/BountyLite-1.0.0.jar
summary: Zero-dependency item-based player bounty system for Paper 26.x.
---
BountyLite is a zero-dependency, item-based player bounty plugin for Paper 26.x servers. Players place bounties using configurable inventory items, and killers claim those items upon defeating a target.

- Configurable item currency resolved via `Material.matchMaterial` (defaults to `DIAMOND`)
- Automatic item payout to the killer's inventory, dropping any overflow at the killer's location
- Persistent active bounty storage in `bounties.yml` across server restarts
- Server-wide announcements and MiniMessage formatting support
- Tab-completed `/bounty` subcommands with granular permission nodes

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/bounty set <player> <amount>` | Place or add to a player's bounty | `bountylite.set` | `true` |
| `/bounty check <player>` | View a player's active bounty | `bountylite.check` | `true` |
| `/bounty list [page]` | List active bounties sorted by amount | `bountylite.list` | `true` |
| `/bounty remove <player>` | Remove an active bounty | `bountylite.remove` | `op` |
| `/bounty reload` | Reload `config.yml` and `bounties.yml` | `bountylite.reload` | `op` |

Parent permissions: `bountylite.use` (includes `set`, `check`, `list`, default `true`) and `bountylite.admin` (includes `remove`, `reload`, default `op`).

## Default Configuration

```yaml
# Item material used as bounty currency (resolved via Material.matchMaterial).
# Examples: DIAMOND, EMERALD, GOLD_INGOT, NETHERITE_INGOT
currency-item: DIAMOND

# Minimum and maximum total bounty amount allowed on a single target.
min-bounty: 1
max-bounty: 256

# Whether players can place a bounty on themselves.
allow-self-bounty: false

# Whether players can place bounties on offline players who have joined before.
allow-offline-target: true

# Broadcast settings.
broadcast-set: true
broadcast-claim: true

# Messages support MiniMessage formatting.
messages:
  prefix: "<gold>[BountyLite]</gold> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  player-only: "<red>Only players can use this command.</red>"
  invalid-usage: "<red>Usage: /bounty <set|check|list|remove|reload></red>"
  invalid-amount: "<red>Amount must be a positive integer.</red>"
  below-minimum: "<red>Minimum bounty amount is <amount> <item>.</red>"
  above-maximum: "<red>Total bounty on <target> cannot exceed <max> <item>.</red>"
  self-bounty-disabled: "<red>You cannot place a bounty on yourself.</red>"
  target-not-found: "<red>Player '<target>' not found.</red>"
  target-offline: "<red>Player '<target>' must be online to receive a bounty.</red>"
  insufficient-items: "<red>You need <amount> <item> in your inventory.</red>"
  bounty-set: "<green>Placed <amount> <item> bounty on <target> (total: <total> <item>).</green>"
  bounty-set-broadcast: "<yellow><sender> placed a <amount> <item> bounty on <target> (total: <total> <item>).</yellow>"
  bounty-check: "<yellow><target> has an active bounty of <amount> <item>.</yellow>"
  bounty-check-none: "<gray><target> has no active bounty.</gray>"
  bounty-list-empty: "<gray>There are no active bounties.</gray>"
  bounty-list-header: "<gold>Active Bounties (Page <page>/<pages>):</gold>"
  bounty-list-entry: "<yellow><rank>. <target></yellow> <gray>-</gray> <aqua><amount> <item></aqua>"
  bounty-remove-success: "<green>Removed active bounty of <amount> <item> from <target>.</green>"
  bounty-remove-none: "<gray><target> has no active bounty to remove.</gray>"
  bounty-claimed-broadcast: "<gold><killer> claimed the <amount> <item> bounty on <target>!</gold>"
  bounty-claimed-drop: "<yellow>Your inventory was full; remaining bounty items were dropped at your feet.</yellow>"
  reloaded: "<green>BountyLite configuration and bounties reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
