# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Added
- `Setup.cmd` (`tools/setup.ps1`): from a download to a build in one
  double-click. It checks the tools and asks before installing any, copies the
  game from Steam into `game\`, removes the SteamStub DRM, catalogs, lifts and
  builds, and leaves `X-Wing vs TIE Fighter (recomp)` and `Balance of Power (recomp)`. A rerun skips finished steps.
- `launcher/launcher.json` and an installer workflow for recomp-launcher, run
  on pushes to master and on `v*` tags.
- X-Wing vs TIE Fighter 1.10 (the Steam edition, SteamStub removed with
  Steamless) lifted on TIE Fighter's host and remaster: it boots and plays the
  intro movie and the credits.
- Flight: Training mission 1 in the Z-95, after the intro movie, the front end
  and the briefing.
- High-resolution 3D: XvT's 3D hardware mode on Direct3D 11.
- Balance of Power: its own lift and host (`boprecomp.exe`), flying in HD 3D;
  the README's hero GIF.
- Every single-player mode reaches flight, and Balance of Power's campaign
  plays its opening crawl and first mission.
- Multiplayer: the host's own DirectPlay (`dplay.c`), as Windows' no longer
  finds sessions between machines; two machines host, join and fly a Melee
  together, in XvT and in Balance of Power. `--keys` gains `press` and
  `release` for drags.
- Whole Melees played to their debriefs, solo and between two machines
  (a netlab scenario).
- Three players fly together.

### Changed
- The SteamStub DRM is removed with pcrecomp's `tools/drm/steamstub.py`
  instead of Steamless, so nothing outside the toolkit is needed.
- The CD music is played by the host (`music.c`), decoding `Music\TrackNN.ogg`
  with the game folder's `libvorbisfile-3.dll`, instead of the Steam edition's
  `WIN32.dll`, whose player thread raced the game's stop and play and
  corrupted the heap now and then. Before that, the music DLL was called by
  one thread at a time.
- The `[gpu]` log prints the first 3D frame and reports every 300 frames.
- README in the house order (What the remaster adds, Getting Started, Status,
  Screenshots, Documentation, License); `CHANGELOG.md` and `CONTRIBUTING.md`
  added; the roadmap says what is out of scope.

### Fixed
- The game no longer thinks every key is held down on a PC that has been up
  for 25 to 50 days. The roster asked to delete the pilot by itself there.
- The intro films play to the end when nobody presses Esc. The film decoder's
  calls to `timeGetTime` now and then ran the main thread's last Windows call
  instead (`PeekMessageA`), which took 20 bytes off its stack each time until
  it crashed. Fixed in pcrecomp (a tail jump to an import); Setup asks for it.
- Balance of Power's opening film no longer freezes after a few seconds. The
  game's own `smackw32.dll` feeds the film's sound from two threads behind a
  counter without a lock, and stopped for good when they met; the host makes
  the counter atomic in memory.
- softdd: text and pictures the game draws with GDI on an 8-bit surface get
  the current palette. The surface kept the colors it was made with, often
  from before the palette was set. Found by
  [@CodaLilitari](https://github.com/CodaLilitari) (sp00nznet/swgb-recomp#8).
- Balance of Power clears depth to its far plane (0 under its GREATER depth
  test), so the drone shows; the remaster's features checked in both games.
- DirectPlay sends each message whole, one sender at a time.
- Textures: a new surface never matches a freed one's cached picture (from
  xwa2).
