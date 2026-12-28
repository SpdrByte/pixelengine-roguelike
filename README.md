# PixelEngine: Roguelike — User Guide

**Create a playable 2D turn-based roguelike RPG in minutes — zero coding required, royalty-free standalone Windows `.exe` export.**

PixelEngine: Roguelike gives you a visual room editor, turn-based dungeon combat, configurable enemy AI, branching dialogue, Story Mode cutscenes, audio & **PixelParticle (`.ppfx`)** effects, built-in project validation, and one-click standalone Windows packaging in a single desktop workspace.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Editor Layout & Controls](#editor-layout--controls)
3. [Rooms, Spawns & Exit Triggers](#rooms-spawns--exit-triggers)
4. [NPCs, Combat & AI](#npcs-combat--ai)
5. [Items, Objects & Dialogue Trees](#items-objects--dialogue-trees)
6. [Story Mode Cutscenes & Start Screen](#story-mode-cutscenes--start-screen)
7. [Asset Libraries (Sprites & Audio)](#asset-libraries-sprites--audio)
8. [Particle Effects & PixelParticle (`.ppfx`) Guide](#particle-effects--pixelparticle-ppfx-guide)
9. [Game Settings, Global SFX & Custom EXE Icon](#game-settings-global-sfx--custom-exe-icon)
10. [Validating Your Project](#validating-your-project)
11. [Exporting a Standalone Windows Game](#exporting-a-standalone-windows-game)
12. [Troubleshooting & FAQ](#troubleshooting--faq)
13. [Third-Party Credits & Licenses](#third-party-credits--licenses)

---

## Quick Start

1. **Launch `PixelEngine - Roguelike.exe`**.
2. In the **Project Wizard**, create a new project folder or open an existing project under `projects/`.
3. **Build your first room:**
   - Use **Paint (`P`)** or **Fill (`F`)** with tiles from the **Tiles** palette tab to draw floors and walls.
   - Open the **Core** tab to place or move your **Hero Spawn** (`spawn_start`) and add **Exit Triggers**.
   - Place **Objects** (chests, locked doors, signs, pickups), **Items**, and **NPCs** from their palette tabs.
4. **Playtest instantly:** Press **`F5`** (or click **Playtest**) to play right inside the editor. Press **`Esc`** to return to editing.
5. **Validate your project:** Run **File → Validate Project...** to catch broken links, missing assets, or unreachable win conditions.
6. **Export your game:** Choose **File → Build Windows EXE...** to package a standalone distributable folder under `dist/`.

> Tip: Use **Help → Documentation** inside the editor at any time to open the online copy of this guide, or **Help → About...** to view version and license credits.

---

## Editor Layout & Controls

The editor window is divided into four areas:

- **Top Menu Bar & Room Controls:** `File`, `Edit`, `Room`, `Assets`, `View`, `Settings`, `Help`, room switcher dropdown with `<` / `>` arrows, and the **Playtest** button.
- **Left Tool Strip:** Quick access to editing tools (Select, Paint, Fill, Erase, placement tools, and map square picker).
- **Center Canvas:** Interactive room grid with zoom, pan, drag-to-move entities, and magenta `FX` target reticles when inspecting a specific-square particle effect.
- **Right Dock (Palette / Inspector):** Top half is the tabbed entity palette (`Core`, `Tiles`, `Objects`, `Items`, `NPCs`); bottom half is the scrollable, context-sensitive **Inspector** for the currently selected entity, room, item, cutscene, or player config. Drag the splitter bar between them to resize.

### Editor Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `V` | **Select** tool (click to inspect, drag to move entities) |
| `P` | **Paint** tiles (right-click erases to the room's default floor) |
| `F` | **Flood Fill** contiguous tiles |
| `E` | **Erase** tiles and entities |
| `G` | Toggle tile **Grid** |
| `[` / `]` | Switch to previous / next room or cutscene |
| `Delete` | Erase the currently selected map entity (`spawn_start` is protected) |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo room edits |
| `Ctrl + S` | Save project |
| `Ctrl + =` / `Ctrl + -` / `Ctrl + 0` | Zoom In / Zoom Out / Reset Zoom (`100%`) |
| `Middle Mouse` or `Space + Drag` | Pan across large rooms |
| `F5` | Toggle **Playtest** mode |

### Gameplay Controls (Playtest & Exported Games)

| Key | Action |
|---|---|
| `Arrow Keys` / `WASD` | Move, bump-attack enemies, bump-talk to NPCs, or unlock doors |
| `Space` / `E` | Interact with facing NPC/object or attack facing enemy |
| `I` | Open / close **Inventory** (`Enter` / `E` / `Space` to equip or use items) |
| `.` (Period) | Wait one turn |
| `F11` / `Alt + Enter` | Toggle fullscreen (clean integer / letterboxed scaling) |
| `Esc` | Close active overlay or exit playtest / game |

---

## Rooms, Spawns & Exit Triggers

- **Creating & Cloning Rooms:** Use **Room → New Room** (with optional **Copy Existing Room** template) or **Room → Duplicate Current Room** to reuse layouts, walls, and decorations quickly.
- **Room Settings (`Room → Room Settings...`):** Rename rooms, resize grid dimensions, set default floor tile, and manage room audio.
- **Spawns:** Every room can define one or more named spawn points (for example `spawn_start` in your starting room). Use **Set Spawn** / **Move Spawn** from the **Core** tab to reposition where the player enters.
- **Invisible Exit Triggers (`Core` tab):**
  - Exits are invisible during gameplay and can be placed on any walkable floor tile, doorway, or locked door (once unlocked).
  - Configure an exit to transfer the player to another **Room + Spawn Point**, launch a **Cutscene**, require an **Item** or **Flag**, trigger **Victory** directly, or play a **Particle Effect** on step/arrival.
- **Canvas Alignment & Grid:** Toggle **View → Show Grid (`G`)** and choose **View → Align Canvas: Left / Right** to match your preferred workspace layout.

---

## NPCs, Combat & AI

### Friendly NPCs
- Configure multi-line **Dialogue Trees** with **Yes/No** branches.
- Attach optional **Give Item** rewards directly to dialogue responses (with a **Once Only** toggle so players cannot claim the reward repeatedly).
- Use **Quest Turn-In** presets to accept goal items and grant rewards or trigger victory.
- Attach **Cutscene** triggers and **Particle Triggers** (`on_interact`).

### Hostile NPCs
- **Stats:** Set **Max HP** and starting **HP** independently (`±1`), plus **ATK** and **DEF**.
- **Movement Mode:** `Stationary` or `Patrol` (with independent **Patrol Range**).
- **Chase Behavior:**
  - `Chase on Sight` — pursues the player as soon as they enter **Sight Range**.
  - `Chase if Attacked` — stays idle or patrolling until hit by the player.
  - `Never Chase` — holds position or continues its patrol without pursuing.
- **Sight Range:** Controls detection distance independently from **Patrol Range**.
- **Weighted Loot Drops:** Configure primary and extra item drop slots with percentage chances up to `100%`.
- **Directional Sprites:** Both the Hero and NPCs support 1-, 2-, or 4-directional sprite setups.

### Movement & Checkpoints
Under the **Settings** menu you can toggle:
- **Interpolate Movement:** Smooth slide transitions between tiles vs. instant snap movement.
- **Enable Checkpoints:** Snapshot-based run checkpoint behavior.

---

## Items, Objects & Dialogue Trees

### Item Types
- **`Weapon`:** Equippable slot granting `+ATK`. Supports weapon attack and/or pickup particle effects.
- **`Armor`:** Equippable slot granting `+DEF`.
- **`Consumable`:** Single-use item (e.g., healing potion). Supports use and/or pickup particle effects.
- **`Key`:** Unlocks matching locked doors, chests, or exits.
- **`Goal`:** Supports three modes:
  - `Victory (win on pickup)` — ends the run immediately when picked up.
  - `Escape via Exit` — paired with a locked victory exit.
  - `Quest Turn-In` — paired with a friendly NPC or turn-in object.

### Placed Objects
Built-in inspector presets make common roguelike interactions quick to wire:
- **Chest Loot:** Optional key requirement and open-chest sprite swap.
- **Sign Dialogue:** Short readable message on interact.
- **Pickups:** World items placed directly on the map.
- **Locked Gates / Doors:** Block movement until unlocked with the required key (can also hold an exit trigger underneath).
- **Quest Turn-Ins:** Complete objectives and advance story flags.
- **Cutscene & Particle Triggers:** Fire Story Mode cutscenes or `.ppfx` bursts on interact or step.

---

## Story Mode Cutscenes & Start Screen

- **Start Screen (`Settings → Start Screen...`):** Toggle an optional title screen with custom artwork (`.png`, `.jpg`, `.bmp`), looping music, and an optional intro cutscene before gameplay begins.
- **Cutscenes (`Room → New Cutscene (Story Mode)`):**
  - Assign custom illustration artwork (`.png`, `.jpg`, `.jpeg`, `.bmp` — copied into your project's `cutscenes/` folder automatically), story narration text, and looping audio.
  - Choose post-cutscene routing: **Return to Same Room**, **Room + Spawn**, **Next Cutscene**, or **Victory**.
  - Chain multiple cutscenes together safely; the runtime prevents accidental infinite loops.

---

## Asset Libraries (Sprites & Audio)

### Sprite Library & Sprite Sheet Slicer
- Open **Assets → Sprite Library...** to browse, import, preview, rename, select, or delete project sprites (stored in `assets/`).
- Supported single-image formats: **`.png`**, **`.psif`** (PixelSprite), **`.jpg` / `.jpeg`**, and **`.bmp`**.
- Open **Assets → Import Sprite Sheet...** to slice multi-frame sheets into individual grid tiles/sprites.

### Sound Library
- Open **Assets → Sound Library...** to import, preview, select, or delete **`.mp3`** and **`.wav`** audio files (stored in `sounds/`).
- Assign music to rooms (with volume `1–99` and loop settings), cutscenes, and the start screen.
- Assign global sound effects in **Settings → Game Settings...** (see below).

---

## Particle Effects & PixelParticle (`.ppfx`) Guide

PixelEngine: Roguelike natively supports **PixelParticle (`.ppfx`)** animated particle bundles for combat hits, magic spells, traps, pickups, doors, dialogue, and room transitions.

- **Create free `.ppfx` effects with PixelParticle:** https://pixel-sprite-editor.itch.io/pixel-particle
  *(You can also click the **`i`** info badge in the top-right of the Particle Library to open this link directly.)*
- **Prepacked built-in effect:** Every project and exported game includes **`arcane_burst.ppfx`** out of the box so you can test and use particle bursts immediately.

### Using the Particle Library (`Assets → Particle Library...`)

1. Open **Assets → Particle Library...** from the top menu bar (or click any particle picker button inside the Inspector).
2. Browse the left list pane:
   - **`[Built-in]`** effects are bundled automatically with the engine and exported games.
   - **`[Project]`** effects live inside your project's `particles/` folder and are bundled when you build your game.
3. Select an effect to view its **live animated preview** on the right, rendered centered over a subtle `32×32` reference tile square.
   - Click **Replay** (or click directly on the preview stage) to restart the burst.
   - The footer displays **Frames**, **frame duration (`ms`)**, **total duration (`s`)**, **Cell size**, **Blend mode**, and **Source**.

### Importing a Custom `.ppfx` File

1. In the **Particle Library**, click **`+ Import .ppfx`**.
2. Click **Browse...** and choose a `.ppfx` file (or paste the path directly into **File Path (.ppfx)**).
3. *(Optional)* Enter a custom **Effect Name**. It is automatically slugified into a safe filename (e.g., `Frost Nova` → `frost_nova.ppfx`).
4. Click **Import**.

During import, the editor validates the archive and copies it into `<project>/particles/<name>.ppfx`. If an import fails, an error message explains the exact issue (missing `manifest.json`, bad grid dimensions, missing spritesheet PNG, or spritesheet smaller than `columns × frameWidth` by `rows × frameHeight`).

> **Note:** Built-in filenames (such as `arcane_burst.ppfx`) cannot be overwritten on import. Enter a different **Effect Name** if you want to import a copy under a new name.

### Deleting Particle Effects

- **`[Built-in]`** effects are protected and cannot be deleted.
- **`[Project]`** effects cannot be deleted while referenced anywhere in your project (items, weapons, NPCs, objects, exits, or player combat settings). The status bar tells you where it is still in use.
- Clear those references first (using the **`x`** clear button next to any particle picker or **Clear** inside picker mode), then delete the effect cleanly from disk.

### Where You Can Attach Particle Effects

You can attach any `.ppfx` effect in the **Inspector** across six places:

| Where to Configure | Inspector Section | Trigger Options |
|---|---|---|
| **Weapons (`ItemDef`, type `weapon`)** | `--- PARTICLE EFFECT ---` | `On Weapon Attack`, `On Pickup`, or `Attack & Pickup` |
| **Other Items (`consumable`, `armor`, `key`, `goal`)** | `--- PARTICLE EFFECT ---` | `On Item Use`, `On Pickup`, or `Pickup & Use` |
| **Player Combat** (**Core → Player Character**) | `--- COMBAT PARTICLES ---` | `Unarmed / Default Attack` and `When Player Damaged` |
| **Any NPC (Friendly or Hostile)** | `--- PARTICLE EFFECTS ---` | When damaged (`damaged_particle`) |
| **Friendly NPCs** | `--- PARTICLE TRIGGER ---` | On interact / talk (`on_interact`) |
| **Placed Objects** | `--- PARTICLE TRIGGER ---` | `on_interact` or `on_step` |
| **Exit Triggers** | `--- PARTICLE EFFECT ---` | `Particle on Step/Arrival` |

To remove a particle from a slot, click the small **`x`** button next to its picker button, or open the picker and click **Clear**.

### Target Square Modes

Every particle trigger lets you choose **where** the burst spawns via the **`Square:`** dropdown:

- **Event / Target / Struck / Exit Tile** *(default varies by slot)*: anchors the burst to the entity, enemy hit, exit, or arrival tile.
- **Player Tile:** anchors the burst to the player's current position.
- **Tile Ahead of Player:** anchors the burst to the tile the player is currently facing (great for directional weapon slashes or spells).
- **Specific Square `(X, Y)`:** anchors the burst to any fixed room tile coordinate.
  - When **`Specific Square (X, Y)`** is selected, click **`Click Map to Pick Square`** and click any tile on the room canvas.
  - While inspecting an entity or config with coordinate-targeted particles, the canvas draws a magenta **`FX`** target reticle on that tile so you can verify placement at a glance.

### How Particles Render in Gameplay

- Particle bursts play in **real time** (wall-clock animation independent of turn pauses) right after you trigger them.
- Each frame aligns its per-frame pivot offset to the center of the target tile, allowing tall or offset effects (such as pillars, explosions, or floating wisps) to sit accurately above or around the tile.
- Particles render **above characters/actors and below floating damage text**, so combat numbers remain readable.
- Switching between `alpha_blend` and additive blending is handled automatically from the `.ppfx` manifest.

### `.ppfx` Archive Format Reference

A `.ppfx` file is a standard **ZIP archive** with a `.ppfx` extension containing:

1. **`manifest.json`** — UTF-8 JSON metadata describing the animation grid, timing, pivot offsets, and blend mode.
2. **A spritesheet PNG** — referenced by `sheet` (defaults to `sheet.png`).

#### Required `manifest.json` Fields

| Field | Type | Description |
|---|---|---|
| `format` | string | Must be `"ppfx"`. |
| `rows` | integer | Number of grid rows in the spritesheet (`>= 1`). |
| `columns` | integer | Number of grid columns in the spritesheet (`>= 1`). |
| `frameWidth` | integer | Width of each frame cell in pixels (`>= 1`). |
| `frameHeight` | integer | Height of each frame cell in pixels (`>= 1`). |
| `frameCount` | integer | Total frames to play (`1 <= frameCount <= rows * columns`). |
| `frameDurationMs` | integer | Milliseconds per frame (`>= 1`). |

#### Optional `manifest.json` Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `sheet` | string | `"sheet.png"` | Filename of the PNG spritesheet inside the ZIP archive. |
| `blendMode` | string | `"alpha_blend"` | Any value containing `"additive"` (case-insensitive) uses additive RGBA blending; otherwise standard alpha blending is used. |
| `pivotOffsets` | array | `[]` | List of `{ "x": number, "y": number }` objects (one per frame). Offsets are in pixels from each cell's center to the effect's origin (`+x` right, `+y` down). |
| `effects` | array | `[]` | Optional effect metadata list (the first item's `name` is read if present). |

#### Spritesheet Layout Rules

- Frames are read **left-to-right, top-to-bottom** (`row = index // columns`, `column = index % columns`).
- The PNG dimensions must be **at least** `columns * frameWidth` pixels wide by `rows * frameHeight` pixels tall.
- Transparency (RGBA alpha channel) is preserved automatically.

#### Example `manifest.json` (excerpt from `arcane_burst.ppfx`)

```json
{
  "format": "ppfx",
  "version": 1,
  "rows": 1,
  "columns": 30,
  "frameWidth": 129,
  "frameHeight": 137,
  "frameCount": 30,
  "frameDurationMs": 40,
  "pivotOffsets": [
    { "x": 1.5, "y": -34.5 },
    { "x": 3.5, "y": -28.5 }
  ],
  "pivotOffsetsNote": "pixels from each cell's center to the effect's origin, x right, y down",
  "blendMode": "alpha_blend",
  "sheet": "sheet.png"
}
```

---

## Game Settings, Global SFX & Custom EXE Icon

Open **Settings → Game Settings...** to configure project-wide options:

- **Project Name & Window Title:** Sets the title bar and default output `.exe` filename.
- **Victory Message:** Custom message shown when the player wins.
- **Global Sound Effects (SFX):** Pick `.mp3` / `.wav` files from your Sound Library for:
  - **Attack Hit** (`sfx_attack`)
  - **Player Hurt** (`sfx_hurt`)
  - **Pickup / Chest** (`sfx_pickup`)
  - **Unlock Door** (`sfx_unlock`)
  - **Victory** (`sfx_victory`)
  - **Game Over** (`sfx_gameover`)
- **Custom EXE Icon:** Browse for a square **`.ico`** or **`.png`** file (max `4 MB`). Allowed dimensions are **`16`, `24`, `32`, `48`, `64`, `128`, or `256` px**. If no custom icon is set (or if a file fails validation), the built-in Rogue icon is used.

---

## Validating Your Project

Run **File → Validate Project...** before shipping to check for:

- **Missing project config or rooms**
- **Missing start room, starting spawn, or intro cutscene**
- **Missing win condition** (no victory goal item or victory exit)
- **Broken item, dialogue, cutscene, or audio references**
- **Missing `.ppfx` particle references** (warnings when a configured effect cannot be found in `<project>/particles/` or built-ins)
- **Out-of-bounds `"Specific Square (X, Y)"` particle targets** (warnings when `(X, Y)` falls outside a room's width/height)

Fix all **errors** before exporting, and review **warnings** to avoid silent missing audio or visual effects in gameplay.

---

## Exporting a Standalone Windows Game

1. Save your project (**`Ctrl + S`**).
2. Run **File → Validate Project...** and resolve any errors.
3. Click **File → Build Windows EXE...**.
4. Wait for the build progress dialog to finish (you can cancel at any time).
5. Your standalone Windows game folder is generated inside `dist/<YourGameName>/` containing:
   - `<YourGameName>.exe` (stamped with your custom EXE icon if provided)
   - All bundled project rooms, sprites, audio, cutscenes, and `.ppfx` particles (including built-in `arcane_burst.ppfx`)
   - No Python source code exposed

Zip the **entire** `dist/<YourGameName>/` folder when sharing your game so all supporting assets and runtime libraries stay beside the `.exe`.

---

## Troubleshooting & FAQ

### My `.ppfx` file fails to import
- Confirm the file has a `.ppfx` extension and is a valid ZIP archive.
- Make sure `manifest.json` exists at the **root** of the ZIP (not nested inside a subfolder) and contains `"format": "ppfx"`.
- Verify `rows`, `columns`, `frameWidth`, `frameHeight`, `frameCount`, and `frameDurationMs` are all positive integers and `frameCount <= rows * columns`.
- Verify the referenced PNG (`sheet`, defaulting to `sheet.png`) exists at the root of the ZIP and is at least `columns × frameWidth` by `rows × frameHeight` pixels.

### I can't import a file named `arcane_burst.ppfx`
- Built-in effect names are protected so you cannot accidentally overwrite bundled assets. Enter a different **Effect Name** (for example `arcane_burst_custom`) inside the Import dialog.

### A particle effect won't delete
- `[Built-in]` effects can never be deleted.
- `[Project]` effects are blocked while assigned to any item, weapon, NPC, object, exit, or player combat slot. The status bar names the reference — clear it first, then retry **Delete**.

### My particle effect doesn't appear during playtest
- Confirm it appears in **Assets → Particle Library...** and animates in the preview pane.
- Run **File → Validate Project...** to check for missing `.ppfx` warnings or out-of-bounds `(X, Y)` target coordinates.
- Verify the trigger matches how you tested it (for example, `On Pickup` vs. `On Item Use`, `on_step` vs. `on_interact`, or weapon attack vs. unarmed default attack).
- If using `Specific Square (X, Y)`, make sure the magenta `FX` reticle is inside the visible camera/room bounds.

### My custom EXE icon isn't applied
- Icons must be **square** `.ico` or `.png` files sized exactly `16`, `24`, `32`, `48`, `64`, `128`, or `256` px and under `4 MB`.
- If validation fails during export, the builder logs a warning and falls back to the default Rogue icon so the build still succeeds.

### Where are my project files stored?
Each project lives in its own folder with human-readable assets:
- `project.json` — Game settings, player stats, global SFX, combat particles, start screen config.
- `project_catalog.json` — Tiles, objects, items, NPCs, and cutscenes.
- `rooms/*.json` — Room grids, spawns, placed entities, and exits.
- `assets/` — Imported sprites (`.png`, `.psif`).
- `sounds/` — Imported music and SFX (`.mp3`, `.wav`).
- `particles/` — Imported custom `.ppfx` effects.
- `cutscenes/` — Imported start screen and cutscene artwork.

---

## Third-Party Credits & Licenses

- **In-Game Font:** **Pixelify Sans** (`rogue_engine/assets/fonts/PixelifySans-Regular.ttf` / `PixelifySans-Bold.ttf`) — licensed under the **SIL Open Font License, Version 1.1** (see [OFL.txt](rogue_engine/assets/fonts/OFL.txt) and https://github.com/eifetx/Pixelify-Sans).
- **Particle Authoring Companion:** **PixelParticle** — https://pixel-sprite-editor.itch.io/pixel-particle
