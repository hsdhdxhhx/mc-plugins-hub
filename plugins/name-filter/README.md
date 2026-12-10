---
name: NameFilter
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/name-filter/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/name-filter/NameFilter-1.0.0.jar
summary: "Filter inappropriate player nicknames on login with blocked words, regex patterns, and length or character rules."
---
# NameFilter

NameFilter screens player nicknames during `AsyncPlayerPreLoginEvent` before they enter the server. Administrators can enforce blocked words, regular expression patterns, allowed character sets, and minimum or maximum name lengths from configuration or in-game commands.

## Features

- Filters nicknames asynchronously on login via `AsyncPlayerPreLoginEvent`.
- Supports blocked word lists with configurable case sensitivity and substring matching.
- Supports custom regular expression rules for both blocked patterns and allowed characters.
- Enforces configurable minimum and maximum nickname lengths.
- Provides `/namefilter` management commands with tab completion and MiniMessage kick formatting.

## Commands & Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/namefilter reload` | Reloads `config.yml` and recompiles filter rules | `namefilter.admin` |
| `/namefilter add <word>` | Adds a word to `blocked-words` and saves config | `namefilter.admin` |
| `/namefilter remove <word>` | Removes a word from `blocked-words` and saves config | `namefilter.admin` |
| `/namefilter list` | Displays active length, regex, and word rules | `namefilter.admin` |
| `/namefilter test <name>` | Tests a nickname against current filter rules | `namefilter.admin` |
| `namefilter.admin` | Grants access to all `/namefilter` subcommands | `op` |
| `namefilter.bypass` | Allows bypassing nickname filtering on login | `op` |

## Configuration

```yaml
# NameFilter Configuration

enabled: true

# Minimum and maximum allowed nickname length
min-length: 3
max-length: 16

# Regex pattern that the entire nickname must match (leave empty to disable)
allowed-chars-regex: "^[a-zA-Z0-9_]+$"

# Blocked words check settings
case-sensitive: false
match-substring: true

# List of blocked words
blocked-words:
  - "admin"
  - "moderator"
  - "staff"

# List of blocked regex patterns
blocked-patterns:
  - "(?i)owner"
  - "(?i)server.*bot"

# Bypass settings
op-bypass: true
bypass-uuids: []

# Log blocked login attempts to console
log-blocked: true

# Kick message shown to disallowed players (supports MiniMessage formatting)
# Placeholders: {name}, {reason}
kick-message: "<red>Your nickname <white>{name}</white> is not allowed on this server.<newline><gray>Reason: {reason}"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
