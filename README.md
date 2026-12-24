<h1 align="center">Cod4QoL</h1>

<p align="center">
  <b>Quality-of-life client mod for Call of Duty 4: Modern Warfare</b><br>
  Retail 1.7 · CoD4X compatible · Separate launcher, so vanilla stays vanilla
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.8-6aa84f">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-0078d6">
  <img alt="Architecture" src="https://img.shields.io/badge/arch-x86%20(32--bit)-555">
  <img alt="Game" src="https://img.shields.io/badge/CoD4-1.7%20%2B%20CoD4X-2d2d2d">
</p>

<p align="center">
  <a href="https://github.com/Cod4QoL/Cod4QoL/releases/latest"><b>Download Latest Version</b></a>
</p>

---

Cod4QoL adds modern display, image, performance and convenience options to Call of Duty 4. It runs as a separate
launcher (`Cod4QoL.exe`) that starts the game and loads an in-game panel. **Nothing is installed into your game
folder.** Starting `iw3mp.exe` the usual way gives you the plain, untouched game.

<p align="center">
  <img alt="Cod4QoL in game with the replacement HUD: minimap, crosshair, score, equipment, XP bar and ammo" src="mainscreenshot.png" width="900">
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
- **Customizable FPS counter** with any installed font, your own PNG background, outline, shadow, frame-time graph and a *Sticky FPS* mode for CodJumper
- **Load any map with any mod**, usermaps included, with loading-screen previews and the mod's own game modes
- **Play with bots** that find their way around any map, custom ones included, fight, work as a team and play the objective
- **Run your own server** in its own window, with a map rotation, bots that fill empty places, and kick and ban. Or host right from your game with an invite code
- **Server browser** with favorites and recent servers that remember names, maps and modes
- **Controller support** for almost any gamepad through SDL3, with console-style menus and matching button prompts
- **Replacement HUD**: sharper, fully customizable ammo, minimap, crosshair, kill feed, scoreboard, killcam, XP bar and more, laid out with an on-screen editor
- **Replacement console** with colors, search, history and Tab completion for every command and dvar, plus a searchable **chat log**
- **CodJumper tools**: speedometer, jump stats, key display, a clock with splits, a loads counter and a CGaz strafe helper
- **Panel themes**, from the classic olive to Midnight, Crimson or OLED black
- **Profiles, hotkeys, autoexec and a config editor**, all in the game
- **Launcher** for multiplayer, singleplayer or iw3sp_mod that follows the Windows light/dark theme

## Installation

