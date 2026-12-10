---
name: ElytraBoostLimit
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/elytra-boost-limit/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/elytra-boost-limit/ElytraBoostLimit-1.0.0.jar
summary: Configurable cooldown and per-flight limits for Elytra firework rocket boosts.
---
# ElytraBoostLimit

ElytraBoostLimit enforces configurable cooldowns and per-flight boost caps on firework rockets used while gliding with an Elytra. Players receive immediate ActionBar or chat feedback when a boost is blocked.

- Enforces a configurable cooldown in seconds between firework boosts while gliding.
- Supports an optional per-flight maximum boost count that resets automatically on landing.
- Provides `disabled`, `whitelist`, and `blacklist` world modes for per-world control.
- Includes ActionBar/chat feedback and an `elytraboostlimit.bypass` permission node.

## Commands and Permissions

| Command | Alias | Description | Permission | Default |
| --- | --- | --- | --- | --- |
| `/elytraboostlimit status` | `/ebl status` | View plugin limits and current flight boost count | `elytraboostlimit.status` | `true` |
| `/elytraboostlimit reload` | `/ebl reload` | Reload `config.yml` from disk | `elytraboostlimit.reload` | `op` |
| — | — | Bypass firework cooldowns and per-flight limits | `elytraboostlimit.bypass` | `op` |
| — | — | Grants all ElytraBoostLimit permissions | `elytraboostlimit.admin` | `op` |

## Configuration

```yaml
# ElytraBoostLimit configuration

# Cooldown in seconds between firework rocket boosts while gliding.
# Set to 0 to disable the cooldown.
cooldown-seconds: 3.0

# Maximum number of firework boosts allowed per continuous flight.
# Resets when the player lands or stops gliding. Set to 0 for unlimited.
max-boosts-per-flight: 5

# Feedback display mode when a boost is blocked: "actionbar", "chat", or "both".
feedback-mode: "actionbar"

# World-specific enforcement mode:
# - "disabled": active in all worlds
# - "whitelist": active only in the listed worlds
# - "blacklist": active in all worlds except the listed worlds
worlds:
  mode: "disabled"
  list:
    - "world"
    - "world_nether"
    - "world_the_end"

messages:
  prefix: "&8[&bElytraBoostLimit&8] "
  cooldown: "&cWait &e{time}s &cbefore boosting again."
  max-boosts: "&cFlight boost limit reached (&e{max}&c). Land to reset."
  no-permission: "&cYou do not have permission to use this command."
  reloaded: "&aConfiguration reloaded."
  usage: "&7Usage: /elytraboostlimit <status|reload>"
  status-header: "&bElytraBoostLimit Status"
  status-cooldown: "&7Cooldown: &f{cooldown}s"
  status-max-boosts: "&7Max Boosts Per Flight: &f{max}"
  status-world-mode: "&7World Mode: &f{mode}"
  status-player: "&7Your Flight Boosts: &f{used}/{max}"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support

Bitcoin: `bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
