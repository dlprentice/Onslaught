# Onslaught (fork): agent guide

Read this before changing anything. It is the only instruction file in the repo.

## What this is

David's fork of Stuart Gillam's `stuart73/Onslaught`: the original C++ source of *Battle Engine Aquila*
(Lost Toys), published by Stuart under GPL-3.0 (`LICENSE`). The source is in one flat
directory: the game and engine, the PC layer (`PC*.cpp`, `DX*.cpp`, `d3dapp.cpp` from Microsoft's Direct3D 8
sample framework) and the Xbox layer (`XBoxMemoryCard.cpp`, `_XBOX` blocks). There is no build system: no
solution, makefile or CMake file exists, and the code needs DirectX 8 and the Xbox SDK, so it is not built on
Linux. It is reference material, read and cited, never run. Stuart's October 14, 2026 upstream update consists
of two commits (`a5052c5`, 4 files, and `b3b7710`, 17 files — 21 mesh source/header files total, merged into
this fork at `c3d8ac4`), and his November 13, 2026 upstream update (`685f2af`, 9 header/source files, merged
into this fork at `5670bf8`); none of the previously published files changed in either update.

Remotes: `origin` is `dlprentice/Onslaught` (default branch `main`), `upstream` is
`stuart73/Onslaught`. The fork is `upstream/main` plus two fork-only files (`.gitignore` and `AGENTS.md`);
every source commit is Stuart's.

## How it is used

- `onslaught-toolkit` (formerly `Onslaught-Career-Editor`) vendors this fork as the submodule
  `references/Onslaught` (pinned at `c3d8ac4`), treats it as a source reference (`DOCUMENTATION.md`,
  `AGENTS.md`), and scans the submodule with `npm run test:safety`.
- `onslaught-godot` vendors this fork as the submodule `references/Onslaught` (pinned at `c3d8ac4`).
- `onslaught-preservation` cites source files by GitHub URL at pinned commits `c3d8ac4` and `5352a81`.

Consuming repositories keep their pinned commit unless an authorized task includes a source-reference update.
An instruction-only edit to this standalone fork does not require advancing any consumer's pinned source
snapshot.

## Rules

- Treat this as upstream code. No reformatting, renaming, translating or "fixing": line numbers are
  load-bearing citations across the consuming repositories.
- Useful feature branches and repo-local worktrees are allowed. Push small verified changes to the existing
  origin; do not force-push. An instruction-only change does not advance a consuming source pin.
- If an authorized task also adopts changed source in `onslaught-toolkit` or `onslaught-godot`, update
  that consumer's `references/Onslaught` submodule pointer and run its verification checks (such as
  `npm run test:safety` in `onslaught-toolkit`). Coordinate adoption with the consuming repository's
  owner; a standalone fork edit does not authorize changing a consumer.
- Never rewrite history here: the submodule pins and URL citations must always resolve. Take upstream changes
  with `git fetch upstream` and a merge of `upstream/main` into `main`, not a rebase (`pull.rebase = false`).
- Keep `LICENSE` and provenance intact. `onslaught-toolkit` uses `GPL-3.0-only` for code/tools/config
  and `CC-BY-SA-4.0` for documentation, lore and format-contract tables (`REUSE.toml`); do not copy files from
  this upstream GPL-3.0 tree into `onslaught-toolkit`'s code or `CC-BY-SA-4.0` documentation.
- Nothing here needs `local-data/`; the repo has no generated output.
