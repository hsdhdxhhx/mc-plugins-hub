---
name: QuickSort
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/quick-sort/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/quick-sort/QuickSort-1.0.0.jar
summary: "Sneak and right-click chests, barrels, shulker boxes, or ender chests to merge stacks and sort items by material."
---
QuickSort lets players sneak and right-click chests, barrels, shulker boxes, and ender chests to merge matching item stacks and sort contents by material name.

## Features

- Supports single chests, double chests, barrels, shulker boxes, and ender chests
- Merges partial stacks of identical items before sorting
- Orders items alphabetically by material key, display name, and stack size
- Configurable container types, actionbar message, sound feedback, and per-player toggle

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/quicksort [toggle\|on\|off]` | Toggle or set personal quick sorting (alias: `/qs`) | `quicksort.toggle` (true) |
| `/quicksort reload` | Reload `config.yml` from disk | `quicksort.reload` (op) |
| `quicksort.use` | Sneak and right-click containers to sort them | `true` |
| `quicksort.toggle` | Use `/quicksort` to toggle personal quick sorting | `true` |
| `quicksort.reload` | Use `/quicksort reload` | `op` |

## Default Configuration

```yaml
# QuickSort configuration

enabled: true

containers:
  chest: true
  barrel: true
  shulker-box: true
  ender-chest: true

feedback:
  actionbar:
    enabled: true
    message: "<green>Container sorted.</green>"
  sound:
    enabled: true
    key: "minecraft:ui.button.click"
    volume: 0.5
    pitch: 1.2
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
