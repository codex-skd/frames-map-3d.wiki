# Frames Map 3D

Renders Minecraft maps in three dimensions inside item frames.

A vanilla map, once filled in and placed in an item frame, is no longer drawn as a flat texture. The terrain around that map is captured on the server as a 3D voxel volume and rendered as real 3D geometry inside the frame, using the map's own colours, with water drawn translucent at its true depth.

Source: <https://github.com/codex-skd/frames-map-3d>
Issues: <https://github.com/codex-skd/frames-map-3d/issues>

## Versions

| Minecraft | Loader | Frames Map 3D | Branch |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259 | 1.0.17 | `minecraft/1.21.1/neoforge-21.1.259/production` |
| 1.21.1 | Forge 52.1.21 | 0.0.0-beta.4 | `minecraft/1.21.1/forge-52.1.21/production` |
| 1.21.1 | Fabric 0.19.5 | 0.0.0-beta.4 | `minecraft/1.21.1/fabric-0.19.5/production` |
| 26.1.2 | NeoForge 26.1.2.78 | 0.0.0-beta.4 | `minecraft/26.1.2/neoforge-26.1.2.78/production` |
| 26.1.2 | Forge 64.1.4 | 0.0.0-beta.5 | `minecraft/26.1.2/forge-64.1.4/production` |
| 26.1.2 | Fabric 0.19.5 | 0.0.0-beta.5 | `minecraft/26.1.2/fabric-0.19.5/production` |
| 26.2 | NeoForge 26.2.0.57 | 0.0.0-beta.3 | `minecraft/26.2/neoforge-26.2.0.57/production` |
| 26.2 | Forge 65.1.4 | 0.0.0-beta.4 | `minecraft/26.2/forge-65.1.4/production` |
| 26.2 | Fabric 0.19.5 | 0.0.0-beta.4 | `minecraft/26.2/fabric-0.19.5/production` |
| 26.3 | NeoForge 26.3.0.115 | 0.0.0-beta.3 | `minecraft/26.3/neoforge-26.3.0.115/production` |
| 26.3 | Forge 66.0.11 | 0.0.0-beta.4 | `minecraft/26.3/forge-66.0.11/production` |
| 26.3 | Fabric 0.19.5 | 0.0.0-beta.4 | `minecraft/26.3/fabric-0.19.5/production` |

Fabric, Forge and NeoForge are supported on Minecraft 1.21.1, 26.1.2, 26.2 and 26.3. The features and settings are the same on every loader; Fabric also needs Fabric API. Versions marked `0.0.0-beta.x` are beta builds that compile but have not been tested in game yet.

## What it adds

No new items, blocks or entities: the mod registers nothing in the game registries. It works on the vanilla map item you already have.

- Vanilla maps placed in item frames render as 3D terrain.
- Per-map switch between the 2D texture and the 3D view.
- A per-map "start from Y" clip, to hide the deep layers of a map and show only the surface.
- A level-of-detail setting that drops 3D detail with camera distance, for lower-end machines.
- Works on a client without the mod (the map just looks flat), and on a dedicated server.
- Translated into 12 languages (English, Spanish (Spain and Mexico), Portuguese (Brazil), French, German, Italian, Russian, Polish, Japanese, Korean, Simplified Chinese and Traditional Chinese).

## Where to start

- [Getting Started](Getting-Started) — install it, put a map in a frame, open the settings.
- [Configuration](Configuration) — the two global client options.
- [Map Settings](Map-Settings) — the per-map options, the keybind and the rotate button.
- [Compatibility](Compatibility) — Iris, multiplayer, dedicated servers, and what is not supported.
- [Credits and License](Credits-and-License) — the port and its authorisation.

---

Frames Map 3D is a port of [3D Maps](https://www.curseforge.com/minecraft/mc-mods/d-maps) by [rainbowtwister7777](https://www.curseforge.com/members/rainbowtwister7777/projects), made with the original author's explicit permission. Released under the MIT License. Not affiliated with or endorsed by the original author beyond that permission.
