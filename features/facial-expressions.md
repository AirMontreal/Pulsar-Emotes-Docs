# Facial Expressions

Set a persistent facial expression on your character.

## Default Expression

You can set a **default facial expression** that applies automatically when you connect:

1. Open the emote menu (`F7`)
2. Click the **gear icon** to open Settings
3. Under **Defaults**, select a face from the "Default Expression" dropdown
4. The expression applies immediately and every time you connect

Select **None** to reset to the default GTA face.

## Available Expressions

| Expression | ID |
|------------|-----|
| Happy | `mood_happy_1` |
| Angry | `mood_angry_1` |
| Stressed | `mood_stressed_1` |
| Sulking | `mood_sulk_1` |
| Injured | `mood_injured_1` |
| Sleeping | `mood_sleeping_1` |
| Smug | `mood_smug_1` |
| Focused | `mood_aiming_1` |
| Effort | `effort_1` |
| Burning | `burning_1` |
| Dead | `dead_1` |
| Drunk | `drunk` |
| Electrocuted | `electrocuted_1` |

## Adding Expressions

Add entries to `Config.Faces` in `config/config.lua`:

```lua
Config.Faces = {
    { id = 'mood_happy_1', label = 'Happy' },
    -- Add more here
}
```

The `id` must be a valid GTA facial idle anim override name, used with the native `SetFacialIdleAnimOverride`.
