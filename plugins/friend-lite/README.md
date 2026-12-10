---
name: FriendLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/friend-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/friend-lite/FriendLite-1.0.0.jar
summary: Lightweight friend list with persistent storage and online join or quit alerts.
---
# FriendLite

FriendLite lets players maintain a personal friend list and receive notifications when their friends join or leave the server.

## Features
- Send, accept, deny, and remove friend requests with `/friend`
- Persistent friendship storage in `friends.yml`
- Configurable join and quit notifications for online friends
- Tab completion and reloadable configuration

## Commands and Permissions
| Command | Description | Permission |
| --- | --- | --- |
| `/friend add <player>` | Send a friend request | `friendlite.use` |
| `/friend accept <player>` | Accept a pending friend request | `friendlite.use` |
| `/friend deny <player>` | Deny a pending friend request | `friendlite.use` |
| `/friend remove <player>` | Remove an existing friend | `friendlite.use` |
| `/friend list` | View your friends and their online status | `friendlite.use` |
| `/friend reload` | Reload `config.yml` | `friendlite.reload` |

## Default Configuration
```yaml
prefix: "&8[&bFriend&8] &r"
notify-join: true
notify-quit: true
join-message: "&a{player} &7is now online."
quit-message: "&c{player} &7went offline."
max-friends: 50
messages:
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can use this command."
  player-not-found: "&cPlayer not found or offline."
  cannot-add-self: "&cYou cannot add yourself as a friend."
  already-friends: "&eYou are already friends with {player}."
  request-already-sent: "&eYou already sent a request to {player}."
  request-sent: "&aFriend request sent to {player}."
  request-received: "&e{player} sent you a friend request. Use &a/friend accept {player}&e."
  no-pending-request: "&cNo pending friend request from {player}."
  request-accepted: "&aYou are now friends with {player}."
  request-denied: "&eDenied friend request from {player}."
  removed: "&eRemoved {player} from your friends."
  not-friends: "&cYou are not friends with {player}."
  max-friends-reached: "&cYou have reached the maximum friend limit."
  reloaded: "&aFriendLite configuration reloaded."
```

## Requirements
Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
