# Adding Prop Emotes

Prop emotes are emotes that attach an object (prop) to the player's character. They are defined in `config/props.lua`.

## Structure

```lua
Config.PropEmotes = {
    ['prop_id'] = {
        label = 'Display Name',
        category = 'props',
        dict = 'anim@dictionary',
        anim = 'animation_name',
        loop = true,
        prop = {
            model = 'prop_model_name',
            bone = 47419,
            offset = vector3(0.0, 0.0, 0.0),
            rotation = vector3(0.0, 0.0, 0.0),
        },
    },
}
```

## Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | Yes | Display name shown in the menu |
| `category` | string | Yes | Usually `'props'` |
| `dict` | string | Yes | GTA animation dictionary |
| `anim` | string | Yes | GTA animation name |
| `loop` | boolean | No | Loop the animation (default: `false`) |
| `prop.model` | string | Yes | GTA prop model name |
| `prop.bone` | number | Yes | Bone index to attach the prop to |
| `prop.offset` | vector3 | Yes | Position offset relative to the bone |
| `prop.rotation` | vector3 | Yes | Rotation offset relative to the bone |

## Common Bone IDs

| Bone ID | Description |
|---------|-------------|
| `47419` | Right hand |
| `18905` | Left hand |
| `31086` | Head |
| `57005` | Right index finger |
| `58866` | Left index finger |

## Example

```lua
['cigarette'] = {
    label = 'Cigarette',
    category = 'props',
    dict = 'amb@world_human_smoking@male@male_a@enter',
    anim = 'enter',
    loop = true,
    prop = {
        model = 'prop_cs_ciggy_01',
        bone = 47419,
        offset = vector3(0.015, 0.01, 0.005),
        rotation = vector3(55.0, 0.0, 110.0),
    },
},
```

{% hint style="info" %}
Props are automatically deleted when the emote is cancelled. Fine-tuning the `offset` and `rotation` may require testing in-game.
{% endhint %}
