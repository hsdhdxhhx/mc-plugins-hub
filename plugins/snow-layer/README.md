---
name: SnowLayer
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/snow-layer/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/snow-layer/SnowLayer-1.0.0.jar
summary: Gradual snow layer accumulation during snowfall in snowy biomes with optional melting and warmth decay.
---
# SnowLayer

SnowLayer gradually stacks snow layers in snowy biomes during snowfall and optionally melts them when the weather clears or heat sources are nearby.

## Features

- Accumulates snow layers up to a configurable maximum height during storms in cold biomes.
- Optionally converts full 8-layer snow into solid snow blocks to form deeper snowdrifts.
- Melts excess snow gradually in clear weather while optionally preserving a base layer.
- Detects nearby heat-emitting blocks such as torches, campfires, lanterns, and furnaces to melt surrounding snow.
- Configurable sampling rate, biome restrictions, leaf accumulation, and per-world filtering.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/snowlayer reload` | Reload `config.yml` settings | `snowlayer.reload` | `op` |
| `/snowlayer toggle` | Enable or disable snow accumulation | `snowlayer.toggle` | `op` |
| `/snowlayer status` | View current plugin status and settings | `snowlayer.status` | `op` |

`snowlayer.admin` grants all SnowLayer permissions and defaults to `op`.

## Configuration

```yaml
enabled: true
check-interval-ticks: 40
samples-per-chunk: 2
max-layers: 8
convert-full-to-block: true
max-stacked-blocks: 2
accumulation-chance: 0.35
require-snowy-biome: true
accumulate-on-leaves: true
melt-on-clear-weather: true
preserve-base-layer: true
melt-chance: 0.15
melt-near-warmth: true
warmth-radius: 3
warmth-blocks:
  - TORCH
  - WALL_TORCH
  - SOUL_TORCH
  - SOUL_WALL_TORCH
  - LANTERN
  - SOUL_LANTERN
  - CAMPFIRE
  - SOUL_CAMPFIRE
  - GLOWSTONE
  - SEA_LANTERN
  - SHROOMLIGHT
  - MAGMA_BLOCK
  - LAVA
  - FIRE
  - SOUL_FIRE
  - FURNACE
  - BLAST_FURNACE
  - SMOKER
  - JACK_O_LANTERN
worlds: []
```

## Requirements

- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support

If you find this plugin useful, consider supporting development:

- Bitcoin (BTC): `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
