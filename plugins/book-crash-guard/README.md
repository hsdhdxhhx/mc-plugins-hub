---
name: BookCrashGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/book-crash-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/book-crash-guard/BookCrashGuard-1.0.0.jar
summary: Protects Paper servers against oversized or malformed book edits and book-based crash exploits.
---
# BookCrashGuard

BookCrashGuard blocks oversized or malformed book edits before they can cause chunk-ban or packet-crash issues.

## Features
- Enforces configurable limits on page count, characters per page, title length, and total UTF-8 byte size
- Detects excessive multi-byte character ratios common in book-ban payloads
- Cancels offending edits and notifies online staff
- Tracks blocked book attempts since server startup

## Commands & Permissions

| Command | Description | Permission | Default |
| --- | --- | --- | --- |
| `/bookcrashguard stats` | View blocked book count | `bookcrashguard.admin` | OP |
| `/bookcrashguard reload` | Reload `config.yml` | `bookcrashguard.reload` | OP |

## Default Configuration

```yaml
# BookCrashGuard configuration
max-pages: 50
max-chars-per-page: 256
max-total-utf8-bytes: 16384
max-title-length: 32
max-multibyte-ratio: 0.70

messages:
  prefix: "&8[&4BookCrashGuard&8] &r"
  blocked-player: "&cYour book edit was blocked because it exceeded server safety limits ({reason})."
  blocked-staff: "&f{player} &7had a book blocked (&c{reason}&7)."
  stats: "&7Total blocked book attempts since startup: &c{count}&7."
  no-permission: "&cYou do not have permission to do that."
  reloaded: "&aBookCrashGuard configuration reloaded."
  usage: "&7Usage: /bookcrashguard <stats|reload>"
```

## Requirements
- Paper or Purpur 26.1+ (26.1 - 26.4)
- Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
