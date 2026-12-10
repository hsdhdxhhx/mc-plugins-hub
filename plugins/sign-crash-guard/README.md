---
name: SignCrashGuard
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/sign-crash-guard/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/sign-crash-guard/SignCrashGuard-1.0.0.jar
summary: "Prevents sign-based server crashes and lag exploits with length, Unicode, formatting, and rate limits."
---
SignCrashGuard protects Paper servers from sign-based crash, lag, and packet-overload exploits. It validates sign edits in real time and can sanitize existing malformed signs on interaction or chunk load.

## Features

- **Length and Payload Limits**: Enforces per-line plain text, raw serialized line length, and total character limits across all four sign lines.
- **Unicode and Formatting Filters**: Blocks or strips ISO control characters, zero-width and bidirectional overrides, excessive combining marks (Zalgo text), and excessive color/formatting codes.
- **Per-Player Rate Limiting**: Prevents rapid sign edit spam using a configurable minimum interval and sliding time window.
- **Existing Sign Inspection**: Optionally cleans oversized or malformed signs when players right-click them or when chunks load.
- **Configurable Actions and Alerts**: Choose between blocking invalid edits or sanitizing them automatically, with MiniMessage alerts for players and staff.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/signcrashguard reload` (`/scg reload`) | Reloads `config.yml` | `signcrashguard.reload` (`op`) |
| `/signcrashguard status` (`/scg status`, `/scg stats`) | Displays active limits and violation counters | `signcrashguard.admin` (`op`) |
| `signcrashguard.admin` | Grants access to status output and staff alerts | `op` |
| `signcrashguard.reload` | Grants access to configuration reload | `op` |
| `signcrashguard.bypass` | Bypasses sign validation and rate limiting | `false` |

## Default Configuration

```yaml
action-mode: BLOCK

limits:
  max-line-length: 48
  max-raw-line-length: 128
  max-total-length: 160
  max-formatting-codes: 16
  max-combining-marks-per-char: 2

unicode:
  block-control-and-invisible: true
  block-non-bmp: false
  block-unassigned: true

rate-limit:
  enabled: true
  min-interval-ms: 400
  max-edits-per-window: 6
  window-seconds: 10

inspection:
  inspect-on-interact: true
  inspect-on-chunk-load: false
  log-violations: true
  notify-admins: true

messages:
  prefix: "<dark_gray>[<gold>SignCrashGuard</gold>]</dark_gray> "
  no-permission: "<prefix><red>You do not have permission to use this command.</red>"
  reloaded: "<prefix><green>Configuration reloaded successfully.</green>"
  usage: "<prefix><yellow>Usage: /signcrashguard <reload|status></yellow>"
  edit-blocked: "<prefix><red>Your sign edit was blocked: <reason></red>"
  edit-sanitized: "<prefix><yellow>Your sign text was sanitized: <reason></yellow>"
  rate-limited: "<prefix><red>You are editing signs too quickly. Please wait a moment.</red>"
  interact-cleaned: "<prefix><yellow>This sign contained unsafe text and was cleaned automatically.</yellow>"
  admin-alert: "<prefix><gray><player></gray> <red>triggered sign guard</red> <dark_gray>(<reason>)</dark_gray>"
  status-header: "<prefix><gold>Status Report</gold>"
  status-body:
    - "<gray>Mode:</gray> <white><mode></white> <dark_gray>|</dark_gray> <gray>Max Line/Total:</gray> <white><max_line>/<max_total></white>"
    - "<gray>Rate Limit:</gray> <white><rate_limit></white> <dark_gray>|</dark_gray> <gray>Interact Guard:</gray> <white><interact_guard></white>"
    - "<gray>Blocked:</gray> <red><blocked></red> <dark_gray>|</dark_gray> <gray>Sanitized:</gray> <yellow><sanitized></yellow> <dark_gray>|</dark_gray> <gray>Rate-Limited:</gray> <gold><rate_limited></gold> <dark_gray>|</dark_gray> <gray>Cleaned:</gray> <green><cleaned></green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
