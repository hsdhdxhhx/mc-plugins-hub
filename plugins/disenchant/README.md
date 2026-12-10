---
name: Disenchant
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/disenchant/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/disenchant/Disenchant-1.0.0.jar
summary: Extract enchantments from items onto books via grindstone or command with configurable costs and filters.
---
# Disenchant

A lightweight Paper plugin that extracts enchantments from held items onto enchanted books via shift-right-click on a grindstone or `/disenchant`.

## Features
- Extract enchantments onto a single book or separate books per enchantment
- Shift-right-click a grindstone or run `/disenchant`
- Configurable XP level cost per enchantment with optional item destruction
- Curse handling (`KEEP`, `EXTRACT`, or `REMOVE`)
- Enchantment whitelist and blacklist using namespaced keys

## Commands & Permissions

| Command / Action | Description | Permission | Default |
| --- | --- | --- | --- |
| `/disenchant` (`/de`) | Extract enchantments from the held item | `disenchant.use` | `true` |
| Shift-right-click Grindstone | Extract enchantments via grindstone | `disenchant.grindstone` | `true` |
| Bypass level cost | Skip XP level cost when disenchanting | `disenchant.bypasscost` | `op` |
| `/disenchant reload` | Reload `config.yml` | `disenchant.reload` | `op` |

## Configuration

```yaml
grindstone-enabled: true
require-book: true
level-cost-per-enchant: 3
one-book-per-enchant: false
destroy-item: false
curse-mode: KEEP
filter-mode: BLACKLIST
enchantment-filter: []
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
