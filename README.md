# UhhhhhhModule-Traveller

**Traveller** (`PolygonFox32`) ported as an **UhhhhhhReanim** `MOVESET` user module with built-in playlist downloading via `m.Assets`.

## Folder Structure

```text
UhhhhhhReanim/
├── Modules/
│   └── Traveller.lua
└── Assets/
    └── Sounds/
        ├── t01.mp3 .. t48.mp3
        └── c01.png .. c29.png
```

## Installation

### Option A — Auto-download via UhhhhhhReanim (`m.Assets`)
1. Copy [`UhhhhhhReanim/Modules/Traveller.lua`](UhhhhhhReanim/Modules/Traveller.lua) into your executor's `workspace/UhhhhhhReanim/Modules/` folder.
2. Select **Traveller** in UhhhhhhReanim's Movesets menu — UhhhhhhReanim automatically downloads the `48` MP3 tracks and `29` album covers listed in `m.Assets` into `UhhhhhhReanim/Content/Sounds/` and `UhhhhhhReanim/Content/Images/`.

### Option B — Manual workspace drop
Copy the entire `UhhhhhhReanim/` folder from this repository directly into your executor's `workspace/` folder so both `Modules/Traveller.lua` and `Assets/Sounds/` are in place immediately without waiting for downloads.

## Highlights
- Full **Traveller** R6 procedural animations, embedded binary dance tracks (`Dance1`–`Dance3`, `SmugDance`, `GangnamStyle`), gun (`Pistol` / `Shotgun`), `Darkheart` sword slashes, floating `Cube` aura, and stomp attacks.
- **Non-destructive combat**: attacks strictly fling flingable `Humanoid` characters using `ReanimateFling` and never destroy or void static/map parts.
- **Optional FE Limb + Hat**: supports worn whitelisted accessories (`15034807966` Rifle, `73493067082557` Big Darkheart, `89392828628286` F3X Cube).
- **`48`-track local playlist UI** (`M`) with album covers (`29` PNGs), color theme editor (`N`), and command bar (`;`).
