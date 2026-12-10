---
name: EmoteLite
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/emote-lite/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/emote-lite/EmoteLite-1.0.0.jar
summary: "Command-based player emotes with configurable actions, cooldowns, aliases, and optional broadcast radius for Paper 26.x."
---
EmoteLite adds command-based player emotes to Paper servers with configurable self and targeted action messages. All emotes, aliases, cooldowns, and broadcast radius settings can be adjusted in `config.yml` and reloaded in-game.

## Features

- Configurable emote actions with separate self and targeted message templates (`{player}` and `{target}` placeholders).
- Per-emote aliases and full tab completion for emote names, aliases, and online player targets.
- Per-player cooldowns with a bypass permission node.
- Optional block-radius broadcasting per world or server-wide global broadcasting.
- Adventure `Component` formatting using ampersand color codes (`&`) without deprecated APIs.

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/emote <action> [player]` | Perform an emote alone or toward a player | `emotelite.use` | Everyone |
| `/emote list` | List all configured emotes and aliases | `emotelite.use` | Everyone |
| `/emote reload` | Reload `config.yml` | `emotelite.reload` | OP |
| — | Bypass emote cooldowns | `emotelite.bypass.cooldown` | OP |

Command aliases: `/e`, `/emotes`.

## Default Configuration

```yaml
# EmoteLite Configuration

# Cooldown between emotes in seconds (0 to disable).
cooldown-seconds: 3

# Broadcast radius in blocks (-1 for global broadcast).
broadcast-radius: -1

# Whether a player can target themselves with /emote <action> <self>.
allow-self-target: false

messages:
  prefix: "&8[&bEmoteLite&8] &r"
  no-permission: "&cYou do not have permission to do that."
  player-only: "&cOnly players can perform emotes."
  usage: "&7Usage: &f/emote <action|list|reload> [player]"
  unknown-emote: "&cUnknown emote: &f{emote}&c. Use &f/emote list &cto see available emotes."
  player-not-found: "&cPlayer &f{target} &ccould not be found."
  cannot-target-self: "&cYou cannot target yourself with this emote."
  cooldown: "&cPlease wait &f{seconds}s &cbefore using another emote."
  reloaded: "&aConfiguration reloaded."
  list-header: "&7Available emotes (&f{count}&7):"
  list-item: "&8- &b{emote}"
  list-item-aliases: "&8- &b{emote} &7(aliases: {aliases})"
  list-empty: "&7No emotes are configured."

emotes:
  hug:
    self: "&e{player} &7needs a hug."
    target: "&e{player} &7gives &e{target} &7a hug."
    aliases: []
  wave:
    self: "&e{player} &7waves hello."
    target: "&e{player} &7waves at &e{target}&7."
    aliases:
      - hi
  clap:
    self: "&e{player} &7claps."
    target: "&e{player} &7claps for &e{target}&7."
    aliases:
      - applaud
  shrug:
    self: "&e{player} &7shrugs."
    target: "&e{player} &7shrugs at &e{target}&7."
    aliases: []
  slap:
    self: "&e{player} &7slaps themselves."
    target: "&e{player} &7slaps &e{target}&7."
    aliases: []
  highfive:
    self: "&e{player} &7raises a hand for a high five."
    target: "&e{player} &7high-fives &e{target}&7."
    aliases:
      - hf
  dance:
    self: "&e{player} &7starts dancing."
    target: "&e{player} &7dances with &e{target}&7."
    aliases: []
  nod:
    self: "&e{player} &7nods."
    target: "&e{player} &7nods at &e{target}&7."
    aliases: []
```

## Requirements

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
