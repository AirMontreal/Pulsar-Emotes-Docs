# Shared Emotes

Shared emotes are synchronized animations between two players.

## How It Works

1. Open the emote menu (`F7`)
2. Click **Shared** in the sidebar
3. Click on a shared emote (e.g., Handshake)
4. The system finds the **nearest player** within range
5. The other player receives a **request notification** on screen
6. If they **accept**, both players perform the synchronized animation
7. If they **decline** or the request **times out**, nothing happens

## Requirements

- The target player must be within `Config.SharedEmoteRange` meters (default: 3.0)
- The target player must have **Shared Emote Requests** enabled in their settings

## Configuration

```lua
-- Max distance to request a shared emote
Config.SharedEmoteRange = 3.0

-- Time (ms) before a request auto-declines
Config.SharedEmoteTimeout = 15000
```

## Blocking Requests

Players can disable incoming shared emote requests:

1. Open the emote menu
2. Click the **gear icon** to open Settings
3. Toggle **Shared Emote Requests** off

## Available Shared Emotes

Examples included by default:

- Handshake (2 variants)
- High Five
- Fist Bump

## Adding Shared Emotes

See [Adding Shared Emotes](../customization/adding-shared-emotes.md) for instructions.
