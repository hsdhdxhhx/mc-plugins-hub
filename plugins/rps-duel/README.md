---
name: RpsDuel
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/rps-duel/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/rps-duel/RpsDuel-1.0.0.jar
summary: Lightweight Rock-Paper-Scissors duel plugin for players with challenge timeouts and chat results.
---
# RpsDuel

RpsDuel lets players challenge each other to Rock-Paper-Scissors duels with configurable timeouts and result announcements.

## Features
- Challenge any online player with `/rps <player>`
- Accept or decline challenges with `/rps accept` and `/rps deny`
- Automatic expiration timer for unanswered challenges
- Configurable choice labels and broadcast scope

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/rps <player>` | Challenge a player | `rpsduel.use` | True |
| `/rps accept` / `deny` | Respond to a challenge | `rpsduel.use` | True |
| `/rps rock|paper|scissors` | Submit your duel choice | `rpsduel.use` | True |
| `/rps reload` | Reload `config.yml` | `rpsduel.reload` | OP |

## Default Configuration

```yaml
# RpsDuel configuration
challenge-timeout-seconds: 30
# Broadcast radius in blocks (0 = global, -1 = duel participants only)
broadcast-radius: -1

choices:
  rock: "Rock"
  paper: "Paper"
  scissors: "Scissors"

messages:
  prefix: "&8[&bRpsDuel&8] &r"
  challenge-sent: "&7Challenge sent to &f{target}&7. Expires in {seconds}s."
  challenge-received: "&f{challenger} &7challenged you to Rock-Paper-Scissors. Type &a/rps accept &7or &c/rps deny&7."
  challenge-accepted: "&7Duel started between &f{p1} &7and &f{p2}&7. Choose with &e/rps rock&7, &e/rps paper&7, or &e/rps scissors&7."
  challenge-denied: "&c{target} declined your Rock-Paper-Scissors challenge."
  challenge-denied-self: "&7You declined the challenge from &f{challenger}&7."
  challenge-expired: "&cThe Rock-Paper-Scissors challenge expired."
  choice-locked: "&7You selected &e{choice}&7. Waiting for your opponent."
  result-win: "&f{winner} &7defeated &f{loser} &7(&e{winner_choice} &7vs &e{loser_choice}&7)."
  result-draw: "&f{p1} &7and &f{p2} &7tied with &e{choice}&7."
  no-pending: "&cYou have no pending challenge."
  no-active-duel: "&cYou are not in an active duel."
  already-busy: "&cEither you or that player already has a pending or active duel."
  cannot-self: "&cYou cannot challenge yourself."
  player-not-found: "&cPlayer not found."
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can use this command."
  reloaded: "&aRpsDuel configuration reloaded."
  usage: "&7Usage: /rps <player|accept|deny|rock|paper|scissors|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
