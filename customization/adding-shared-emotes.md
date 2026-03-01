# Adding Shared Emotes

Shared emotes are synchronized animations between two players. They are defined in `config/shared_emotes.lua`.

## Structure

```lua
Config.SharedEmotes = {
    ['emote_id'] = {
        label = 'Display Name',
        category = 'friendly',
        duration = 4000,
        distance = 1.0,
        sender = {
            dict = 'anim@dictionary',
            anim = 'sender_animation',
        },
        receiver = {
            dict = 'anim@dictionary',
            anim = 'receiver_animation',
        },
    },
}
```

## Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | Yes | Display name shown in the menu |
| `category` | string | Yes | Category for organization |
| `duration` | number | Yes | Duration in milliseconds |
| `distance` | number | Yes | Distance between the two players during the animation |
| `sender.dict` | string | Yes | Animation dictionary for the player who initiated |
| `sender.anim` | string | Yes | Animation name for the initiator |
| `receiver.dict` | string | Yes | Animation dictionary for the target player |
| `receiver.anim` | string | Yes | Animation name for the target player |

## Example

```lua
['handshake'] = {
    label = 'Handshake',
    category = 'friendly',
    duration = 4000,
    distance = 1.0,
    sender = {
        dict = 'mp_ped_interaction',
        anim = 'handshake_guy_a',
    },
    receiver = {
        dict = 'mp_ped_interaction',
        anim = 'handshake_guy_b',
    },
},
```

## How It Works

1. Player A clicks a shared emote in the menu
2. The system finds the nearest player within `Config.SharedEmoteRange`
3. Player B receives an on-screen request
4. If Player B accepts:
   - Both players are positioned face-to-face at the configured `distance`
   - Both animations play simultaneously
   - The emote auto-stops after `duration` milliseconds
5. If Player B declines or the timer runs out, Player A is notified

{% hint style="warning" %}
Both the sender and receiver animations should be from a matching animation pair. Using mismatched animations will look wrong.
{% endhint %}
