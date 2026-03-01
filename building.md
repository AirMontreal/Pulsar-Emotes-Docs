# Building the UI

The web UI is built with **React**, **TypeScript**, **Tailwind CSS**, and **Vite**.

{% hint style="info" %}
You only need to rebuild the UI if you modify files in the `web/src/` folder or add a logo to `web/public/`. Config changes in `config/*.lua` do **not** require a rebuild.
{% endhint %}

## Prerequisites

- [Node.js](https://nodejs.org/) 18+ installed on your machine

## First Time Setup

```bash
cd web
npm install
```

## Building

```bash
cd web
npm run build
```

This runs TypeScript compilation and Vite bundling. The output is placed in the `build/` folder at the resource root.

## Development

For local development with hot reload:

```bash
cd web
npm run dev
```

This starts a Vite dev server. Note: NUI callbacks won't work outside of FiveM, but you can test the UI layout and styling.

## Output

The build produces:

```
build/
├── index.html
└── assets/
    ├── index-XXXXX.css
    └── index-XXXXX.js
```

These files are served by FiveM's NUI system via the `ui_page` directive in `fxmanifest.lua`.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `npm: command not found` | Install Node.js from nodejs.org |
| Build errors | Run `npm install` first, then `npm run build` |
| UI not updating | Clear FiveM cache, restart resource |
| Logo not showing | Ensure `logo.png` is in `web/public/`, rebuild, and restart |
