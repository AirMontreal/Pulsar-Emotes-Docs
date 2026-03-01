# Installation

## Step 1 — Download

Download the latest release and extract `Pulsar-Emotes` into your server's resources folder.

## Step 2 — Configure the framework

Open `config/config.lua` and set your framework:

```lua
Config.Framework = 'qbcore'  -- 'qbcore' or 'esx'
```

## Step 3 — Add to server.cfg

Add the following lines to your `server.cfg`:

```
ensure ox_lib
ensure Pulsar-Emotes
```

{% hint style="warning" %}
`ox_lib` must be started **before** Pulsar-Emotes.
{% endhint %}

## Step 4 — Restart

Restart your server or run:

```
refresh
ensure Pulsar-Emotes
```

## Verify

Press `F7` in-game to open the emote menu. If nothing happens, check your server console for errors.

## Folder Structure

```
resources/
└── [pulsar]/
    └── Pulsar-Emotes/
        ├── bridge/
        ├── build/
        ├── client/
        ├── config/
        ├── locales/
        ├── server/
        ├── shared/
        ├── web/
        └── fxmanifest.lua
```
