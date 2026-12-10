---
name: LinkGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/link-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/link-guard/LinkGuard-1.0.0.jar
summary: Block unauthorized URLs and domain links in player chat with a configurable whitelist.
---
# LinkGuard

LinkGuard monitors chat messages for unauthorized URLs and blocks them unless the domain is whitelisted or the player has bypass permission.

## Features
- Detects HTTP/HTTPS URLs and common domain patterns in `AsyncChatEvent`
- Configurable domain whitelist with runtime `allow` and `remove` commands
- Optional staff alert notifications when a link is blocked
- Bypass permission (`linkguard.bypass`) for trusted players and staff

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/linkguard list` | List whitelisted domains | `linkguard.admin` |
| `/linkguard allow <domain>` | Add a domain to the whitelist | `linkguard.admin` |
| `/linkguard remove <domain>` | Remove a domain from the whitelist | `linkguard.admin` |
| `/linkguard reload` | Reload `config.yml` | `linkguard.admin` |

## Default Configuration
```yaml
prefix: "&8[&cLinkGuard&8] &r"
notify-staff: true
whitelist:
  - "modrinth.com"
  - "papermc.io"
  - "minecraft.net"
messages:
  no-permission: "&cYou do not have permission to do that."
  blocked: "&cPosting unauthorized links is not allowed."
  staff-alert: "&e{player} tried to post a blocked link: &7{message}"
  added: "&aAdded {domain} to whitelist."
  removed: "&eRemoved {domain} from whitelist."
  not-found: "&c{domain} is not in the whitelist."
  reloaded: "&aLinkGuard configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
