---
name: ReloadSafe
version: 1.0.0
mc: 26.1-26.4
loader: paper
icon: https://raw.githubusercontent.com/hsdhdxhhx/mc-plugins-hub/main/plugins/reload-safe/icon.png
download: https://github.com/hsdhdxhhx/mc-plugins-hub/raw/main/plugins/reload-safe/ReloadSafe-1.0.0.jar
summary: "Safely reload plugin configs, datapacks, and whitelist while blocking unsafe full server reloads."
---
# ReloadSafe

ReloadSafe provides targeted commands to reload plugin configurations, server datapacks, and the whitelist without triggering an unsafe full server `/reload`. It can also intercept `/reload` and `/rl` from players and the console to prevent accidental plugin state corruption.

## Features

- Reload the configuration of a single plugin or all loaded plugins via `plugin.reloadConfig()`.
- Reload server datapacks and tags safely using `Bukkit.reloadData()`.
- Reload the server whitelist using `Bukkit.reloadWhitelist()`.
- Optionally block `/reload`, `/rl`, `/bukkit:reload`, and `/bukkit:rl` and suggest `/reloadsafe`.
- Full tab completion for subcommands and loaded plugin names.

## Commands and Permissions

| Command / Permission | Description | Default |
| --- | --- | --- |
| `/reloadsafe plugin <name\|all>` (alias `/rs`) | Reload configuration for one or all plugins | `reloadsafe.admin` |
| `/reloadsafe data` | Reload server datapacks | `reloadsafe.admin` |
| `/reloadsafe whitelist` | Reload the server whitelist | `reloadsafe.admin` |
| `/reloadsafe reload` | Reload ReloadSafe's own configuration | `reloadsafe.admin` |
| `reloadsafe.admin` | Grants access to `/reloadsafe` and all subcommands | `op` |
| `reloadsafe.bypass` | Allows bypassing the unsafe `/reload` block | `false` |

## Configuration

```yaml
# ReloadSafe configuration

# Intercept /reload and /rl commands and suggest using /reloadsafe instead.
block-unsafe-reload: true

# Messages (supports MiniMessage formatting)
messages:
  prefix: "<dark_gray>[<aqua>ReloadSafe</aqua>]</dark_gray> "
  no-permission: "<red>You do not have permission to use this command.</red>"
  usage: "<gray>Usage: <white>/reloadsafe <plugin <name|all>|data|whitelist|reload></white></gray>"
  blocked-reload: "<red>Full /reload is disabled because it can break plugin state.</red> <gray>Use <white>/reloadsafe</white> instead.</gray>"
  plugin-reloaded: "<green>Reloaded configuration for plugin <white><plugin></white>.</green>"
  plugin-not-found: "<red>Plugin <white><plugin></white> was not found.</red>"
  plugin-reload-failed: "<red>Failed to reload configuration for <white><plugin></white>. Check console for details.</red>"
  all-plugins-reloaded: "<green>Reloaded configurations for <white><count></white> plugins.</green>"
  all-plugins-partial: "<yellow>Reloaded <white><count></white> plugins (<failed> failed). Check console for details.</yellow>"
  data-reloaded: "<green>Reloaded server datapacks.</green>"
  whitelist-reloaded: "<green>Reloaded server whitelist.</green>"
  self-reloaded: "<green>ReloadSafe configuration reloaded.</green>"
```

Requirements: Paper or Purpur 26.1+ (26.1 - 26.4), Java 25+

## Support
If this plugin is useful to your server, you can donate via Bitcoin:
`bc1qs80pt6h38dfefuq058tmclzxmm9fmlzqqzmyqy`
