# Custom Logo

Replace the default "EMOTES" text in the sidebar with your server logo.

## Option 1 — Local Image (Recommended)

1. Place your logo image in `web/public/logo.png`
   - **PNG** with transparent background recommended
   - Any resolution — it will be scaled to fit

2. Build the UI:
   ```bash
   cd web
   npm run build
   ```

3. Set in `config/config.lua`:
   ```lua
   Config.Logo = 'nui://pulsar-emotes/build/logo.png'
   Config.LogoSize = 60  -- Adjust max height in pixels
   ```

4. Restart the resource

## Option 2 — External URL

Use a direct image URL:

```lua
Config.Logo = 'https://i.imgur.com/yourlogo.png'
Config.LogoSize = 60
```

{% hint style="warning" %}
External URLs must be direct links to image files and must be HTTPS. Some image hosts may block requests from FiveM's CEF browser.
{% endhint %}

## Disabling the Logo

Set `Config.Logo` to `nil` to display the default "EMOTES" text:

```lua
Config.Logo = nil
```

## Adjusting Size

Change `Config.LogoSize` to control the maximum height of the logo in pixels:

```lua
Config.LogoSize = 40   -- Smaller
Config.LogoSize = 60   -- Default
Config.LogoSize = 80   -- Larger
Config.LogoSize = 100  -- Very large
```

The logo will scale proportionally to fit within the sidebar width.
