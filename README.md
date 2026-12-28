# <img src="docs/images/rogue_icon.png" alt="PixelEngine icon" height="28" align="absmiddle" /> PixelEngine: Roguelike — User Guide

**Create a playable 2D turn-based roguelike RPG in minutes — zero coding required, royalty-free standalone Windows `.exe` export.**

PixelEngine: Roguelike gives you a visual room editor, turn-based dungeon combat, configurable enemy AI, branching dialogue, Story Mode cutscenes, audio & **PixelParticle (`.ppfx`)** effects, built-in project validation, and one-click standalone Windows packaging in a single desktop workspace.

> **Don't have PixelEngine: Roguelike yet?** Download it on itch.io: https://pixel-sprite-editor.itch.io/pixelengine-roguelike

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Editor Layout & Controls](#editor-layout--controls)
3. [Rooms, Tiles, Spawns & Exit Triggers](#rooms-tiles-spawns--exit-triggers)
4. [NPCs, Combat & AI](#npcs-combat--ai)
5. [Items, Objects & Dialogue Trees](#items-objects--dialogue-trees)
6. [Story Mode Cutscenes & Start Screen](#story-mode-cutscenes--start-screen)
7. [Asset Libraries (Sprites & Audio)](#asset-libraries-sprites--audio)
8. [Particle Effects & PixelParticle (`.ppfx`)](#particle-effects--pixelparticle-ppfx)
9. [Game Settings, Sound Effects & Custom EXE Icon](#game-settings-sound-effects--custom-exe-icon)
10. [Validating Your Project](#validating-your-project)
11. [Exporting a Standalone Windows Game](#exporting-a-standalone-windows-game)
12. [Troubleshooting & FAQ](#troubleshooting--faq)
13. [Credits & Licenses](#credits--licenses)

---

## Quick Start

1. **Launch `PixelEngine - Roguelike.exe`**.
2. In the **Project Wizard**, create a new project folder or open an existing one.
3. **Build your first room:**
   - Use **Paint (`P`)** or **Fill (`F`)** with tiles from the **Tiles** tab to draw floors and walls.
   - Place **Objects** (chests, locked doors, signs, pickups), **Items**, and **NPCs** from their palette tabs — or click **`+ Create New`** on any tab to make your own.
   - Open the **Core** tab to place or move your **Spawn** point, configure your **Player Character**, place **Exit Triggers**, and set **Room Music**.
4. **Playtest instantly:** Press **`F5`** (or click **Playtest**) to play right inside the editor. Press **`Esc`** to return.
5. **Validate your project:** Run **File → Validate Project...** to catch broken links, missing assets, or missing win conditions.
6. **Export your game:** Choose **File → Build Windows EXE...** to package a standalone distributable folder.

> Tip: Use **Help → Documentation** inside the editor to open this guide online, or **Help → About...** to view version and license credits.

---

## Editor Layout & Controls

The editor window has four areas:

- **Top Menu Bar & Room Controls:** `File`, `Edit`, `Room`, `Assets`, `View`, `Settings`, `Help`, the room/cutscene switcher dropdown with `<` / `>` arrows, and the **Playtest** button.
- **Left Tool Strip:** Quick buttons for **Select**, **Paint**, **Fill**, **Erase**, placement tools, and the particle square picker.
- **Center Canvas:** Interactive room grid with zoom, pan, horizontal/vertical scrollbars for large rooms, drag-to-move entities, and magenta **`FX`** target reticles when inspecting a specific-square particle effect.
- **Right Dock (Palette & Inspector):**
  - **Top (Palette):** Five tabs — **`Tiles`**, **`Objects`**, **`Items`**, **`NPCs`**, and **`Core`**. Click **`+ Create New Tile / Object / Item / NPC`** to open the creator dialog for that tab.
  - **Bottom (Inspector):** Context-sensitive, scrollable settings panel for the selected tile, entity, item, room, spawn, music marker, exit, cutscene, or player character. Drag the splitter bar between the Palette and Inspector to resize.

![PixelEngine: Roguelike editor layout showing the menu bar, tool strip, room canvas, Tiles tab with F/W/solid badges, and Tile Inspector](docs/images/editor-layout.png)

*Editor workspace showing the **`F`** (default floor), **`W`** (default perimeter wall), and red dot (solid tile) badges in the **Tiles** tab alongside the **Tile Inspector**.*

### Editor Shortcuts

| Shortcut | Action |
|---|---|
| `V` | **Select** tool (click to inspect, drag to move entities) |
| `P` | **Paint** tiles (right-click erases to the room's default floor) |
| `F` | **Flood Fill** contiguous tiles |
| `E` | **Erase** tiles and entities |
| `G` | Toggle tile **Grid** |
| `[` / `]` | Switch to previous / next room or cutscene |
| `Delete` | Erase the currently selected map entity (the starting spawn is protected) |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo room edits |
| `Ctrl + S` | Save project |
| `Ctrl + =` / `Ctrl + -` / `Ctrl + 0` | Zoom In / Zoom Out / Reset Zoom (`100%`) |
| `Middle Mouse` or `Space + Drag` | Pan across large rooms |
| `Esc` | Cancel **Pick Particle Square** mode (or close the active dialog) |
| `F5` | Toggle **Playtest** mode |

### Gameplay Controls (Playtest & Exported Games)

| Key | Action |
|---|---|
| `Arrow Keys` / `WASD` | Move, bump-attack enemies, bump-talk to NPCs, or unlock doors |
| `Space` / `E` | Interact with facing NPC or object, or attack facing enemy |
| `I` | Open / close **Inventory** (`Enter` / `E` / `Space` to equip or use items) |
| `.` (Period) | Wait one turn |
| `F11` / `Alt + Enter` | Toggle fullscreen (clean letterboxed scaling) |
| `Esc` | Close active overlay or exit playtest / game |

On **Victory** and **Game Over** screens:
- Use **`Arrow Keys` / `Tab`** and **`Enter`** (or click) to choose **START OVER** or **EXIT**.
- When checkpoints are enabled and a checkpoint exists, press **`C`** (or click **`[C] LOAD CHECKPOINT`**) to resume from your checkpoint.

---

## Rooms, Tiles, Spawns & Exit Triggers

### Creating, Cloning & Managing Rooms
- **Room → New Room:** Create a blank room, or choose **Copy Existing Room** from the dropdown to start from an existing layout.
- **Room → Duplicate Current Room:** Quickly clone the room you are currently editing.
- **Room → Room Settings...:** Rename the room, resize its width and height, or **Delete Room** (click again to confirm).
- **Room → Inspect Room:** Open the current room's settings in the Inspector.
- **View Menu:** Toggle **Show Grid (`G`)**, zoom controls, and **Align Canvas: Left / Right**.

### Tiles
- Select any tile in the **Tiles** tab to edit its sprite, toggle **Walkable: YES / NO**, set it as the current room's default floor (**Set as Room Floor**) or default perimeter wall (**Set as Room Wall**), or **Delete Tile**.
- Click **`+ Create New Tile`** to add as many custom floor, wall, and decoration tiles as you want — you can paint any mix of them inside any room.
- **Palette Badges (`Tiles` Tab):**
  - **`F` (green):** The **current room's default floor** — used automatically for unpainted interior tiles and when erasing tiles back to default.
  - **`W` (amber):** The **current room's default perimeter wall** — drawn along the room's outer border (optional; can be set to None in **Room Settings...**).
  - **Red dot (top-right):** Marks a solid (non-walkable) tile.
- Default **`F`** and **`W`** assignments are **per room**, not per project, so every room can use its own floor and wall theme.

### Spawns & Room Music (`Core` Tab)
- **Spawns:** Place named spawn points where the player starts or arrives from another room. Drag to reposition or use **Move Spawn**. Non-starting spawns can be deleted from the Inspector (**`- Delete Spawn`**).
- **Room Music:** Place or select the **Music** marker from the **Core** tab to assign a background track from your Sound Library, toggle **`Loop Audio`**, and set **Volume (`1–99`)**.

### Invisible Exit Triggers (`Core` Tab)
- Exit triggers are **invisible during gameplay** and can be placed on any walkable floor tile, doorway, or locked door (which becomes walkable once unlocked).
- Configure an exit to:
  - Transfer the player to another **Room + Spawn Point**
  - Launch a **Cutscene**
  - Require an **Item** or **Flag** to pass
  - Trigger **Victory** directly
  - Play a **Particle Effect** on step/arrival

---

## NPCs, Combat & AI

Click **`+ Create New NPC`** on the **NPCs** tab to add characters, then customize them in the Inspector (or **Delete NPC**).

### Friendly NPCs
- Build multi-line **Dialogue Trees** with **Yes/No** branches.
- Attach optional **Give Item** rewards per dialogue response (with a **Once Only** toggle so players can't claim the reward repeatedly).
- Use **Quest Turn-In** presets to accept goal items and grant rewards or trigger victory.
- Attach **Cutscene** triggers and **Particle Triggers** (`On Interact / Talk`).

### Hostile NPCs
- **Stats:** Set **Max HP** and starting **HP** independently (`±1`), plus **ATK** and **DEF**.
- **Movement Mode:** `Stationary` or `Patrol` (with independent **Patrol Range**).
- **Chase Behavior:**
  - `Chase on Sight` — pursues the player as soon as they enter **Sight Range**.
  - `Chase if Attacked` — stays idle or patrolling until hit by the player.
  - `Never Chase` — holds position or continues its patrol without pursuing.
- **Sight Range:** Detection distance configured separately from **Patrol Range**.
- **Weighted Loot Drops:** Primary and extra item drop slots with percentage chances up to `100%`.
- **Directional Sprites:** Both the Hero and NPCs support 1-, 2-, or 4-directional sprites.

### Movement & Checkpoints (`Settings` Menu)
- **Interpolate Movement:** Toggle smooth slide movement between tiles vs. instant snap movement.
- **Enable Checkpoints:** Toggle checkpoint snapshots so players can choose **`[C] LOAD CHECKPOINT`** after dying.

---

## Items, Objects & Dialogue Trees

Click **`+ Create New Item`** or **`+ Create New Object`** on their palette tabs to add entries, and customize or delete them in the Inspector.

### Item Types
- **`Weapon`:** Equippable slot granting `+ATK`. Supports weapon attack and/or pickup particle effects.
- **`Armor`:** Equippable slot granting `+DEF`.
- **`Consumable`:** Single-use item (e.g., healing potion). Supports use and/or pickup particle effects.
- **`Key`:** Unlocks matching locked doors, chests, or exits.
- **`Goal`:** Supports three modes:
  - `Victory (win on pickup)` — wins immediately when picked up.
  - `Escape via Exit` — paired with an exit's required item / victory setting.
  - `Quest Turn-In` — paired with a friendly NPC or turn-in object.

Items can also launch a **Cutscene** (`On Pickup`, `On Use`, or `Pickup & Use`, with optional **Return to Same Room**) and play a **Particle Effect**.

### Placed Objects
Built-in Inspector presets make common interactions quick to configure:
- **Chest Loot:** Optional key requirement and open-chest sprite swap.
- **Sign Dialogue:** Readable message when interacted with.
- **Pickups:** World items placed directly on the map.
- **Locked Gates / Doors:** Block movement until unlocked with the required key (can also hold an exit trigger underneath).
- **Quest Turn-Ins:** Complete objectives and advance story flags.
- **Cutscene & Particle Triggers:** Fire cutscenes or particle bursts on **`ON INTERACT`** or **`ON STEP`**.

---

## Story Mode Cutscenes & Start Screen

- **Start Screen (`Settings → Start Screen...`):** Enable an optional title screen with custom artwork (`.png`, `.jpg`, `.jpeg`, `.bmp`), looping background music, and an optional intro cutscene before gameplay begins. When enabled, it also appears in the top room switcher dropdown so you can preview it anytime.
- **Cutscenes (`Room → New Cutscene (Story Mode)`):**
  - Pick custom artwork (`.png`, `.jpg`, `.jpeg`, `.bmp`), write narration text, and assign looping music.
  - Choose what happens after the cutscene finishes: **Return to Same Room**, go to a **Room + Spawn**, chain to a **Next Cutscene**, or trigger **Victory**.
  - Chained cutscenes automatically guard against infinite loops.

---

## Asset Libraries (Sprites & Audio)

### Sprite Library (`Assets → Sprite Library...`)
- Browse all project sprites with **`< Prev` / `Next >`** pagination and a live preview sidebar.
- **`+ Import Sprite`:** Import individual **`.png`**, **`.psif`** (PixelSprite), **`.jpg` / `.jpeg`**, or **`.bmp`** files.
- **`+ Import Sheet`:** Open the **Sprite Sheet Slicer** directly.
- **Edit & Organize Selected Sprite:**
  - **Rename** or **Clone Sprite**
  - **Rot 90° CW** / **Rot 90° CCW**
  - **Mirror H** / **Mirror V**
  - **Delete Sprite** (protected — warns and blocks deletion if the sprite is still used by a tile, object, item, NPC, or player)

### Sprite Sheet Slicer (`Assets → Import Sprite Sheet...`)
- Load a sprite sheet image and slice it in either mode:
  - **Square Size Presets:** **`16×16`**, **`32×32`**, or **`48×48`** pixels.
  - **Custom Grid Mode:** Adjust rows (**`R-` / `R+`**) and columns (**`C-` / `C+`**) to slice uneven or large sheets evenly.

### Sound Library (`Assets → Sound Library...`)
- Import **`.mp3`** and **`.wav`** files for music and sound effects.
- **Preview** tracks directly inside the library.
- **Delete** unused tracks (protected — blocks deletion while a sound is still referenced by a room, cutscene, start screen, or global SFX slot).

---

## Particle Effects & PixelParticle (`.ppfx`)

PixelEngine: Roguelike supports **PixelParticle (`.ppfx`)** animated bursts for attacks, spells, damage hits, pickups, chests, doors, NPC conversations, and room transitions.

- **Get PixelParticle free:** https://pixel-sprite-editor.itch.io/pixel-particle
  *(You can also click the **`i`** info badge in the top-right corner of the Particle Library to open this page.)*
- **Ready out of the box:** Every project and exported game includes the built-in **`arcane_burst.ppfx`** effect automatically.

### Using the Particle Library (`Assets → Particle Library...`)
1. Browse the list on the left:
   - **`[Built-in]`** effects are bundled automatically with the engine and exported games.
   - **`[Project]`** effects are the custom `.ppfx` files you import into your project.
2. Select an effect to watch its **live animated preview** centered over a `32×32` reference tile square.
   - Click **Replay** (or click the preview box) to restart it.
   - The preview footer shows frame count, speed, total duration, cell size, blend mode, and source.

![Particle Library modal showing built-in and project .ppfx effects with live animated preview centered on a 32x32 reference tile](docs/images/particle-library.png)

*The **Particle Library** showing `[Built-in]` vs. `[Project]` tags, the live animated preview over a `32×32` reference tile, **`+ Import .ppfx`**, and the **`i`** link to PixelParticle.*

### Importing a `.ppfx` Effect
1. Click **`+ Import .ppfx`** in the **Particle Library**.
2. Click **Browse...** and choose your `.ppfx` file (or paste the path directly).
3. *(Optional)* Enter a custom **Effect Name**.
4. Click **Import**.

The editor validates the file automatically before adding it to your project. If a file isn't valid, an error message tells you what's wrong.

> Built-in names like `arcane_burst.ppfx` cannot be overwritten. Enter a different **Effect Name** if you want to import another copy under a new name.

### Deleting Particle Effects
- **`[Built-in]`** effects cannot be deleted.
- **`[Project]`** effects cannot be deleted while still assigned anywhere in your project. The status bar tells you what still uses it — clear those slots first (with the small **`x`** button next to the picker, or **Clear** inside picker mode), then delete again.

### Where to Attach Particle Effects

| Where to Configure | Inspector Section | Trigger Options |
|---|---|---|
| **Weapons** | `--- PARTICLE EFFECT ---` | `On Weapon Attack`, `On Pickup`, or `Attack & Pickup` |
| **Other Items** | `--- PARTICLE EFFECT ---` | `On Item Use`, `On Pickup`, or `Pickup & Use` |
| **Player Character** (`Core` tab) | `--- COMBAT PARTICLES ---` | `Unarmed / Default Attack` and `When Player Damaged` |
| **Any NPC** (Friendly or Hostile) | `--- PARTICLE EFFECTS ---` | When damaged |
| **Friendly NPCs** | `--- PARTICLE TRIGGER ---` | `On Interact / Talk` |
| **Placed Objects** | `--- PARTICLE TRIGGER ---` | `ON INTERACT` or `ON STEP` |
| **Exit Triggers** | `--- PARTICLE EFFECT ---` | `Particle on Step/Arrival` |

### Choosing Where the Effect Plays (`Square:`)
- **Event / Target / Struck / Exit Tile** *(slot default)*: Plays on the tile of the entity, enemy hit, exit, or arrival.
- **Player Tile:** Plays on the player's current tile.
- **Tile Ahead of Player:** Plays on the tile the player is facing.
- **Specific Square `(X, Y)`:** Plays on any fixed tile in the room.
  - Click **`Click Map to Pick Square`**, then click any tile on the canvas (press **`Esc`** to cancel).
  - A magenta **`FX`** reticle appears on the map whenever that entity or setting is selected, so you can see exactly where it will fire.

![Editor showing an object's Particle Trigger set to Specific Square (X, Y) and the magenta FX target reticle on the room canvas](docs/images/particle-target-reticle.png)

*Selecting an object with a **`Specific Square (X, Y)`** particle trigger highlights the exact destination tile on the canvas with a magenta **`FX`** reticle.*

During gameplay, particles play in real time above characters and below floating damage numbers, with full transparency and automatic pivot alignment.

---

## Game Settings, Sound Effects & Custom EXE Icon

Open **Settings → Game Settings...** to customize:

- **Project Name & Window Title:** Shown in the title bar and used for the exported `.exe` filename.
- **Victory Message:** Custom message displayed when the player wins.
- **Global Sound Effects:** Pick `.mp3` / `.wav` files from your Sound Library for:
  - **Attack Hit**
  - **Player Hurt**
  - **Pickup / Chest**
  - **Unlock Door**
  - **Victory**
  - **Game Over**
- **EXE Icon:** Choose a square **`.ico`** or **`.png`** file (max `4 MB`) sized **`16`, `24`, `32`, `48`, `64`, `128`, or `256` px**. If none is selected, the built-in Rogue icon is used.

---

## Validating Your Project

Run **File → Validate Project...** at any time to scan for:
- Missing starting room, starting spawn, or intro cutscene
- Missing win condition (no victory goal item or victory exit)
- Broken item, dialogue, cutscene, or audio references
- Missing `.ppfx` particle references
- Out-of-bounds **`Specific Square (X, Y)`** particle target coordinates

When triggered before an export, you can fix the reported issues or choose **Build Anyway** if you only have non-blocking warnings.

---

## Exporting a Standalone Windows Game

1. Save your project (**`Ctrl + S`**).
2. Run **File → Validate Project...** and fix any errors.
3. Click **File → Build Windows EXE...**.
4. Watch the build progress dialog (click **Cancel** if you need to stop).
5. When finished, click **Open Output Folder** to jump straight to your built game under `dist/<YourGameName>/`.

### Packaging & Uploading Releases (itch.io & Other Publishers)

1. **Test the exported build first:** Open `dist/<YourGameName>/` and double-click `<YourGameName>.exe` to confirm your start screen, music, particles, rooms, and ending all work outside the editor.
2. **Zip the *entire* folder (never just the `.exe`):**
   - Right-click `dist/<YourGameName>/` → **Compress to ZIP file** (or **Send to → Compressed (zipped) folder**).
   - Give the zip a clean release name, e.g., `MyGame-Win64-v1.0.zip`.
   - Keep **everything** inside that folder together — your `.exe` depends on the accompanying data and runtime folders beside it.
3. **Upload to itch.io (or similar storefront):**
   - On your project's edit page, upload `MyGame-Win64-v1.0.zip` under **Uploads**.
   - Check the **Windows** platform box (and add a clear display name like `Windows (64-bit)`).
   - If you mention launch instructions on your store page, remind players to **extract the whole `.zip` before running `<YourGameName>.exe`** (don't launch it from inside the zip preview window).
4. **Update cleanly on new versions:** Rebuild, re-zip the full `dist/<YourGameName>/` folder with the new version number (e.g., `v1.1`), and upload the new zip as a replacement (or use itch.io's `butler` uploader on the `dist/<YourGameName>/` folder).
5. **Before publishing checklist:**
   - Custom **Project Name** / **Window Title** and **EXE Icon** set in **Settings → Game Settings...**
   - Validated with zero errors (**File → Validate Project...**)
   - Tested after extracting the final `.zip` into a fresh folder (not just inside `dist/`)
   - No personal/temporary test files left inside the zip

> **Note:** Unsigned Windows `.exe` files may trigger a Windows SmartScreen prompt ("More info → Run anyway") when first downloaded from the web — this is normal for indie builds without a paid code-signing certificate.

---

## Troubleshooting & FAQ

### My `.ppfx` file won't import
- Make sure the file ends in `.ppfx` and was exported cleanly from **PixelParticle**.
- If the error says it's a built-in name, type a different **Effect Name** before clicking **Import**.

### A particle, sprite, or sound won't delete
- Built-in particle effects cannot be deleted.
- Custom particles, sprites, and sounds cannot be deleted while still assigned to something in your project. Check the status message to see where it's used, clear or replace that reference, then delete again.

### My particle effect doesn't play during playtest
- Open **Assets → Particle Library...** and verify the effect previews properly.
- Run **File → Validate Project...** to check for missing particle warnings or out-of-bounds target coordinates.
- Double-check the trigger option matches how you tested it (for example, `On Pickup` vs. `On Item Use`, `ON STEP` vs. `ON INTERACT`, or weapon attack vs. unarmed default attack).

### My custom EXE icon didn't apply
- Make sure the image is a **square** `.ico` or `.png` sized exactly `16`, `24`, `32`, `48`, `64`, `128`, or `256` px and under `4 MB`. If it doesn't meet those rules, the exporter falls back to the default Rogue icon.

### Can I move or back up my project?
- Yes — each project is self-contained inside its own folder. Copy the whole folder to back it up or open it on another machine using the **Project Wizard**.

---

## Credits & Licenses

- **In-Game Font:** **Pixelify Sans** — licensed under the **SIL Open Font License, Version 1.1** (https://github.com/eifetx/Pixelify-Sans).
- **Particle Authoring Companion:** **PixelParticle** — https://pixel-sprite-editor.itch.io/pixel-particle
