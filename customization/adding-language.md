# Adding a Language

Pulsar Emotes supports multiple languages through locale files.

## Included Languages

| Code | Language |
|------|----------|
| `en` | English |
| `fr` | French |

## Adding a New Language

### Step 1 — Create the locale file

Create a new file in `locales/`, for example `locales/es.lua`:

```lua
Locales = Locales or {}
Locales['es'] = {
    -- Menu
    menu_title = 'Emotes',
    search_placeholder = 'Buscar emote...',

    -- Categories
    cat_favorites = 'Favoritos',
    cat_dances = 'Bailes',
    cat_expressions = 'Expresiones',
    cat_actions = 'Acciones',
    cat_sitting = 'Sentarse',
    cat_sports = 'Deportes',
    cat_fun = 'Diversión',
    cat_idle = 'Inactivo',
    cat_props = 'Accesorios',
    cat_shared = 'Compartidos',
    cat_walkstyles = 'Estilos de caminar',

    -- Favorites
    fav_added = 'Emote añadido a favoritos',
    fav_removed = 'Emote eliminado de favoritos',

    -- Search
    search_no_results = 'Sin resultados',

    -- Shared emotes
    shared_sent = 'Solicitud de emote compartido enviada',
    shared_no_player = 'No hay jugador cercano',
    shared_declined = 'Solicitud rechazada',
    shared_request = 'Solicitud de emote',
    shared_accept = 'Aceptar',
    shared_decline = 'Rechazar',

    -- Walk styles
    walkstyle_applied = 'Estilo de caminar aplicado: %s',
    walkstyle_reset = 'Estilo de caminar restablecido',
}
```

### Step 2 — Set the locale

In `config/config.lua`:

```lua
Config.Locale = 'es'
```

### Step 3 — Restart

Restart the resource. The new language will be active.

{% hint style="info" %}
Locale files are loaded via the glob pattern `locales/*.lua` in `fxmanifest.lua`, so any new file in the `locales/` folder is automatically included.
{% endhint %}

## Modifying Existing Languages

Edit the corresponding file in `locales/` (e.g., `locales/en.lua` or `locales/fr.lua`). Changes take effect after a resource restart.
