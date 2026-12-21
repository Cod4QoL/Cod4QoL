<p align="center">
  <img alt="Cod4QoL" src="logo.png" width="420">
</p>

<h1 align="center">Cod4QoL</h1>

<p align="center">
  <b>Quality-of-life client mod for Call of Duty 4: Modern Warfare</b><br>
  Retail 1.7 · CoD4X compatible · Separate launcher, so vanilla stays vanilla
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.3-6aa84f">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-0078d6">
  <img alt="Architecture" src="https://img.shields.io/badge/arch-x86%20(32--bit)-555">
  <img alt="Game" src="https://img.shields.io/badge/CoD4-1.7%20%2B%20CoD4X-2d2d2d">
</p>

---

Cod4QoL adds modern display, image, performance and convenience options to Call of Duty 4. It runs as a separate
launcher (`Cod4QoL.exe`) that starts the game and loads an in-game panel. **Nothing is installed into your game
folder.** Starting `iw3mp.exe` the usual way gives you the plain, untouched game.

<p align="center">
  <img alt="Cod4QoL in game: replacement HUD and the Cod4QoL panel" src="screenshot.png" width="900">
</p>

## Contents

- [Highlights](#highlights)
- [Installation](#installation)
- [Usage](#usage)
- [Features](#features)
- [Default hotkeys](#default-hotkeys)
- [Configuration files](#configuration-files)
- [Known issues and caveats](#known-issues-and-caveats)
- [FAQ](#faq)
- [Credits and licenses](#credits-and-licenses)

## Highlights

- **Borderless fullscreen** without the mouse tugging, plus exclusive fullscreen and windowed modes
- **Render scale 50–200%** with AMD FSR 1 or bicubic upscaling, and supersampling above 100%
- **Sharpening** (AMD CAS, AMD RCAS, LumaSharpen or unsharp mask) and color controls (saturation, vibrance, contrast, brightness, gamma)
- **Precise FPS limiter** with 75/150/225 presets and the classic 125/250/333 caps, plus a low-latency mode
- **Customizable FPS counter** with any installed font, outline, shadow, frame-time graph and a *Sticky FPS* mode for CodJumper
- **Load any map with any mod**, usermaps included, with loading-screen previews and the mod's own game modes
- **Server browser** with favorites and recent servers that remember names, maps and modes
- **Controller support** for almost any gamepad through SDL3
- **Replacement HUD**: sharper, fully customizable ammo, minimap, crosshair, scoreboard, XP bar and more, laid out with an on-screen editor
- **Replacement console** with colors, search, history and Tab completion for every command and dvar
- **Panel themes**, from the classic olive to Midnight, Crimson or OLED black
- **Profiles, hotkeys, autoexec and a config editor**, all in the game
- **Launcher** for multiplayer, singleplayer or iw3sp_mod that follows the Windows light/dark theme

## Installation

1. Download the latest release and extract it anywhere. You need **both** items, side by side:

   ```
   Cod4QoL.exe        the launcher
   Cod4QoL\           everything else
       Cod4QoL.dll    the in-game part
       SDL3.dll       controller support
   ```

2. Run `Cod4QoL.exe`.
3. On first run, point it at your Call of Duty 4 folder (the one containing `iw3mp.exe`).

That's it. Settings, profiles and logs are kept in the `Cod4QoL\` folder, not in the game folder.

> **Requirements:** Windows 10 or 11, Call of Duty 4 patched to **1.7** (with or without CoD4X), DirectX 9 runtime.

## Usage

### Launcher

| Tab | What you can do |
|---|---|
| **Play** | Choose multiplayer, singleplayer or iw3sp_mod. Pick a mod, map and game mode (a mod's own modes, such as CodJumper's `cj`, are read from its files). See the map's loading-screen preview. Pick a profile, or start vanilla. |
| **Servers** | Browse CoD4X servers with filters and sorting. Keep favorites. See the last 10 servers you joined from any browser, with their remembered name, map, mode and players. |
| **Maps & mods** | See your usermaps and mods with sizes. Find broken downloads. Delete to the Recycle Bin. |

Join a server straight from the command line:

```
Cod4QoL.exe +connect 1.2.3.4:28960
```

### In game

Press **Insert** to open the Cod4QoL panel. For the first 5 seconds after the game starts, a hint at the top of the
screen reminds you of the key. You can turn the hint off in the panel.

Press the key under **Esc** (`~`) to open the Cod4QoL console.

## Features

### Display
- Exclusive fullscreen, **borderless fullscreen** and windowed modes
- Monitor refresh rate selection
- **Render scale 50–200%**: AMD FSR 1 or bicubic upscaling below 100%, supersampled downscaling above 100%
- Low-latency mode that keeps the CPU from running ahead of the GPU
- Panel can switch between a window and fullscreen
- **Panel themes**: Olive, Light, Midnight, Graphite, Crimson, Amber, Violet, Arctic and OLED black, with your own accent color, panel opacity and corner rounding
- **Main menu** button: leaves the server and returns to the main menu with no mod loaded, for when a server or mod leaves the game stuck

### Image
- **Sharpening** with four methods: **AMD FidelityFX CAS**, **AMD RCAS** (FSR 1's sharpener), **LumaSharpen** and **unsharp mask**. Strength for all of them, plus radius, a limit against halos, a threshold that leaves noise and grain alone, and brightness-only sharpening where the method supports them. "Show only the sharpening" helps with tuning.
- Saturation, vibrance, contrast, brightness and gamma
- **Screen effects**: color looks (warm, cold, vivid, faded, black and white, sepia, night) with a strength slider, vignette and film grain

### Graphics
- Presets from Low to Extreme, plus **Competitive** (clear visibility: no depth of field, glow, distortion, smoke clouds or shadows, with sharp textures) and **Max FPS**
- Detail sliders for LOD distance, textures, shadows and effects. Each slider says which direction looks better.
- More options: ragdolls, blood, normal maps, soft particles, dynamic lights, showing your weapon, MSAA and VSync
- Ranges come live from the engine. Cheat-protected settings are shown as locked and unlock when the server allows cheats.

### View / FOV
- Field of view 65–130. Above 80 the panel warns that some servers may consider it cheating.
- Gun position (`cg_gun_x/y/z`, cheat-protected)

### Replacement HUD
Swap the game's HUD for sharper versions you can move, resize and restyle. Each piece is switched on separately, and
switching one off brings the game's own version straight back.

- **Ammo**: three layouts, a clip bar (smooth or one segment per bullet), and low-ammo, reload and empty warnings that can pulse
- **Weapon name**: shown for a few seconds after switching, or always
- **Grenades**: frag and special counts with icons, side by side or stacked
- **Minimap**: a larger, sharper compass map anywhere on screen. Circle, square or rounded, with zoom, icon size, border, background, north-up, and icons kept at the edge. It shows exactly what the game's compass would: it disappears when the server turns the compass off, and keeps the map hidden until a UAV on servers that do the same.
- **Your own map pictures**: put `<mapname>.png` in `Cod4QoL\maps` and the minimap uses it
- **Heading strip**: a compass strip (N, NE, E…) that sizes itself to the minimap, above or below it, with optional degree numbers
- **Crosshair**: lines, lines + dot, dot, circle or T. It opens up with the game's spread, changes color over enemies, and only shows when the game shows its own (never while aiming down sights, in menus or during the pre-match countdown).
- **Hitmarker** and **damage direction** indicators that appear and fade like the game's
- **Score + timer**: your side's score against theirs (or against the leader in free-for-all) with the time left
- **Scoreboard**: a cleaner Tab scoreboard with mode, map name (the proper name, such as Winter Crash), time left and team totals, and score, kills, assists, deaths and ping for each player, with your row highlighted. Works with CoD4X's scoreboard and at the end of the round, and never shows over menus.
- **XP bar**: progress through your level, with level numbers at each end and optional XP numbers
- **Equipment**: night vision, C4, claymores, RPG and killstreak icons in a clean row, with the key each is bound to and the ammo left, highlighted while in use (night vision on, holding the RPG...)
- **One font for the whole HUD** (any installed font), or a different one per piece
- **Per piece**: position, size, opacity, colors, outline, shadow, background and fade-out speed
- **On-screen editor** with snap-to-grid, plus **Reset positions** and **Reset sizes**
- **Live preview**: while the HUD page is open, every piece you switch on is shown
- **Style presets**: Clean, Boxed, Bold, Subtle and Amber
- **HUD looks**: export and import whole HUD setups as shareable `.ini` files
- **Per-mod HUD settings** that switch automatically with the running mod
- **Keep the HUD up**: pieces stay on screen instead of fading out after a few seconds like the game's
- Hides instantly when you pause, and in killcams, while dead and (optionally) in hardcore, like the game's own HUD

**For CodJumpers** (off by default, shown in hardcore too):
- **Speedometer**: horizontal speed in units per second with a speed bar, plus your peak and best
- **Jump stats**: height and distance of your last jump and your best this map
- **Keys**: W A S D, jump and crouch lighting up as you press them, going by your binds
- **Position and angles**: X/Y/Z and yaw/pitch for lining up jumps

### Performance
- Max FPS presets including **75, 150 and 225** through a high-resolution frame limiter
- **FPS counter** options:
  - any installed font
  - outline size and shadow
  - colors
  - frame-time graph
  - **Sticky FPS**, which shows the cap (125/250/333) while you're within 5% of it, for CodJumper players

### Audio
- Music on/off and music volume, applied instantly

### Maps & mods
- Start any stock map or usermap with any mod and its game modes
- Loading-screen previews
- Switching to a different mod restarts the game straight into the map, because CoD4 only reads `fs_game` at startup

### Servers
- Server browser using the CoD4X master servers, with the game's own cached list as a fallback
- Favorites, and the 10 servers you joined most recently (from any browser, including the game's own)
- Remembers each server's name, map, mode and players. These show immediately and are greyed out until the server answers.

### Controller
- Any controller SDL3 supports (Xbox, PlayStation, Switch Pro, generic) works as mouse and keyboard
- Sensitivity, response curve, deadzone and remappable buttons
- Defaults: **RB** throws a frag (`G`), **LB** throws a special grenade (`4`)

### Game options
- Player name, mouse sensitivity, invert, acceleration and volume
- Key-bind editor

### Console
- Replaces the game's console on the key under Esc (on by default)
- Game output with colors, search and optional timestamps
- **Tab completion** for every command and dvar, showing its current value and description
- Command history that's kept between sessions
- Copy the output, or save it to a file
- Dock it to the top, bottom, left or right of the screen, or use it as a floating window you can move and resize
- Your own font, text size, opacity, background, text and accent colors
- **Separate window**: the console in its own Windows window (great on a second monitor), with colors, search, history and Tab completion
- Switch it off to get the game's console back.

### Everything else
- **Profiles**: save and load named sets of settings
- **Hotkeys**: rebind any Cod4QoL action
- **Autoexec**: console commands that run every time the game starts
- **Config editor**: edit any `.cfg` file (Cod4QoL, main, your profile, the current mod). It saves a backup and can run the file right away.

## Default hotkeys

| Key | Action |
|---|---|
| `Insert` | Open or close the Cod4QoL panel |
| `F5` | Cycle the FPS cap (125 → 250 → 333) |
| `F6` | Toggle sharpening |
| `F7` | Toggle the FPS counter |
| `F8` | Toggle music |
| `~` (key under Esc) | Open or close the Cod4QoL console |
| *unbound* | Toggle color adjustments, next profile, panel fullscreen |

Change them on the **Hotkeys** page.

## Configuration files

Everything lives in the `Cod4QoL\` folder next to the launcher:

| File | Purpose |
|---|---|
| `Cod4QoL.ini` | All settings, favorites, recent servers and remembered server details |
| `Cod4QoL.log` | Log, useful for bug reports |
| `profiles\` | Saved profiles |
| `autoexec.cfg` | Your console commands (optional) |
| `cache.ini` | Remembered game modes of your mods |
| `hud\` | Exported HUD looks |
| `maps\` | Your own minimap pictures (`<mapname>.png`) |
| `console\` | Saved console output |
| `console_history.txt` | Your console command history |

The only thing ever written into the game folder is an empty `Mods\cod4qol` folder. It is created only when you load a
custom map without choosing a mod, because CoD4 refuses to load usermaps unless some mod is active.

## Known issues and caveats

- **Anti-cheat and server rules:** Cod4QoL is client-side and doesn't change gameplay, but it does load a DLL into the game. Test offline or on a private server first, and check the rules of the servers you play on. Some servers may consider a high FOV or changed gun position to be cheating; cheat-protected settings stay locked unless the server allows them.
- **Antivirus:** the launcher may be flagged because it loads a DLL into another process. This is a false positive, and you can build from source to check.
- **CoD4X updates:** if CoD4X updates itself and restarts the game, the restarted copy won't have Cod4QoL. Start it from the launcher again.
- **Menu frame rate:** the main menu may stay around 60 FPS regardless of the cap. In-game FPS is not affected.
- **Replacement HUD and mods:** the replacement HUD is built around the stock HUD. Mods that replace the HUD with their own may show both, or hide pieces the replacement relies on. Switch off any piece that misbehaves and the game's version comes straight back, or give that mod its own HUD settings.
- **Master servers:** if the CoD4X master servers don't answer, the browser falls back to the game's own cached server list.

## FAQ

**Does this change my game files?**
No. Everything stays in the `Cod4QoL\` folder. The only exception is the empty `Mods\cod4qol` folder described above.

**Can I still play without the mod?**
Yes. Start `iw3mp.exe` directly, or use the vanilla option in the launcher.

**Why does my custom map need a mod?**
CoD4 won't load usermaps unless a mod is active. If you don't pick one, Cod4QoL uses its own empty helper mod.

**My controller isn't detected.**
Check that `SDL3.dll` is in the `Cod4QoL\` folder next to `Cod4QoL.dll`.

**Where do I report a bug?**
Open an issue and attach `Cod4QoL\Cod4QoL.log`.

## Credits and licenses

Cod4QoL uses the following open-source projects, all vendored in `third_party/`:

| Project | License |
|---|---|
| [MinHook](https://github.com/TsudaKageyu/minhook) | BSD 2-Clause |
| [Dear ImGui](https://github.com/ocornut/imgui) | MIT |
| [miniz](https://github.com/richgel999/miniz) | MIT |
| [SDL3](https://github.com/libsdl-org/SDL) | zlib |
| [AMD FidelityFX CAS](https://github.com/GPUOpen-Effects/FidelityFX-CAS) | MIT |
| [AMD FidelityFX FSR 1](https://github.com/GPUOpen-Effects/FidelityFX-FSR) | MIT |
| [Anton font](https://fonts.google.com/specimen/Anton) (logo) | SIL Open Font License |

Call of Duty is a trademark of Activision Publishing, Inc. Cod4QoL is a fan-made project and isn't affiliated with or
endorsed by Activision or the CoD4X team.
