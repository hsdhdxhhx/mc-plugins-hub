---
name: HoeHarvest
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/hoe-harvest/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/hoe-harvest/HoeHarvest-1.0.0.jar
summary: "Area crop harvesting with hoes for Paper servers, with configurable radius, automatic replanting, and durability cost."
---
HoeHarvest allows players to harvest mature crops in a configurable area by right-clicking with a hoe. It supports automatic replanting, Fortune drops, and Unbreaking-aware durability consumption.

## Features
- Right-click any mature crop (`Wheat`, `Carrots`, `Potatoes`, `Beetroots`, `Nether Wart`) with a hoe to harvest in a `(2r + 1) x (2r + 1)` area.
- Automatically replants harvested crops at age 0 by consuming one seed or crop item from the drops or player inventory.
- Consumes hoe durability per harvested crop while respecting the Unbreaking enchantment, with an option to prevent breaking at 1 durability.
- Per-player toggle stored persistently, plus optional sneak bypass for single-block harvesting.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/hoeharvest toggle` | Toggle personal area harvesting | `hoeharvest.toggle` | `true` |
| `/hoeharvest status` | View current harvest settings and toggle state | `hoeharvest.use` | `true` |
| `/hoeharvest radius <n>` | Set the harvest radius | `hoeharvest.admin` | `op` |
| `/hoeharvest reload` | Reload `config.yml` | `hoeharvest.admin` | `op` |
| - | Use area harvesting with a hoe | `hoeharvest.use` | `true` |

## Configuration

```yaml
enabled: true
radius: 1
max-radius: 5
replant: true
consume-durability: true
prevent-break: true
respect-sneak: true
sound: "block.crop.break"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
