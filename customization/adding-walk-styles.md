# Adding Walk Styles

Walk styles are defined in `config/walkstyles.lua`.

## Structure

```lua
Config.WalkStyles = {
    ['style_id'] = {
        label = 'Display Name',
        clipSet = 'MOVE_CLIP_SET_NAME',
    },
}
```

## Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | Yes | Display name shown in the menu |
| `clipSet` | string | Yes | GTA clip set name (or `nil` for default) |

## Example

```lua
['confident'] = {
    label = 'Confident',
    clipSet = 'MOVE_M@CONFIDENT',
},

['gangster'] = {
    label = 'Gangster',
    clipSet = 'MOVE_M@GANGSTER@NG',
},

['feminine'] = {
    label = 'Feminine',
    clipSet = 'MOVE_F@FEMME@',
},
```

## Default Walk Style

Include a "default" entry with `nil` clipSet to allow players to reset:

```lua
['default'] = {
    label = 'Default',
    clipSet = nil,
},
```

## Common Clip Sets

| Clip Set | Style |
|----------|-------|
| `MOVE_M@CONFIDENT` | Confident |
| `MOVE_M@DRUNK@MODERATEDRUNK` | Drunk |
| `MOVE_M@FAT@A` | Fat |
| `MOVE_M@GANGSTER@NG` | Gangster |
| `MOVE_M@HIPSTER@A` | Hipster |
| `MOVE_M@HOBO@A` | Hobo |
| `MOVE_M@HURRY@A` | Hurry |
| `MOVE_M@INTIMIDATION@1A` | Intimidation |
| `MOVE_M@MONEY` | Money |
| `MOVE_M@POSH@` | Posh |
| `MOVE_M@QUICK` | Quick |
| `MOVE_M@BRAVE` | Brave |
| `MOVE_M@SCARED` | Scared |
| `MOVE_F@FEMME@` | Feminine |
| `MOVE_F@HEELS@D` | Heels |
| `MOVE_F@SEXY@A` | Sexy |
