<p align="center"><img src="assets/logo-256.png" alt="Universal Mod Multitool" width="160"></p>

# ei-multitool

**Universal Mod Multitool** (`um-multitool`) is a modding toolkit for **Evil Islands: Curse of the Lost Soul**: file converters, a gameplay database editor, a 3D viewer, a map and quest editor, and a live link to the running game. One program for Windows (XP and newer) and Linux, with a GUI and a command line.

It was made for, and is used to build, the [Universal Mod](https://github.com/Kyr4l/ei-universal-mod), and it works on the game's own files and on other mods too.

[Download](https://github.com/Kyr4l/ei-multitool/releases) | [Universal Mod](https://github.com/Kyr4l/ei-universal-mod) | [Discord](https://discord.gg/nGm2mwakQx) | [Report an issue](https://github.com/Kyr4l/ei-multitool/issues)

---

| | |
| :---: | :---: |
| ![Map Editor](docs/screenshots/map-editor.png) | ![Script node view](docs/screenshots/script-nodes.png) |
| **Map Editor**: terrain, objects, units and their logic | **Map Editor > Script**: a mission script as nodes |
| ![3D Viewer](docs/screenshots/viewer.png) | ![Database editor](docs/screenshots/db-editor.png) |
| **3D Viewer**: units dressed as in the game | **File Processing > DB**: the gameplay database, with checks |

## Contents

- [What it does](#what-it-does)
- [Get started](#get-started)
- [Command line](#command-line)
- [Build from source](#build-from-source)
- [Universal Mod and this repository](#universal-mod-and-this-repository)
- [License and credits](#license-and-credits)

## What it does

| Tab | What it is for |
| :--- | :--- |
| **File Processing** | Converts textures (`.dds` <-> `.mmp`) and configs (`.ini` <-> `.reg`), packs and unpacks `.res` / `.mq` archives, dumps `.mob` maps. Edits the gameplay database with checks and compares two of them (**DB**; its **Final Item** tab shows a weapon or armour made of each material, with game.exe's own formulas), the language packs (**Texts**), and multiplayer characters and saves (**MP / Saves**, with *Update item stats* after a database change). |
| **3D Viewer** | Browses every item and unit of the database with its model and textures. Units are dressed like in the game; skins and weapons can be tried on them; GIFs and UV maps can be exported. |
| **Map Editor** | Edits `.mob` maps and `.mpr` terrains (objects, units, logic, terrain paint and sculpt, water), quests and their scripts (as text or nodes). Checks maps the way the game does, rates their difficulty, and rebuilds the navmesh the way the game does. Details: [mapedit/README.md](mapedit/README.md). |
| **Texture Editor** | Quest maps, sprites and texture adjustments (`.mmp`, `.dds`, `.png`). |
| **UM DLL Connector** | Talks to the running game through the Universal Mod's `um.dll`: statistics, quests and scripts live, and a game console. Details: [dllconnect/README.md](dllconnect/README.md). |
| **Settings** | Where the game's files come from (**Sources**), language (English, Russian), theme, layout, keys. |

Tool windows (Comparison, Log, Find objects, Undo history...) have a **Pop out** button that moves them into a window of their own, and **Dock back** to return.

## Get started

You need Evil Islands installed (GOG or CD): the tool reads the game's `.res` archives, maps and database.

### 1. Download

Get the file for your system from [Releases](https://github.com/Kyr4l/ei-multitool/releases):

| File | System |
| :--- | :--- |
| `um-multitool.exe` | Windows, 64-bit |
| `um-multitool-xp32.exe` | Windows XP and newer, 32-bit (runs on XP x64 too) |
| `um-multitool-x86_64.AppImage` | Linux, any recent distribution (GLFW bundled): `chmod +x`, then double-click it or run it from a terminal |
| `um-multitool-x86_64.flatpak` | Linux, Flatpak: `flatpak install --user um-multitool-x86_64.flatpak`, then start it from the menu or with `flatpak run io.github.Kyr4l.UmMultitool` |
| `um-multitool` | Linux, plain binary: needs the distribution's GLFW 3 (`glfw` / `libglfw3`) |

Put the program in a folder you can write to: it keeps its settings (`um-multitool.cfg`) and log (`um-multitool.log`) beside itself. The AppImage keeps them in `~/.config/um-multitool`, the Flatpak in `~/.var/app/io.github.Kyr4l.UmMultitool/config/um-multitool`.

On Linux, `um-multitool install-desktop` adds the tool to the application menu with its icon and bash tab completion (from the AppImage it also links the `um-multitool` command into `~/.local/bin`).

### 2. Point it at the game

Start the program (a double-click opens the GUI) and open **Settings > Sources**. Add the game's files first, then a mod's (a later source overrides an earlier one):

| Source | From the game folder | From a mod (example: Universal Mod) |
| :--- | :--- | :--- |
| Figures | `res/figures.res` | the mod's `figures.res`, if it has one |
| Textures | `res/textures.res`, `res/redress.res` | the mod's texture archives |
| Texts | `res/texts.res`, `res/textslmp.res` | the mod's texts |
| Maps | `maps` | `mods/Universal-Mod/maps` |
| Database | | `databaselmp.res`, or its `.xlsx` / `.ods` spreadsheet |

The **Found** box at the bottom counts what was loaded. Sources are saved and reloaded at every start.

The Flatpak's sandbox sees your home folder; a game on another drive needs `flatpak override --user --filesystem=/path/to/drive io.github.Kyr4l.UmMultitool`.

### 3. Use it

- **Look at a unit**: 3D Viewer > Units, pick one in the list; try skins and weapons in the side panel.
- **Edit a map**: Map Editor, open a zone's `.mpr` and its `.mob` files from the list, edit, then Save. The checks run as you edit and list what the game would reject.
- **Edit the database**: File Processing > DB, open `databaselmp.res` or its spreadsheet; the Issues tab lists the problems; Save writes it back.
- **Convert files**: the other File Processing tabs take a file or a folder and an output, then **Run**.

## Command line

Every tool also runs from a terminal; without a subcommand the program opens the GUI.

```sh
um-multitool --help                                   # every subcommand; um-multitool <subcommand> --help for its options
um-multitool restool database.res                     # unpacks to ./database_res/ (a folder packs back to .res / .mq)
um-multitool ddsmmp texture.dds                       # .dds <-> .mmp (a whole folder: -d <in> -o <out>)
um-multitool inireg -d ./ini -o ./reg -m              # .ini <-> .reg
um-multitool mobdump -d maps -o mob-dump -m           # .mob maps to .yaml, their scripts to .eis
um-multitool xlsxdb databaselmp.xlsx                  # spreadsheet -> databaselmp.res (dbexport: the reverse)
um-multitool dbdiff old.xlsx new.xlsx --csv changes.csv
um-multitool map --check z12q1.mob --mpr zone12.mpr   # the Map Editor's checks, without the GUI
um-multitool gui --map zone12.mpr z12q1.mob --mode script   # open the GUI on a task
```

`um-multitool completion bash` prints the tab-completion script.

## Build from source

C++17, [Dear ImGui](https://github.com/ocornut/imgui) on [GLFW](https://www.glfw.org/) with OpenGL 2 (vendored in `vendor/`, except GLFW on Linux). Objects go to `build/<variant>/`; builds use all cores.

```sh
make linux       # um-multitool (the distribution's GLFW and OpenGL headers)
make win         # um-multitool.exe, MinGW-w64 cross-build (run vendor/build-glfw-mingw.sh once first)
make xp          # um-multitool-xp32.exe, i686 MinGW (run vendor/build-glfw-mingw-xp.sh once first)
make appimage    # um-multitool-x86_64.AppImage (build-appimage.sh fetches appimagetool once into vendor/)
make flatpak     # um-multitool-x86_64.flatpak (flatpak-builder or the org.flatpak.Builder app; manifest in flatpak/)
make all         # linux, plus win / appimage / flatpak when their tools are there
```

Packages: Debian / Ubuntu `g++ make pkg-config libglfw3-dev libgl-dev` (Windows builds: `g++-mingw-w64`, `cmake`); openSUSE `gcc-c++ make glfw-devel Mesa-libGL-devel` (Windows builds: `mingw64-cross-gcc-c++`, `mingw32-cross-gcc-c++`, `cmake`).

The unit tests in `tests/` are single files; the first lines of each give its build command (for example `g++ -std=c++17 -I. -Ium-dll tests/engine_checks_test.cpp -o /tmp/engine_checks_test`).

The version is `PROGRAM_VERSION` in [version.hpp](version.hpp). The binaries are built locally and committed. On every push to `master`, [the release workflow](.github/workflows/release.yml) checks that the Linux build compiles and that the committed binaries carry that version, then publishes them as the release of that version.

## Universal Mod and this repository

The tool lived in the Universal Mod's repository (`tools/um-multitool`) up to version 1.20.11a; this repository keeps that history. The Universal Mod now includes it as a git submodule at the same path, so its other tools (um-bot, EIStarter-UM, the mod's build script) keep building with it.

- `um-dll/` is a copy of three headers of the mod's `um.dll`: the mission script checker the Map Editor shares with the game plugin, and the borderless window's cursor mapping (tested in `tests/`). From the submodule inside a Universal Mod checkout, `make umdll-check` compares them with the mod's and `make umdll-sync` copies the mod's here.
- The file formats, the game's memory and its script engine are documented in the Universal Mod's [docs](https://github.com/Kyr4l/ei-universal-mod/tree/master/docs).

## License and credits

um-multitool is free software under the GPL-3.0-or-later ([LICENSE](LICENSE)), Copyright (C) 2026 Kyr4l. Its source files say so in their first lines (`SPDX-License-Identifier: GPL-3.0-or-later`).

Not covered by that license, and kept under their owners' terms:

- the logos, icons and splash screen (`assets/` and the `icon_data.hpp` made from them), renders of the game's own models and textures, and the screenshots in `docs/screenshots`; the game's files belong to its rights holders (Nival Interactive);
- the two alert sounds (`sfx/`);
- the EI ATD command descriptions in `mapedit/atd_script_functions.hpp`, from the EI ATD modder's `scripts.htm`;
- the bundled libraries, which keep their own licenses: [Dear ImGui](https://github.com/ocornut/imgui) (Omar Cornut, MIT, `vendor/imgui/LICENSE.txt`), [GLFW](https://www.glfw.org/) (Marcus Geelnard, Camilla Löwy, zlib/libpng; built into the Windows executables, bundled in the AppImage and the Flatpak), [miniaudio](https://miniaud.io) (David Reid, public domain / MIT-0) and [stb_image](https://github.com/nothings/stb) (Sean Barrett, public domain).

The readers, writers and editors were written with the Evil Islands community's sources and tools at hand, and compared against them byte by byte: konstvest's [ei_maper](https://github.com/konstvest/ei_maper) and [ei_figer](https://github.com/konstvest/ei_figer) (GPL-3.0), Demoth's eipacker, MobExplorer and `eisc_con`, VeryGoodGirl's EN_VGG_EDITOR, aspadm's [EI-HD-tiles](https://github.com/aspadm/EI-HD-tiles), DBEditor, ZoneView and MMPStudio. Full credits: the Universal Mod's [CREDITS.md](https://github.com/Kyr4l/ei-universal-mod/blob/master/CREDITS.md).

Much of this tool was written with AI help; the code is reviewed, tested and maintained by humans.
