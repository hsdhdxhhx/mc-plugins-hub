---
name: CoinFlip
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/coin-flip/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/coin-flip/CoinFlip-1.0.0.jar
summary: "Lightweight coin flip command with optional guesses, cooldowns, and configurable broadcast range."
---
# CoinFlip

CoinFlip adds a simple `/coinflip` command for flipping a two-sided coin in chat with optional outcome guessing.

## Features
- Flip a coin with `/coinflip` or `/cf`
- Optional `heads` or `tails` guess with win/loss output
- Configurable cooldown and global or radius-based broadcast
- Customizable labels and color-coded messages

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/coinflip [heads|tails]` | Flip a coin with an optional guess | `coinflip.use` | True |
| `/coinflip reload` | Reload `config.yml` | `coinflip.reload` | OP |

## Default Configuration

```yaml
# CoinFlip configuration
cooldown-seconds: 3
# Broadcast radius in blocks (0 = global broadcast)
broadcast-radius: 0

labels:
  heads: "Heads"
  tails: "Tails"

messages:
  prefix: "&8[&eCoinFlip&8] &r"
  result-plain: "&f{player} &7flipped a coin and got &e{result}&7."
  result-win: "&f{player} &7guessed &e{guess} &7and &awon &7(&e{result}&7)."
  result-lose: "&f{player} &7guessed &e{guess} &7and &clost &7(&e{result}&7)."
  cooldown: "&cPlease wait {seconds}s before flipping again."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can flip a coin."
  reloaded: "&aCoinFlip configuration reloaded."
  usage: "&7Usage: /coinflip [heads|tails|reload]"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
