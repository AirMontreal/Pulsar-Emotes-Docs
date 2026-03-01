# Configuration

All configuration is done in `config/config.lua`.

## General

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Config.Framework` | string | `'qbcore'` | Framework to use: `'qbcore'` or `'esx'` |
| `Config.Debug` | boolean | `false` | Enable debug prints in console |
| `Config.Locale` | string | `'en'` | Language: `'en'`, `'fr'`, or your custom locale |

## Menu

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Config.OpenKey` | string | `'F7'` | Default key to open the emote menu |
| `Config.OpenCommand` | string | `'emotes'` | Chat command to open the menu |
| `Config.Logo` | string/nil | `'nui://...'` | Logo image URL (nil = show "EMOTES" text) |
| `Config.LogoSize` | number | `60` | Logo max height in pixels |

## Emotes

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Config.CancelKey` | string | `'X'` | Default key to cancel the current emote |
| `Config.CancelOnMovement` | boolean | `true` | Stop emotes when the player walks |

## Shared Emotes

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Config.SharedEmoteRange` | number | `3.0` | Max distance (meters) to send a shared emote request |
| `Config.SharedEmoteTimeout` | number | `15000` | Time (ms) before a request auto-declines |

## Facial Expressions

```lua
Config.Faces = {
    { id = 'mood_happy_1',      label = 'Happy' },
    { id = 'mood_angry_1',      label = 'Angry' },
    { id = 'mood_stressed_1',   label = 'Stressed' },
    { id = 'mood_sulk_1',       label = 'Sulking' },
    { id = 'mood_injured_1',    label = 'Injured' },
    { id = 'mood_sleeping_1',   label = 'Sleeping' },
    { id = 'mood_smug_1',       label = 'Smug' },
    { id = 'mood_aiming_1',     label = 'Focused' },
    { id = 'effort_1',          label = 'Effort' },
    { id = 'burning_1',         label = 'Burning' },
    { id = 'dead_1',            label = 'Dead' },
    { id = 'drunk',             label = 'Drunk' },
    { id = 'electrocuted_1',    label = 'Electrocuted' },
}
```

The `id` must be a valid GTA facial idle anim override (used with `SetFacialIdleAnimOverride`). You can add or remove entries as needed.

## Categories

Controls the display order in the sidebar:

```lua
Config.Categories = {
    'favorites',
    'dances',
    'expressions',
    'actions',
    'sitting',
    'sports',
    'fun',
    'idle',
    'props',
    'shared',
    'walkstyles',
}
```

{% hint style="info" %}
You can reorder, add, or remove categories. Any emote with a `category` matching a value in this list will appear under that tab.
{% endhint %}

## Full Example

```lua
Config = Config or {}

Config.Framework = 'qbcore'
Config.Debug = false
Config.Locale = 'en'

Config.OpenKey = 'F7'
Config.OpenCommand = 'emotes'

Config.Logo = 'nui://pulsar-emotes/build/logo.png'
Config.LogoSize = 60

Config.CancelKey = 'X'
Config.CancelOnMovement = true

Config.SharedEmoteRange = 3.0
Config.SharedEmoteTimeout = 15000

Config.Faces = {
    { id = 'mood_happy_1', label = 'Happy' },
    { id = 'mood_angry_1', label = 'Angry' },
}

Config.Categories = {
    'favorites',
    'dances',
    'expressions',
    'actions',
    'sitting',
    'sports',
    'fun',
    'idle',
    'props',
    'shared',
    'walkstyles',
}
```
