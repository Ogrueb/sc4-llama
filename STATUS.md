# Status

As of **17 November 2026, 18:30 UTC**. Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 719 KB | ~5,915 KB | 12% |
| Functions translated | 6,241 | 27,267 | 23% |

The share by count is higher than by bytes because small functions were ported first.

Every translated function is linked into a rebuilt executable in place of the original. The latest full relink replaces 5,883 functions and passes.

<!-- Insert chart: progress.svg, cumulative KB translated per day since 15 Nov 2026 -->

## By area

KB done and KB remaining for the code the port index ties to a class. About 2,110 KB of game code is not yet tied to a class: some of it is Mac code with no single Windows match, and some has no Mac source and will be decompiled directly.

| Area | Done | Remaining | Share done |
|---|---:|---:|---:|
| Windows platform layer | 19 KB | 0 | 100% |
| DX7 render driver | 39 KB | 3 KB | 93% |
| RZ framework (low-level runtime) | 73 KB | 57 KB | 56% |
| GZ framework (COM, messaging, persistence, windowing) | 305 KB | 391 KB | 44% |
| Lua wrappers | 8 KB | 16 KB | 32% |
| Simulators | 147 KB | 558 KB | 21% |
| Occupants and lots | 115 KB | 511 KB | 18% |
| Audio engine | 12 KB | 55 KB | 18% |
| UI: windows, dialogs, advisors | 0 | 422 KB | 0% |
| Rendering (game side), S3D models | 0 | 264 KB | 0% |
| Agents | 0 | 216 KB | 0% |
| Tools, terrain, query | 0 | 191 KB | 0% |
| City, region, app, save | 0 | 152 KB | 0% |
| Growth, data, advice, grid, other | 2 KB | 195 KB | 1% |
| Game audio, HTML renderer | 0 | 99 KB | 0% |

## DBPF resource layer: complete

This is the code that reads the game's `.dat` / `.SC4*` package files and resolves resources across the game and plugin folders. It was the pilot that calibrated the method, and it is now the first module that is finished.

| | Functions |
|---|---:|
| In the module | 1,044 |
| Third-party library code, used unchanged | 11 |
| C runtime and exception stubs, kept from the compiler | 47 |
| **Game functions** | **986** |
| Ported and in the rebuilt executable | **981** (about 82 KB) |
| Kept as the original for now, for reasons outside the module | 5 |

Every ported function was checked by a second model reading it against the original. Whole-class swaps of the resource key list, the multi-file segment and the directory segment pass in the running game.

## Velocity

| Date | KB translated (cumulative) | Functions (cumulative) |
|---|---:|---:|
| 17 Nov 2026, 01:30 UTC | 628 | 5,425 |
| 17 Nov 2026, 05:30 UTC | 699 | 6,041 |
| 17 Nov 2026, 18:30 UTC | 719 | 6,241 |
