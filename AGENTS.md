# Onslaught (fork): agent guide

Read any ancestor `AGENTS.md` files above this Git root first.

## What this is

David's fork of Stuart Gillam's `stuart73/Onslaught`: the original C++ source of *Battle Engine Aquila* (Lost Toys),
published under GPL-3.0 (`LICENSE`). One flat directory holds the game/engine, PC (`PC*.cpp`, `DX*.cpp`,
`d3dapp.cpp`) and Xbox (`XBoxMemoryCard.cpp`, `_XBOX`) layers. There is no build system and it requires DirectX 8 /
Xbox SDK, so it is reference-only — read and cited, never built or run on Linux.

- **Remotes & fork delta:** `origin` is `dlprentice/Onslaught` (`main`); `upstream` is `stuart73/Onslaught` (`main`).
  The fork is `upstream/main` plus fork-only `.gitignore` and `AGENTS.md`; every source commit is Stuart's (including
  the Oct 14, 2026 update of 21 mesh files merged at `c3d8ac4` and Nov 13, 2026 update of 9 files `685f2af` merged at
  `5670bf8`, with zero changes to previously published files).
- **Consumers:** `onslaught-toolkit` references this fork by URL in `README.md`; `onslaught-godot` vendors it as
  `references/Onslaught` (pinned at `c3d8ac4`); `onslaught-preservation` cites files by GitHub URL at `c3d8ac4` and
  `5352a81`.

## Rules

- **Never reformat, rename, translate, or "fix" upstream source:** Line numbers are load-bearing citations across
  consuming repositories.
- **Never rewrite history:** Submodule pins and URL citations must always resolve. Take upstream updates with
  `git fetch upstream` and merge `upstream/main` into `main` — never rebase (`pull.rebase = false`).
- **Keep consumer pins decoupled:** An instruction-only edit does not advance any consumer's pin, and a standalone
  fork edit does not authorize changing a consumer. Only advance `onslaught-godot`'s `references/Onslaught` pin (and
  run `python3 tools/check.py`) as part of an authorized adoption task in that repo.
- **Respect the GPL-3.0 / CC-BY-SA-4.0 boundary:** Keep `LICENSE` and provenance intact. Do not copy files from this
  upstream GPL-3.0 tree into `onslaught-toolkit`'s code (`GPL-3.0-only`) or `CC-BY-SA-4.0` documentation.
- **No generated output:** Nothing here needs `local-data/`.
