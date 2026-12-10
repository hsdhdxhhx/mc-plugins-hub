---
name: KitLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/kit-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/kit-lite/KitLite-1.0.0.jar
summary: Lightweight kit claiming plugin with per-kit cooldowns and permissions for Paper 26.x.
---
KitLite is a lightweight kit claiming plugin for Paper 26.x servers with configurable items, per-kit permissions, and persistent cooldowns.

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Features

- Claim configured kits with `/kit <name>`, list accessible kits with `/kit list`, and reload config with `/kit reload`.
- Configure item materials, amounts, custom display names, lore, and enchantments via `config.yml`.
- Enforce per-kit permissions (`kitlite.kit.<name>`) and per-kit cooldowns persisted in `cooldowns.yml`.
- Drop overflow items naturally at the player's location when their inventory is full.

## Commands and Permissions

| Command / Node | Description | Default |
| --- | --- | --- |
| `/kit <name>` | Claim the specified kit | `kitlite.use` + `kitlite.kit.<name>` |
| `/kit list` | List kits you have permission to claim | `kitlite.use` |
| `/kit reload` | Reload `config.yml` | `kitlite.admin` |
| `kitlite.use` | Access `/kit` and `/kit list` | `true` |
| `kitlite.kit.<name>` | Permission to claim a specific kit | `op` |
| `kitlite.bypass.cooldown` | Bypass all kit cooldowns | `op` |
| `kitlite.admin` | Access `/kit reload` | `op` |

## Default Configuration

```yaml
kits:
  starter:
    cooldown: 86400
    items:
      - material: STONE_SWORD
        amount: 1
        name: "&aStarter Sword"
        enchantments:
          sharpness: 1
      - material: STONE_PICKAXE
        amount: 1
        name: "&aStarter Pickaxe"
        enchantments:
          efficiency: 1
      - material: LEATHER_CHESTPLATE
        amount: 1
      - material: TORCH
        amount: 16
  food:
    cooldown: 3600
    items:
      - material: COOKED_BEEF
        amount: 16
      - material: GOLDEN_APPLE
        amount: 2

messages:
  prefix: "&8[&6KitLite&8] &r"
  only-players: "&cOnly players can claim kits."
  no-permission: "&cYou do not have permission to do that."
  usage: "&eUsage: /kit <name|list|reload>"
  kit-not-found: "&cKit '{kit}' does not exist."
  kit-claimed: "&aYou claimed the '{kit}' kit."
  kit-cooldown: "&cYou must wait {time} before claiming '{kit}' again."
  kit-list-header: "&6Available kits: &f"
  kit-list-empty: "&eNo kits are available to you."
  reloaded: "&aKitLite configuration reloaded."
```

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
