---
name: ExpBank
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/exp-bank/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/exp-bank/ExpBank-1.0.0.jar
summary: "Experience bank for Paper with YAML persistence, player XP transfers, and Experience Bottle conversion."
---
# ExpBank

A lightweight Paper plugin providing a persistent experience bank with player transfers and Experience Bottle conversion.

## Features
- Deposit and withdraw XP with accurate level-to-point calculation
- Persistent player balances stored in `data.yml`
- Transfer banked XP to other players with `/expbank pay`
- Convert banked XP into Experience Bottles with `/expbank bottle`
- Configurable maximum balance, minimum transaction amount, and percentage fee

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/expbank deposit <amount\|all>` | Deposit XP into your bank | `expbank.use` | `true` |
| `/expbank withdraw <amount\|all>` | Withdraw XP from your bank | `expbank.use` | `true` |
| `/expbank balance` | Check your bank balance | `expbank.use` | `true` |
| `/expbank balance <player>` | Check another player's balance | `expbank.balance.others` | `op` |
| `/expbank pay <player> <amount>` | Send banked XP to another player | `expbank.pay` | `true` |
| `/expbank bottle <count>` | Convert banked XP into Experience Bottles | `expbank.bottle` | `true` |
| Bypass fee | Skip withdrawal and transfer fees | `expbank.bypassfee` | `op` |
| `/expbank reload` | Reload `config.yml` | `expbank.reload` | `op` |

## Configuration

```yaml
max-balance: 100000
min-amount: 10
tax-percent: 0.0
xp-per-bottle: 7
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
