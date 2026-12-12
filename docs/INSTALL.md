# Installing nf-hud

> In development. Not on sale yet, and features may change before release.

## Before you start

- A FiveM server (FXServer) for GTA V
- Optional: [nf-map](https://github.com/kkoksen/nf-map) for the map and postal codes
- Disable your old HUD

Start every required resource **before** `nf-hud` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf-hud` folder into your server's `resources` folder. Do not rename it.
3. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf-hud
   ```
4. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf-hud` and the requirements are running.

[Back to the overview](../README.md)
