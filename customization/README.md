# Customization

Pulsar Emotes is fully customizable. Add your own emotes, walk styles, props, and more through simple configuration files.

## Guides

| Guide | Description |
|-------|-------------|
| [Adding Emotes](adding-emotes.md) | Add regular emotes with GTA animations |
| [Adding Prop Emotes](adding-props.md) | Add emotes with attached objects |
| [Adding Shared Emotes](adding-shared-emotes.md) | Add two-player synchronized emotes |
| [Adding Walk Styles](adding-walk-styles.md) | Add character walk styles |
| [Custom Logo](custom-logo.md) | Replace the sidebar logo |
| [Adding a Language](adding-language.md) | Translate the menu to your language |

## No Rebuild Required

All emote, walk style, and config changes only require a **resource restart** — no UI rebuild needed.

The only changes that require a rebuild (`npm run build`) are:

- Adding a custom logo image to `web/public/`
- Modifying the React UI source code in `web/src/`
