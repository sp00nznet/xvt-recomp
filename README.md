# Star Wars: X-Wing vs TIE Fighter — Static Recompilation

Static recompilation of **Star Wars: X-Wing vs TIE Fighter** (Totally Games /
LucasArts, 1997; version 1.10, the Windows 95 game as sold on Steam) and its
expansion **Balance of Power** (2.0) to native 32-bit Windows programs, with
the remaster of the [X-Wing](https://github.com/sp00nznet/xwing-recomp) and
[TIE Fighter](https://github.com/sp00nznet/tiefighter-recomp) recomps, which
this is a fork of, and the host's own DirectPlay for multiplayer between
machines.

Built on the [pcrecomp](https://github.com/sp00nznet/pcrecomp) toolchain: its
`disasm32` catalogs the executables, its lifter turns the game's x86 code into
C, and the hosts run on its `native32` runtime. It follows the house style
shared by the recomps built on it.

![Flying Gunnery Training in the remaster: Direct3D 11 at the window's resolution](docs/screenshots/hero.gif)

## What the remaster adds

Carried over from X-Wing and TIE Fighter, in both hosts. The settings menu is
F10 (or right-click beside the picture), kept in `build\xvt.ini`:

| What | How |
|---|---|
| **Its own window** | Direct3D 11, resizable; F11 or Alt+Enter for borderless fullscreen. With no GPU (a VM, RDP) it falls back to WARP. |
| **Scaling** (F12) | sharp-bilinear (default), smooth, CRT, nearest or integer scaling for the 640x480 art (menus, movies, the cockpit). |
| **High-resolution 3D** | the game's 3D hardware mode, switched on at start, drawn at the window's resolution with MSAA. `--software-3d` gives the original renderer. |
| **HD textures** | `mods\textures\<hash>.png` replaces a texture the game uploads; `--dump-textures` writes the originals to `mods\dump\`. |
| **Mod files** | a file under `mods\files\` replaces the game's file at the same path, without changing the game's copy. |
| **Flying without a joystick** | an Xbox pad, the mouse in flight, or the arrow keys. A real joystick is used when one is plugged in. |

Checked in both games with scripted runs: high-resolution 3D, CRT scaling,
HD texture replacement and dumping, mod files, the virtual stick, and sound
effects through DirectSound. The CD music was checked through the Steam
edition's `WIN32.dll`; the host now plays it itself (see the table under
Status). A real Xbox pad and mouse flying use the same code as X-Wing but have
not been tried in XvT.

## Getting Started

You need **your own copy** of the Steam edition of *Star Wars: X-Wing vs TIE
Fighter*: the folder `STAR WARS X-Wing vs TIE Fighter`, with Balance of Power
in its `BalanceOfPower` folder. Nothing from the game is in this repository or
downloaded for you; everything is built on your machine from your copy.

### The installer (easiest)

1. Download `XvT-Recomp-Installer-windows-x64.exe`: from the
   [releases](https://github.com/sp00nznet/xvt-recomp/releases) once there is one, until then from the newest run
   of the [installer workflow](https://github.com/sp00nznet/xvt-recomp/actions/workflows/installer.yml) (signed
   in to GitHub, under **Artifacts**).
2. Open it. It finds your game in Steam, or you point it at the folder.
3. Press **Build my recomp**, and when it's done, **Play**.

The first build takes about an hour and leaves about 1.6 GB: 67 minutes on a
clean Windows VM with 8 threads, which includes installing what it needs
(Python, and Visual Studio's Build Tools, about 3 GB more; Windows asks for
permission once). The installer isn't signed yet: SmartScreen asks first
(**More info**, then **Run anyway**).

### The setup script

1. Download this repository (the green **Code** button, then **Download ZIP**)
   and unzip it somewhere with 2 GB free.
2. Double-click **`Setup.cmd`**.
3. Play with `X-Wing vs TIE Fighter (recomp)` or `Balance of Power (recomp)` in that folder.

The script asks before installing anything, finds the game in Steam
(`Setup.cmd -GameDir <folder>` names it; `-Yes` answers yes to everything),
copies it into `game\`, removes the SteamStub DRM from your copy, catalogs, lifts and builds both games,
and makes the shortcut. A rerun skips finished steps; if it stops, it says why
in one sentence, and the details are in `setup.log`.

### Step by step

You need:

- Visual Studio 2022 (any edition, or the Build Tools) with the C++ x86 tools;
  CMake and Ninja come with them;
- Python 3.10 or later with `pefile`, `capstone` and `cryptography`
  (`py -3 -m pip install pefile capstone cryptography`);
- [pcrecomp](https://github.com/sp00nznet/pcrecomp), cloned beside this
  folder (`..\pcrecomp`).

1. Copy the Steam folder `STAR WARS X-Wing vs TIE Fighter` into `game/`.
2. Remove the SteamStub DRM from both executables with pcrecomp's
   `steamstub.py`, which decrypts the code with the key the stub carries
   (statically: nothing is run):
   ```
   mkdir work
   py -3 ..\pcrecomp\tools\drm\steamstub.py game\Z_XVT__.EXE work\xvt.exe
   py -3 ..\pcrecomp\tools\drm\steamstub.py game\BalanceOfPower\Z_XVT__.EXE work\bop.exe
   ```
   The first prints:
   ```
   SteamStub 3.x (signature 0xC0DEC0DE): app 361690, header 0x00880220
     .text 0x00401000+0x11E800 decrypted (AES-256-CBC); OEP 0x00503990
   wrote work\xvt.exe
   ```
   and the second the same for Balance of Power (`header 0x00BDC220`,
   `.text 0x00401000+0x116400`, `OEP 0x00508B60`).
3. Catalog and lift them:
   ```
   py -3 ..\pcrecomp\tools\disasm\disasm32.py work\xvt.exe -o work\functions.json
   py -3 run_lift.py --all
   py -3 ..\pcrecomp\tools\disasm\disasm32.py work\bop.exe -o work\bop_functions.json
   py -3 run_lift.py --all --bop
   ```
   Balance of Power is optional: without `src\recomp\gen_bop` only
   `xvtrecomp.exe` is built.
4. Build: `build.cmd` (Visual Studio 2022, x86 tools).
5. Run: `build\xvtrecomp.exe --run`, or `build\boprecomp.exe --run` for
   Balance of Power.

Usual trip-ups: `py` is the Python launcher; if only `python` answers, use
that. The Microsoft Store's `python` alias opens the Store instead of running
Python (turn it off in Settings, Apps, Advanced app settings, App execution
aliases). A new install changes PATH only in a new window.

### Multiplayer

One machine hosts, the other joins by IP address (the Config screen, or
`ipaddress` in `Config.cfg`); both meet in the lobby, pick craft, and fly the
same Melee. Balance of Power works the same way, through its v2.0 lobby. The
host machine needs TCP port 47700 open, for the host's own DirectPlay (see
the table under Status).

### Test switches

As in X-Wing: `--keys` scripts keys, clicks (`click:X:Y`, game pixels), the
virtual joystick (`N:stick:X:Y`, `N:fire`), `on:NAME` waits for the game to
open a file, and `N:shot=file.png` takes a screenshot of the game's own frame.
`press:X:Y` and `release:X:Y` make a drag. `--watchdog S` ends a run after S
seconds; test runs are muted unless `--sound`.
[docs/flight_script.txt](docs/flight_script.txt) is the script from the pilot
roster to Gunnery Training, and works in both hosts.

## Status

**No release yet, alpha.** Both games fly, in single player and in
multiplayer between machines, and both draw the game's 3D hardware mode with
Direct3D 11 at the window's resolution. Not checked yet: a whole campaign, a
player leaving mid-match.

| | X-Wing vs TIE Fighter (`xvtrecomp.exe`) | Balance of Power (`boprecomp.exe`) |
|---|---|---|
| Version recompiled | 1.10, the Steam edition | 2.0, its own build of the game, in its own folder |
| Lift | 6,250 functions, 0 errors | 4,993 functions, 0 errors, lifted separately |
| Front end | the intro movie, the credits, pilot roster, Fly Solo, Training Exercises, briefing, craft selection | the v2.0 front end and its Smacker movies |
| Single player | Training mission 1 (Gunnery Training) in the Z-95 Headhunter's cockpit; Training, Melee, Tournament, Combat Engagements and Battles each reach flight; a solo Melee played to its debrief | the same training mission; Campaigns plays the opening crawl of Spreading the Rebellion and flies its first mission (played for 12 minutes) |
| Multiplayer | two machines meet in the lobby and fly a Melee to its debrief; three players (three VMs) have flown a team Melee | host, join and a Melee between two machines |

Multiplayer was tested between Windows VMs on the LAN. [ROADMAP.md](ROADMAP.md)
has what comes next.

### How it differs from the original

Everything in [TIE Fighter's table](https://github.com/sp00nznet/tiefighter-recomp#how-it-differs-from-the-original), and:

| What | Why |
|---|---|
| Writes to the front buffer of a flip chain are presented | the movie player and front end draw there, which a real card shows at once |
| The 3D hardware mode is switched on at start | `use_3d_hardware1`/`2` and `bilinear1`/`2` in `Config.cfg` (Balance of Power: `config2.cfg`), and a `video.cfg` naming the card, which the launcher would write; F10 switches back to software |
| A frame the game does not clear starts cleared, depth at the far plane | XvT never clears through the viewport, as a card of the day began each frame cleared. The far plane follows the game's depth test: 1.0 for 1.1's LESS, 0.0 for Balance of Power's GREATER |
| `SuspendThread` keeps the machine lock | the movie player suspends its decoder thread around every frame; called unlocked, it could catch that thread holding the lock, and the intro hung on its first frame |
| The CD music is played by the host (`src/runtime/music.c`), from `Music\TrackNN.ogg` with the game folder's `libvorbisfile-3.dll` | the Steam edition's player (`WIN32.dll`; X-Wing and TIE ship the same thing as `MUSIC.dll`) raced the game's stop and play on its own thread, and corrupted the heap about one run in five |
| DirectPlay is the host's own (`src/runtime/dplay.c`), over TCP port 47700 | Windows' DirectPlay no longer finds sessions between machines (its helper takes the request and never answers), and needs an optional Windows feature. The host provides what XvT uses: the lobby's Connect, players and groups, Send and Receive. The host machine needs port 47700 open |
| Balance of Power runs in `game\BalanceOfPower` | the Steam launcher starts its executable there; it reads its own `config2.cfg`, `video.cfg` and data |

## Screenshots

| | |
|---|---|
| ![In flight](docs/screenshots/flight.png) | ![Training Exercises: Gunnery Training](docs/screenshots/training.png) |
| ![Craft selection](docs/screenshots/craft.png) | ![Combat Engagement briefing](docs/screenshots/combat_briefing.png) |
| ![Melee in the X-Wing](docs/screenshots/melee.png) | ![Multiplayer: both players at craft selection](docs/screenshots/mp_craft.png) |
| ![Multiplayer Melee: the host (left) has the joiner's X-Wing targeted](docs/screenshots/mp_melee.png) | ![Balance of Power: pilot roster, v2.0](docs/screenshots/bop_pilots.png) |
| ![Balance of Power in flight](docs/screenshots/bop_flight.png) | ![Balance of Power campaign, mission 1](docs/screenshots/bop_campaign.png) |
| ![Balance of Power multiplayer Melee, host and joiner](docs/screenshots/bop_mp_melee.png) | |

## Documentation

- [docs/flight_script.txt](docs/flight_script.txt): the `--keys` script from the pilot roster to Gunnery Training, for both hosts, and the test run of the unskipped intro films
- [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md), [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT for this repository's own code ([LICENSE](LICENSE)). Star Wars: X-Wing vs
TIE Fighter and Balance of Power are © Lucasfilm Ltd.; none of their files,
and nothing generated from them, is in this repository ([NOTICE](NOTICE)).
