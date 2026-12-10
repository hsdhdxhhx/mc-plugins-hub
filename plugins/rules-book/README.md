---
name: RulesBook
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/rules-book/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/rules-book/RulesBook-1.0.0.jar
summary: Give a configurable written rules book to new players and on command.
---
# RulesBook

RulesBook automatically gives a configured written book to first-time players and lets any player open the rules with `/rules`.

## Features
- Automatically gives the rules book on a player's first join
- Opens the rules book directly with `/rules` without inventory clutter
- Supports `&` color codes in title, author, and multi-line pages
- Admin command to give the book to a player or reload `config.yml`

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/rules` | Open the server rules book | `rulesbook.use` |
| `/rules give <player>` | Give a physical rules book to a player | `rulesbook.give` |
| `/rules reload` | Reload `config.yml` | `rulesbook.reload` |

## Default Configuration
```yaml
prefix: "&8[&aRules&8] &r"
give-on-first-join: true
book:
  title: "&6Server Rules"
  author: "Server Staff"
  pages:
    - "&1&lWelcome!
&0Please read our rules:
&21. &0Respect all players.
&22. &0No griefing or stealing."
    - "&1&lChat Rules
&23. &0No spamming or advertising.
&24. &0Listen to staff members."
messages:
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can open the book."
  player-not-found: "&cPlayer not found or offline."
  book-given: "&aGave the rules book to {player}."
  reloaded: "&aRulesBook configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
