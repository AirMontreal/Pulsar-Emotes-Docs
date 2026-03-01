# Adding Emotes

Regular emotes are defined in `config/emotes.lua`.

## Structure

```lua
Config.Emotes = {
    ['emote_id'] = {
        label = 'Display Name',
        category = 'dances',
        dict = 'anim@dictionary',
        anim = 'animation_name',
        loop = true,
    },
}
```

## Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | Yes | Display name shown in the menu |
| `category` | string | Yes | Category ID (must match `Config.Categories`) |
| `dict` | string | Yes | GTA animation dictionary |
| `anim` | string | Yes | GTA animation name |
| `loop` | boolean | No | `true` = loops until cancelled, `false` = plays once (default: `false`) |
| `upperBody` | boolean | No | `true` = only animates upper body, allows walking (default: `false`) |

## Example

```lua
['salute'] = {
    label = 'Salute',
    category = 'actions',
    dict = 'amb@medic@standing@kneel@idle_a',
    anim = 'idle_a',
    loop = false,
},
```

## Upper Body Emotes

Set `upperBody = true` to allow the player to walk while performing the emote. The animation only plays on the upper body.

```lua
['wave'] = {
    label = 'Wave',
    category = 'actions',
    dict = 'random@car_thief@agitated@idle_a',
    anim = 'agitated_idle_a',
    loop = true,
    upperBody = true,
},
```

{% hint style="info" %}
Upper body emotes are **not** cancelled by movement, even if "Cancel on Movement" is enabled.
{% endhint %}

## Categories

The `category` value must match one of the entries in `Config.Categories`:

- `dances` — Dance animations
- `expressions` — Facial and body expressions
- `actions` — Action-based animations
- `sitting` — Sitting and resting poses
- `sports` — Sports-related animations
- `fun` — Fun and silly animations
- `idle` — Idle standing poses

You can add custom categories by adding them to `Config.Categories` in `config/config.lua`.

## Finding Animations

You can find GTA animation dictionaries and names using:

- [GTA V Animation List](https://alexguirre.github.io/animations-list/)
- Other community animation databases
