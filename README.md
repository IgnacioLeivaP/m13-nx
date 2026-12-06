# mtg13-nx — Magic: The Gathering – Duels of the Planeswalkers 2013 for the Nintendo Switch

<!-- magic-series:start -->
## Other Magic / Duels ports for Nintendo Switch

These projects port the Xbox 360 games to Nintendo Switch. Each year needs its own
game files and installation steps. Check the requirements in the linked guide before starting.

| Game | Required original version | Project and installation guide |
|---|---|---|
| Duels of the Planeswalkers (2009) | Xbox 360 + required PC data | [m09-nx](https://github.com/IgnacioLeivaP/m09-nx#start-here) |
| Magic 2012 | Xbox 360 | [m12-nx](https://github.com/IgnacioLeivaP/m12-nx#start-here) |
| Magic 2013 | Xbox 360 | [m13-nx](https://github.com/IgnacioLeivaP/m13-nx#start-here) |
| Magic 2015 | Xbox 360 | [m15-nx](https://github.com/IgnacioLeivaP/m15-nx#start-here) |
<!-- magic-series:end -->

A **static recompilation** of the Xbox 360 XBLA game *Magic: The Gathering – Duels of the Planeswalkers 2013*
(title `58411213`) to the Nintendo Switch, built with [ReXGlue](https://github.com/rexglue/rexglue-sdk): the game's
PowerPC code is translated to C++ ahead of time and compiled into a native Nintendo Switch program (`.nro`). No
emulator is involved and the console does not run any Xbox code.

**This repository does not contain the game.** Not a single byte of its data, art, audio, video, menu scripts or
translated code is included. You supply your own legally purchased copy; the installer turns it into the folder that
goes on the console's SD card, on your own machine.

---

## Start here

In short: install the programs once, put your game files in `input`, double-click
`build.bat`, copy the result to the SD card.

### 1. Install the programs (only once)

Open **PowerShell** and run these lines one by one (or install the same programs by hand):

```powershell
winget install Python.Python.3.12
```

```powershell
winget install Git.Git
```

```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Llvm.Clang --includeRecommended"
```

(The Visual Studio Build Tools bring the C++ libraries, CMake, Ninja and clang the build uses.)

Then install **devkitPro** with its [graphical installer](https://github.com/devkitPro/installer/releases)
(the `devkitProUpdater` `.exe`): keep the default folder `C:\devkitPro` and tick
**Switch Development**.

Restart the PC after installing everything. You do not need to install anything else:
`build.bat` installs the Python packages it needs and downloads the build dependencies
by itself (about 1.5 GB, only the first time).

### 2. Download this project

Click **Code → Download ZIP** at the top of this page and extract it to a **short folder
without special letters**, for example `C:\m13-nx` (long paths such as the Downloads
folder can break the compiler; `build.bat` tells you if the path is too long).

### 3. Put your game files in `input`

Copy into the `input` folder, **as they are** (whole folders are fine):

| What | File | Needed |
|---|---|---|
| The game (XBLA) | the package in `58411213\000D0000\`, about 1.3 GB | yes |
| Title Update #1 | `TU_1C424GJ_0000004000000.0000000000081`, about 4 MB | yes |
| DLC (expansion, deck packs, unlocks) | the packages in `58411213\00000002\` | no |
| Your icon for the Homebrew Menu | `icon.png` or `icon.jpg`, any size | no |

Compressed files (`.zip`, `.7z`) must be extracted first. Every file is checked by its
SHA-256; modified copies are rejected. The exact hashes are in
[install/games/mtg13.json](install/games/mtg13.json).

### 4. Optional: name and icon

Open `settings.ini` with Notepad to change the name shown in the Homebrew Menu (the author is always Nispero),
or the path of the icon. The icon is cropped to a square and resized for you. You can
change them later and run `build.bat` again: only the NRO is rebuilt, in a few minutes.

### 5. Double-click `build.bat`

It checks the programs (and tells you how to install any that is missing), checks your
files, downloads the dependencies the first time and builds everything. The first build
takes a long time (one to several hours, depending on the PC); leave the window open.

If it stops with an error, read the message, fix it and double-click `build.bat` again:
the steps that already finished are not repeated. Everything is also written to
`output\build.log` (attach it if you ask for help).

### 6. Copy to the SD card and play

When it says **READY**, copy the `output\switch` folder to the root of the SD card (so the
game ends up in `sdmc:/switch/mtg13-nx/`). When updating, copy over the old files and do not
delete the folder on the SD card: your saves and settings live in it.

Start the game with **title takeover**: hold **R** while you open any installed game, then
pick Magic 2013 in the Homebrew Menu. From the Album it does not get enough memory.

Advanced: `build.bat --check` only checks the programs and files; `--help` lists the other
options. Technical details of every step: [docs/BUILD.md](docs/BUILD.md);
what was tested: [docs/VALIDATION.md](docs/VALIDATION.md).

## What works

- The base game: campaign, single duels, the deck manager and the `Deck_*.WAD` decks of your copy.
- The Title Update: its data WADs are mounted on `update:` (this port carries an SDK fix for that) and the extra cards
  and fixes they contain are the game's own.
- The DLC packages, once they are in `dlc/` (five packs, installed from `dlc/` next to the NRO).
- Languages: the nine the game ships (English, Spanish, French, German, Italian, Japanese, Portuguese, Korean, Russian).
- Button icons: Xbox 360, PlayStation and Nintendo Switch. The installer builds the PlayStation and Switch variants from
  your own textures; the SDK redirects `Update_Data_Core.wad` to the style `update_wad_variant` selects, so all three
  live side by side.
- Settings menu with three rows the original never had: **Language**, **Button icons** and a read-only **DLC** line that
  lists the packs the port found.
- Renders with Renut's Direct3D-level renderer on deko3d, docked and handheld, touch screen as the game's own input.

## Known limitations

Taken from the port's own notes (not everything here could be tested before publishing):

- **Videos are skipped** (the intro and the studio logos); the game goes straight to the menu.
- The main menu keeps the local game, the campaign, the deck manager and the settings; leaderboards, online play,
  achievements and the store are hidden, because there is nothing behind them on a Switch.
- The DLC row reports the packs it found, not what the game actually loaded ("sin verificar").
- Changing the button-icon style takes effect on the next start and the game does not say so.
- Not confirmed on hardware when this repository was prepared: the Switch button icons on screen, a full duel, the DLC
  decks/campaign, the promo of the first start and the "Additional content" entry. Treat those as untested.
- The port's own extra options (frame rate, logging, renderer) are set in `mtg13.toml`, not in a menu.

## What is not in this repository

- `app/thirdparty/` — `plume`, `uam`, `imgui` and `reblue-XenosRecomp`: downloaded automatically from the pinned renut-nx revision.
- The **large** third-party libraries of the SDK (`sdk/thirdparty/`): each one has a public repository and its own
  license, so they are fetched instead of copied — `tools/fetch_thirdparty.py`. The SDK's own source, its CMake and
  the small dependencies **are** here.
- Any result of running the build: the generated C++ of your game, the asset pack, the shaders, the `.nro`, the button
  icon variants, the patched Lua and the NRO icon.

`docs/BUILD.md` explains what each one is and how to obtain it. Everything else the build needs is here: the port's
own code (`app/`), its configuration (`app/*.toml`), the CMake glue, the toolchain file and the tools.

## Layout

```
app/                the port's own code (C++), its CMake glue and configuration
install/            install.py, lua13.py (the menus), thirdparty_overlay/ and games/mtg13.json
sdk/                the ReXGlue fork this port uses (source and CMake; its big libraries are fetched)
tools/              dependency fetcher, STFS extraction, shaders, icons, asset pack and publication checks
input/              put the original Xbox packages and optional icon here
build.bat           Windows launcher
settings.ini        Homebrew Menu name and icon
docs/BUILD.md       how the pieces fit, step by step
THIRD_PARTY.md      every dependency, its origin and its license
LICENSE               the license of this repository: GNU GPL v3 or later
```

## Credits

This port stands on other people's work: the ReXGlue SDK (Tom Clay, and the Xenia project it derives from), the
Horizon/Switch layer by StevenSND, reNut by masterspike52 and plume by renderbag (the renderer), XenosRecomp by
hedge-dev, uam and deko3d by fincs (devkitPro), and the earlier Magic ports of this saga that share their tools.
See [THIRD_PARTY.md](THIRD_PARTY.md) for the complete list and the licenses.

## Legal notice

This is a **fan project**, made for preservation and personal use on hardware the author owns. It is not affiliated
with, endorsed by or supported by Wizards of the Coast, Hasbro, Stainless Games, Microsoft, Xbox Game Studios or
Nintendo. *Magic: The Gathering* and *Duels of the Planeswalkers* are trademarks of Wizards of the Coast;
*Nintendo Switch* is a trademark of Nintendo; *Xbox 360* is a trademark of Microsoft.

No game data is distributed: you must own the game. Do not redistribute the folder the installer produces, nor any
output of these tools that contains the game's data.

