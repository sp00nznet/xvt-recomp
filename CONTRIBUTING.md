# Contributing

Issues and pull requests are welcome.

## The one rule

**Nothing from the game goes in the repository.** No game files, no lifted C
(`src/recomp/gen/`, `src/recomp/gen_bop/`), no catalog dumps (`work/`), no
disassembly listings, nothing generated from the game's executables. The tool
ships; its output is made on each person's machine from their own copy.
`.gitignore` covers the usual paths; check `git status` before you commit
anyway. Screenshots of the game running are fine.

## Where your code comes from

Write it yourself, from the game's own behavior, Microsoft's documentation and
pcrecomp. Don't bring in code from GPL or LGPL projects (Wine, ReactOS,
DOSBox, ScummVM) or from wrappers such as dgVoodoo or nGlide, and don't write
code with them open. Permissively licensed code is fine with its notice kept:
add a row to [NOTICE](NOTICE) and its license text under `LICENSES/`.

## Before a pull request

1. Build from a clean lift: `py -3 run_lift.py --all` and
   `py -3 run_lift.py --all --bop` (expected: `errors 0`), then `build.cmd`.
2. Check it: `build\xvtrecomp.exe` and `build\boprecomp.exe` with no `--run`
   map and bind the game and stop (the dry run); then the script in
   [docs/flight_script.txt](docs/flight_script.txt) must still reach Gunnery
   Training in both hosts. A change to `dplay.c` comes with a multiplayer run
   between two machines. A new behavior comes with a `--keys` script that
   shows it.
3. A difference from the original goes in the README's *How it differs from
   the original* table: what, and why.

## Where a fix belongs

- A bug in the lifter, the catalog or the `native32` runtime belongs in
  [pcrecomp](https://github.com/sp00nznet/pcrecomp), not here.
- A fix to the game itself is a patch in `run_lift.py` or a shim in
  `src/runtime/`, with a comment that says what it fixes and why.
- [X-Wing](https://github.com/sp00nznet/xwing-recomp) and
  [TIE Fighter](https://github.com/sp00nznet/tiefighter-recomp) share this
  host and remaster, so a fix in `src/runtime/` often applies to them too; say
  so in the pull request.
