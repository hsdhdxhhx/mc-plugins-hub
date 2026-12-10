---
name: CustomRecipe
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/custom-recipe/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/custom-recipe/CustomRecipe-1.0.0.jar
summary: "Define custom shaped, shapeless, and furnace recipes in config.yml with custom names, lore, and enchantments."
---
# CustomRecipe

CustomRecipe is a lightweight Paper plugin for defining shaped, shapeless, and furnace recipes in `config.yml`. Recipe results support custom display names, lore, custom model data, and enchantments, with clean recipe unregistration and re-registration on reload.

## Features

- Define shaped, shapeless, and furnace smelting recipes in `config.yml`
- Customize result items with MiniMessage display names, lore, and custom model data
- Apply enchantments using standard Minecraft namespaced keys via `Registry.ENCHANTMENT`
- Inspect loaded recipes in-game with `/customrecipe list` and `/customrecipe info <id>`
- Unregister and re-register all plugin recipes on `/customrecipe reload`

## Commands and Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/customrecipe list` | List all registered custom recipes | `customrecipe.use` | `true` |
| `/customrecipe info <id>` | View details for a specific custom recipe | `customrecipe.use` | `true` |
| `/customrecipe reload` | Unregister and reload recipes from `config.yml` | `customrecipe.admin` | `op` |

## Configuration

```yaml
recipes:
  emerald_blade:
    type: shaped
    shape:
      - " E "
      - " E "
      - " S "
    ingredients:
      E: emerald
      S: stick
    result:
      material: diamond_sword
      amount: 1
      display-name: "<green>Emerald Blade</green>"
      lore:
        - "<gray>Forged from compressed emeralds.</gray>"
      custom-model-data: 1001
      enchantments:
        sharpness: 3
        unbreaking: 2

  quick_string:
    type: shapeless
    ingredients:
      - white_wool
    result:
      material: string
      amount: 4

  smelted_leather:
    type: furnace
    input: rotten_flesh
    experience: 0.35
    cooking-time: 200
    result:
      material: leather
      amount: 1
```

## Requirements

Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
