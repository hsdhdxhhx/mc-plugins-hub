---
name: PartyChat
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/party-chat/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/party-chat/PartyChat-1.0.0.jar
summary: "Private party chat channels with invites, member management, and toggleable chat mode."
---
# PartyChat

PartyChat provides lightweight private party channels so groups of players can communicate without cluttering global chat.

## Features
- Create parties, invite players, kick members, or disband with `/party`
- Send quick party messages using `/pc <message>` or toggle party chat mode
- Configurable chat format and party size limit
- Automatic cleanup when players disconnect

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/party create` | Create a new party | `partychat.use` |
| `/party invite <player>` | Invite a player to your party | `partychat.use` |
| `/party accept <player>` | Accept a party invite | `partychat.use` |
| `/party leave` | Leave your current party | `partychat.use` |
| `/party kick <player>` | Kick a member (leader only) | `partychat.use` |
| `/party disband` | Disband the party (leader only) | `partychat.use` |
| `/party list` | List current party members | `partychat.use` |
| `/party chat` | Toggle party chat mode | `partychat.use` |
| `/party reload` | Reload `config.yml` | `partychat.reload` |
| `/pc [message]` | Send a party message or toggle party chat | `partychat.use` |

## Default Configuration
```yaml
prefix: "&8[&dParty&8] &r"
chat-format: "&8[&dParty&8] &f{player}&7: &f{message}"
max-party-size: 8
messages:
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can use this command."
  already-in-party: "&cYou are already in a party."
  not-in-party: "&cYou are not in a party."
  not-leader: "&cOnly the party leader can do that."
  party-created: "&aParty created."
  party-disbanded: "&cThe party has been disbanded."
  player-not-found: "&cPlayer not found or offline."
  party-full: "&cYour party is full."
  invite-sent: "&aInvited {player} to the party."
  invite-received: "&e{player} invited you to a party. Use &a/party accept {player}&e."
  no-invite: "&cYou do not have a pending invite from {player}."
  joined-party: "&a{player} joined the party."
  left-party: "&e{player} left the party."
  kicked-member: "&c{player} was kicked from the party."
  chat-toggled-on: "&aParty chat mode enabled."
  chat-toggled-off: "&eParty chat mode disabled."
  reloaded: "&aPartyChat configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