1. [Download the latest release](https://github.com/Cod4QoL/Cod4QoL/releases/latest) and extract it anywhere. You need **both** items, side by side:

   ```
   Cod4QoL.exe        the launcher
   Cod4QoL\           everything else
       Cod4QoL.dll    the in-game part
       SDL3.dll       controller support
   ```

2. Run `Cod4QoL.exe`.
3. On first run, point it at your Call of Duty 4 folder (the one containing `iw3mp.exe`).

That's it. Settings, profiles and logs are kept in the `Cod4QoL\` folder, not in the game folder.

**Updating:** click **Check for Updates** in the launcher to open this page, download the latest release and extract it over
your current installation. Your settings and profiles are kept.

> **Requirements:** Windows 10 or 11, Call of Duty 4 patched to **1.7** (with or without CoD4X), DirectX 9 runtime.

## Usage

### Launcher

| Tab | What you can do |
|---|---|
| **Play** | Choose multiplayer, singleplayer or iw3sp_mod. Pick a mod, map and game mode (a mod's own modes, such as CodJumper's `cj`, are read from its files). See the map's loading-screen preview, or start vanilla. |
| **Bots** | Start a local match with bots. Pick the mod, map, mode, difficulty, teams and match options. |
| **Host** | Run a server of your own, without the game open: maps, modes, rules, bots and password, saved as setups. |
| **Servers** | Browse CoD4X servers with filters and sorting. Keep favorites. See the last 10 servers you joined from any browser, with their remembered name, map, mode and players. |
| **Maps & mods** | See your usermaps and mods with sizes. Find broken downloads. Delete to the Recycle Bin. |

It works with a controller too: LB/RB (L1/R1) change the tab, the triggers switch between the server lists, and a keyboard comes up for text boxes.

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
- Maximize / restore button next to the panel's X (or double-click the title bar)
- **Mouse cursors**: arrow, pointer, dot, circle, cross or your own PNG (`Cod4QoL\cursors`) in the game's menus and the panel, in any size and color
- **Panel themes**: Olive, Light, Midnight, Graphite, Crimson, Amber, Violet, Arctic and OLED black, with your own accent color, panel opacity and corner rounding
- **Main menu** button: leaves the server and returns to the main menu with no mod loaded, for when a server or mod leaves the game stuck
- **Servers** and **Maps & mods** right under it

### Image
- **Sharpening** with four methods: **AMD FidelityFX CAS**, **AMD RCAS** (FSR 1's sharpener), **LumaSharpen** and **unsharp mask**. Strength for all of them, plus radius, a limit against halos, a threshold that leaves noise and grain alone, and brightness-only sharpening where the method supports them. "Show only the sharpening" helps with tuning.
- Saturation, vibrance, contrast, brightness and gamma
- **Screen effects**: color looks (warm, cold, vivid, faded, black and white, sepia, night) with a strength slider, vignette and film grain

### Graphics
- Presets from Low to Extreme, plus **Competitive** (clear visibility: no depth of field, glow, distortion, smoke clouds or shadows, with sharp textures), **Smooth** (for maps that lag) and **Max FPS**
- Detail sliders for LOD distance, textures, shadows and effects. Each slider says which direction looks better.
- More options: ragdolls, blood, normal maps, soft particles, dynamic lights, showing your weapon, MSAA and VSync
- Settings for one map only, for the maps that need them
- Warns about settings that cost a lot of FPS on detailed maps, and fixes them with a click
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
- **Minimap**: a larger, sharper compass map anywhere on screen. Circle, square or rounded, with zoom, icon size, border, background, north-up, and icons kept at the edge. **Sharp icons**: crisp drawn arrows for you and your team and dots for enemies. Optionally, a key (M) enlarges it in the middle of the screen: hold it, or tap to keep it up. It shows exactly what the game's compass would: it disappears when the server turns the compass off, and keeps the map hidden until a UAV on servers that do the same.
- **Your own map pictures**: put `<mapname>.png` in `Cod4QoL\maps` and the minimap uses it
- **Your own icon pictures**: put `<icon name>.png` in `Cod4QoL\icons` to replace any compass icon (the minimap settings list the names)
- **Heading strip**: a compass strip (N, NE, E…) that sizes itself to the minimap, above or below it, with optional degree numbers
- **Crosshair**: lines, lines + dot, dot, circle, T, or **your own PNG** (`Cod4QoL\crosshairs`). It opens up with the game's spread, changes color over enemies, and only shows when the game shows its own (never while aiming down sights, in menus or during the pre-match countdown).
- **Hitmarker** and **damage direction** indicators that appear and fade like the game's
- **Score + timer**: your side's score against theirs (or against the leader in free-for-all) with the time left
- **Scoreboard**: a cleaner Tab scoreboard with mode, map name (the proper name, such as Winter Crash), time left and team totals, and score, kills, assists, deaths and ping for each player, with your row highlighted. Works with CoD4X's scoreboard and at the end of the round, and never shows over menus. Long player lists scroll with the mouse wheel or the right stick.
- **XP bar**: progress through your level, with level numbers at each end and optional XP numbers
- **Killcam**: laid out like the game's, with who killed you and the weapon added. The red bars' height, color and opacity are up to you, or use a compact panel or thin bars instead. **Preview the killcam** shows it while you set it up.
- **Players Online**: how many people are on the servers right now (bots not counted), on the main multiplayer screen only
- **Controller buttons**: Xbox, PlayStation or Switch buttons instead of keys, following what you're playing with, or always the ones you pick
- **Kill feed**: who killed who with the weapon's icon, newest at the bottom, teammates and enemies in their own colors and your kills outlined. Lines, how long they stay and the icon size are up to you.
- **Equipment**: night vision, C4, claymores, RPG and killstreak icons in a clean row, with the key each is bound to and the ammo left, highlighted while in use (night vision on, holding the RPG...)
- **One font for the whole HUD** (any installed font), or a different one per piece
- **Per piece**: position, size, opacity, colors, outline, shadow, background and fade-out speed
- **On-screen editor** with snap-to-grid, plus **Reset positions** and **Reset sizes**
- **Live preview**: while the HUD page is open, every piece you switch on is shown
- **Style presets**: Clean, Boxed, Bold, Subtle and Amber
- **HUD looks**: export and import whole HUD setups as shareable `.ini` files
- **Per-mod HUD settings** that switch automatically with the running mod
- **Keep the HUD up**: pieces stay on screen instead of fading out after a few seconds like the game's
- Hides instantly when you pause, during killcams (apart from the killcam piece), while dead and (optionally) in hardcore, like the game's own HUD

**For CodJumpers** (off by default, shown in hardcore too):
- **Speedometer**: horizontal speed in units per second with a speed bar, plus your peak and best
- **Jump stats**: height and distance of your last jump and your best this map
- **Keys**: W A S D, jump and crouch (and optionally fire and aim) lighting up as you press them, going by your binds. Letters, arrows or the keys you've actually bound, with your own key size, gap, corners, border, colors and released-key opacity; crouch lights up while you're crouched or prone
- **Position and angles**: X/Y/Z and yaw/pitch for lining up jumps
- **Clock**: start / pause, split and reset from hotkeys (or start by itself when you move). Splits show how far ahead or behind you are against your best run on the map, which is kept between sessions.
- **Loads**: how many times you've loaded your position on the map. Uses the mod's own count when it shows one (and hides theirs), otherwise counts loads itself
- **Strafe helper (CGaz)**: a bar lined up with your view showing where to aim to gain speed fastest, for the keys you're holding and your FPS

### Performance
- Max FPS presets including **75, 150 and 225** through a high-resolution frame limiter
- **FPS counter** options:
  - any installed font
  - outline size and shadow
  - colors
  - frame-time graph
  - your own PNG picture as the background (`Cod4QoL\backgrounds`), with opacity and padding
  - **Sticky FPS**, which shows your `com_maxfps` (125/250/333...) while you're running at it, and switches straight to the new cap when you change it, for CodJumper players

### Audio
- Music on/off and music volume, applied instantly
- **Volume per sound channel**: weapons, effects and world, voices, announcer and menu sounds, plus every single channel the game has. Shellshock and holding your breath still work on top.

### Maps & mods
- Start any stock map or usermap with any mod and its game modes
- Loading-screen previews
- Tells you when a custom map needs a certain mod, and picks it with a click
- Tells you when a mod can't run a map on your PC because it's only the copy servers hand out to players
- More room for big mods, which could run into the game's limit of 1000 models while a map loads (needs CoD4X)
- Switching to a different mod restarts the game straight into the map, because CoD4 only reads `fs_game` at startup

### Servers
- Server browser using the CoD4X master servers, with the game's own cached list as a fallback
- Favorites, and the 10 servers you joined most recently (from any browser, including the game's own)
- Remembers each server's name, map, mode and players. These show immediately and are greyed out until the server answers.

### Controller
- Any controller SDL3 supports (Xbox, PlayStation, Switch Pro, generic) works as mouse and keyboard
- Or, as a second method, as an **Xbox controller (XInput)**: in multiplayer the sticks go straight into the game, so you turn without the mouse. In singleplayer, mods that support controllers see any controller as an Xbox one
- Sensitivity, response curve, deadzone and remappable buttons
- Hold reload to use, like on consoles: pick up weapons, plant, defuse and skip killcams. Double-tap it to set off C4
- Tap the crouch button to crouch, hold it to go prone
- Press the scoreboard button to open the scoreboard, press it again to close it
- Keeps working while another window is in front, for example on a second screen (multiplayer)
- **Console-style menus**: jump from option to option with the d-pad or stick, with the select and back buttons shown next to them, and through lists of servers and maps row by row. If you'd rather point, the right stick and touchpad can work as a mouse there, in every menu or only the server list. Works in the game's menus and the Cod4QoL panel, which any button you pick can open
- The game's own messages show your controller's buttons instead of keys
- PS4 and PS5 touchpads can work as a mouse, in menus or everywhere: press to click, two fingers to right-click or scroll
- Buttons follow the game's controls, whatever keys you use, and a check shows what isn't on your controller yet
- Rumble when you shoot, get hit or are near an explosion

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

### Chat log
- Every chat line from the servers you play on, with the time and server, on its own panel page (a hotkey opens it)
- Search, team-chat filter, copy, and a daily file in `Cod4QoL\chat`

### Everything else
- **Profiles**: save and load named sets of settings: display, image, screen effects, graphics, HUD, FPS, audio, controller, hotkeys, panel, console and more
- **Unsaved changes warning**: when your settings differ from the profile you're using, the panel shows it with **Save** and **Discard** buttons, and loading another profile asks first
- **Friends**: add friends straight from the list of players on your server (Servers > Players here), or from a server's player list before you join. See where they're playing, and get told when they come online.
- **Play with friends**: host in your game or start a server in its own window (maps, mod, modes, password, up to 64 players). It opens your router's port (UPnP), lists the internet, LAN and VPN addresses friends can use, and makes a short invite code. Friends paste the code to join.
- **Your own server**: runs next to your game and stays up when you leave. Its window shows who's playing and has messages, kick, ban, map changes, a console and invites. It can sit in the tray, start again after a crash and start with Windows.
- **Extras** for your server, your game with friends or a match with bots: killcams, killstreak rewards, fall damage, headshots only, bottomless magazines, health, healing, player speed, jump height, gravity, sprint time, respawn delay and friendly fire
- **Bots with friends**: bots fill the empty places in anything you host and make way as people join
- **Public servers**: put the game you're hosting on the public server list (or type `host_public 1` in the console while hosting). Everybody can see a listed server's address, so the page explains how to keep your home one private
- **Play with bots**: a local match with up to 63 bots, on stock or custom maps. More than 23 can make the game lag, and get too crowded on small maps. No mod needed, but you can pick one
  - They find their way around any map, react to what they see and hear, work with their team, throw grenades, use killstreaks and play the objective, bombs included
  - Four difficulties (Recruit, Regular, Hardened, Veteran), or fine-tune skill, mixed skill, movement, aggression and how well they do at long range
  - Normal, Hardcore or Old School rules, team sizes, weapon limits, a respawn wait, no time or score limit, cheats, and target practice
  - Change anything during the match in the panel or the console (`bot_difficulty`, `bot_count`, `bot_weapons`...)
  - Names come from `Cod4QoL\bots.txt`. XP and stats aren't saved
- **Classes**: save your create-a-class setups (per mod) and put them back in any custom slot, or copy your normal classes into the Cod4QoL mod that custom maps run in
- **Unlock everything** in the Cod4QoL mod that custom maps run in: every rank, weapon, attachment, camo, perk and challenge. Switch it off to get your own progress back. The normal game and other mods aren't touched
- **Playtime**: this session and in total, in the panel and the launcher
- **Per-mod settings**: pick a profile for each mod (and one for no mod) and it loads by itself whenever that mod is running. The game starts with the last settings you used, or your no-mod profile if you set one
- **Update check**: the launcher tells you when a newer release is on GitHub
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
| `M` | Enlarge the minimap, when that option is on |
| *unbound* | Toggle color adjustments, next profile, panel fullscreen, CJ clock start / pause, split and reset, open the chat log |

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
| `backgrounds\` | Pictures for the FPS counter background |
| `crosshairs\` | PNG crosshairs |
| `cursors\` | PNG mouse cursors |
| `icons\` | Your own compass icons (`<icon name>.png`) |
| `chat\` | Chat logs, one file per day |
| `bots.txt` | Names for bots, one per line |
| `servers.ini` | The servers you host. Passwords are in it, so don't share it |
| `bans.txt` | Addresses banned from the servers you host |
| `classes.ini` | Your saved create-a-class setups |
| `unlock_backup_<profile>.bin` | Your own progress while **Unlock everything** is on. Don't delete it |
| `nav\` | Maps the bots have learned (safe to delete) |
| `maps\` | Your own minimap pictures (`<mapname>.png`) |
| `console\` | Saved console output |
| `console_history.txt` | Your console command history |

The only thing ever written into the game folder is an empty `Mods\cod4qol` folder. It is created only when you load a
custom map without choosing a mod, because CoD4 refuses to load usermaps unless some mod is active.

## Known issues and caveats

- **Anti-cheat and server rules:** Cod4QoL is client-side and doesn't change gameplay, but it does load a DLL into the game. Test offline or on a private server first, and check the rules of the servers you play on. Some servers may consider a high FOV or changed gun position to be cheating; cheat-protected settings stay locked unless the server allows them.
- **CoD4X updates:** if CoD4X updates itself and restarts the game, the restarted copy won't have Cod4QoL. Start it from the launcher again.
- **Menu frame rate:** menus are left to the game and may stay around 60 FPS regardless of the cap. In-game FPS is not affected.
- **Replacement HUD and mods:** the replacement HUD is built around the stock HUD. Mods that replace the HUD with their own may show both, or hide pieces the replacement relies on. Switch off any piece that misbehaves and the game's version comes straight back, or give that mod its own HUD settings.
- **Bots and mods:** bots work in mods that keep the game's own teams and classes. Mods that replace those, or that bring their own bots, may not get along with them.
- **Your own server:** it runs on your PC, so it's up only while the PC is. If CoD4X asks about an update when the server starts, answer that first.
- **Public server list:** this is the game's original list. CoD4X's own list only takes its dedicated servers. Your port has to be reachable from the internet, and it can take a few minutes to show up.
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
