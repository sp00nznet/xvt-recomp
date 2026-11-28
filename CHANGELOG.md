# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Added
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
- Balance of Power clears depth to its far plane (0 under its GREATER depth
  test), so the drone shows; the remaster's features checked in both games.
- DirectPlay sends each message whole, one sender at a time.
- Textures: a new surface never matches a freed one's cached picture (from
  xwa2).
