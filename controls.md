# Controls

## Default Key Bindings

| Action | Default Key | Rebindable |
|--------|-------------|------------|
| Open emote menu | `F7` | Yes |
| Close menu | `ESC` or `F7` | No |
| Cancel emote | `X` | Yes |
| Emote Bind 1 | `NUMPAD1` | Yes |
| Emote Bind 2 | `NUMPAD2` | Yes |
| Emote Bind 3 | `NUMPAD3` | Yes |
| Emote Bind 4 | `NUMPAD4` | Yes |
| Emote Bind 5 | `NUMPAD5` | Yes |

## Rebinding Keys

All rebindable keys use FiveM's `RegisterKeyMapping` system. Players can change them at any time:

1. Press **ESC** to open the FiveM pause menu
2. Go to **Settings**
3. Go to **Key Bindings**
4. Find the Pulsar Emotes section
5. Change the desired key

{% hint style="info" %}
Key rebinds are saved per-player by FiveM and persist across sessions. They cannot be changed from within the emote menu.
{% endhint %}

## Chat Commands

| Command | Description |
|---------|-------------|
| `/emotes` | Open/close the emote menu |

The command name can be changed in `config/config.lua`:

```lua
Config.OpenCommand = 'emotes'  -- Change to any command name
```

## Menu Navigation

- **Click** a category in the sidebar to switch tabs
- **Click** the gear icon to open settings
- **Type** in the search bar to search all emotes
- **Hover** over an emote to preview it
- **Click** an emote to play it (menu closes)
- **Click** the star icon to favorite/unfavorite an emote
- **Press ESC** or **F7** to close the menu
