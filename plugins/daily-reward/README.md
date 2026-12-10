---
name: DailyReward
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/daily-reward/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/daily-reward/DailyReward-1.0.0.jar
summary: "Lightweight daily check-in reward plugin for Paper with configurable items, XP, commands, and join reminders."
---
DailyReward is a lightweight, zero-dependency Paper plugin that lets players claim configurable daily rewards with `/daily` or `/dailyreward`. It supports rolling cooldowns or calendar-day resets stored in `data.yml`, plus optional join reminders.

## Features

- Configurable item rewards (with MiniMessage names and lore), XP points, and console commands
- Rolling 24-hour cooldown or fixed daily reset hour persisted in `data.yml`
- Optional delayed join reminder when a player's reward is ready to claim
- Full tab completion and admin subcommands for resetting player cooldowns and reloading config

## Commands & Permissions

| Command | Description | Permission | Default |
| :--- | :--- | :--- | :--- |
| `/daily` (`/dailyreward`, `/dailyreward claim`) | Claim your daily reward | `dailyreward.use` | `true` |
| `/dailyreward reset <player>` | Reset a player's claim cooldown | `dailyreward.admin` | `op` |
| `/dailyreward reload` | Reload `config.yml` and `data.yml` | `dailyreward.admin` | `op` |

## Configuration

```yaml
# Reset mode:
#   COOLDOWN - Wait a fixed number of hours after each claim.
#   DAILY    - Resets once per calendar day at the configured hour.
reset-mode: COOLDOWN
cooldown-hours: 24
daily-reset-hour: 0

join-reminder:
  enabled: true
  delay-ticks: 40

rewards:
  xp: 100
  items:
    - material: DIAMOND
      amount: 2
      name: "<aqua>Daily Diamond</aqua>"
      lore:
        - "<gray>Rewarded for daily check-in</gray>"
    - material: GOLDEN_APPLE
      amount: 1
  commands:
    - "say <player> claimed their daily reward!"

messages:
  prefix: "<gray>[<gold>DailyReward</gold>]</gray> "
  claimed: "<green>You claimed your daily reward!</green>"
  on-cooldown: "<red>You already claimed your daily reward. Next claim in <yellow><time></yellow>.</red>"
  join-reminder: "<yellow>Your daily reward is ready! Run <gold>/daily</gold> to claim it.</yellow>"
  reloaded: "<green>Configuration and data reloaded.</green>"
  reset-success: "<green>Reset daily reward cooldown for <white><player></white>.</green>"
  player-not-found: "<red>Player <white><player></white> has no recorded claim data.</red>"
  no-permission: "<red>You do not have permission to do that.</red>"
  player-only: "<red>Only players can claim daily rewards.</red>"
  usage: "<gray>Usage: <white>/dailyreward [claim|reset <player>|reload]</white></gray>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
