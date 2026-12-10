---
name: RecipeUnlock
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/recipe-unlock/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/recipe-unlock/RecipeUnlock-1.0.0.jar
summary: Automatically unlocks all server recipes on join or by command with namespace and recipe exclusions.
---
# RecipeUnlock

RecipeUnlock automatically unlocks all server recipes for players when they join or on demand via command. It supports namespace and recipe key exclusions, per-player opt-out toggles, and MiniMessage formatting.

## Features

- Automatically discovers all `Keyed` server recipes from `Bukkit.recipeIterator()` on player join
- Exclude specific namespaces or individual `namespace:key` recipes in `config.yml`
- Per-player `/recipeunlock toggle` preference stored persistently in player data
- Manual `/recipeunlock unlock [player]` command for self or target players
- Configurable MiniMessage notifications and live `/recipeunlock reload` support

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/recipeunlock unlock [player]` | Unlock all eligible recipes for yourself or another player | `true` / `op` |
| `/recipeunlock toggle` | Toggle automatic recipe unlocking on join | `true` |
| `/recipeunlock reload` | Reload `config.yml` | `op` |
| `recipeunlock.use` | Base permission for `/recipeunlock` | `true` |
| `recipeunlock.auto` | Allow automatic recipe unlocking on join | `true` |
| `recipeunlock.unlock` | Allow `/recipeunlock unlock` for yourself | `true` |
| `recipeunlock.unlock.others` | Allow `/recipeunlock unlock <player>` | `op` |
| `recipeunlock.toggle` | Allow `/recipeunlock toggle` | `true` |
| `recipeunlock.reload` | Allow `/recipeunlock reload` | `op` |

## Configuration

```yaml
# RecipeUnlock Configuration

# Automatically unlock all eligible recipes when a player joins the server.
auto-unlock-on-join: true

# Send a chat message when recipes are automatically unlocked on join.
notify-on-join: false

# Delay in ticks after join before unlocking recipes (20 ticks = 1 second).
join-delay-ticks: 5

# List of recipe namespaces to exclude from unlocking (case-insensitive).
exclude-namespaces: []

# List of specific recipe keys to exclude in "namespace:key" format (case-insensitive).
exclude-recipes: []

# Plugin messages using MiniMessage format.
messages:
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>This command can only be used by a player.</red>"
  player-not-found: "<red>Player '<player>' is not online.</red>"
  unlocked-self: "<green>Unlocked <count> new recipe(s).</green>"
  unlocked-none: "<gray>All eligible recipes are already unlocked.</gray>"
  unlocked-other: "<green>Unlocked <count> new recipe(s) for <player>.</green>"
  unlocked-other-none: "<gray><player> already has all eligible recipes unlocked.</gray>"
  toggle-enabled: "<green>Automatic recipe unlocking on join is now enabled.</green>"
  toggle-disabled: "<yellow>Automatic recipe unlocking on join is now disabled.</yellow>"
  reloaded: "<green>RecipeUnlock configuration reloaded.</green>"
  usage: "<yellow>Usage: /recipeunlock <unlock [player]|toggle|reload></yellow>"
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
