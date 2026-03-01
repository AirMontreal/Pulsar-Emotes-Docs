# Settings Panel

The settings panel allows players to configure their preferences directly from the emote menu.

## Accessing Settings

Click the **gear icon** in the top-right corner of the sidebar.

## Available Settings

### Keybinds (Read-only)

| Setting | Description |
|---------|-------------|
| Open Menu | Displays the configured key to open the menu |
| Cancel Emote | Displays the configured key to cancel emotes |

{% hint style="info" %}
These keys are configured in `config/config.lua` and can be rebound by the player in FiveM's native key binding settings (**ESC > Settings > Key Bindings**).
{% endhint %}

### Defaults

| Setting | Type | Description |
|---------|------|-------------|
| Default Walk Style | Dropdown | Walk style applied automatically when you connect |
| Default Expression | Dropdown | Facial expression applied automatically when you connect |

Changes to defaults take effect **immediately** and are reapplied every time the player connects.

### Behavior

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| Cancel on Movement | Toggle | On | Automatically stop emotes when you walk, run, or sprint |
| Shared Emote Requests | Toggle | On | Allow other players to send you shared emote requests |

### Emote Binds

Bind up to 5 emotes to NUMPAD 1-5 keys. See [Emote Keybinds](emote-keybinds.md) for details.

## Persistence

All settings are saved per-player using **KVP** (Key-Value Pairs) — FiveM's client-side persistent storage. Settings persist across:

- Server restarts
- Resource restarts
- Reconnections

No database required.
