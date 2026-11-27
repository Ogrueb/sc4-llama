# Status

As of **27 November 2026, 06:55 UTC**. Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 2,079 KB | ~5,870 KB | 35% |
| Functions translated | 12,994 | | |

Every translated function is linked into a rebuilt executable in place of the original, and the latest full relink passes. With the translated code linked in, the game loads a test city, simulates 30 days and saves.

The 30-day city comparison against the untouched game is clean on the main branch again, with all translated stages so far linked in: 114 saved records compared, none differ. A few records that depend on how memory happens to be laid out are set aside rather than judged. This clean run is now the baseline each new stage is checked against. The simulators stage is the next piece of work and has started.

<!-- Insert chart: progress.svg, cumulative KB translated per day since 15 Nov 2026 -->

## By area

KB done and KB remaining for the code the port index ties to a class. About 1,850 KB of game code is not yet tied to a class: about 520 KB of it has Mac source with no single Windows match, and the rest has no Mac source and will be decompiled directly.

| Area | Done | Remaining | Share done |
|---|---:|---:|---:|
| Windows platform layer | 77 KB | 0 | 100% |
| DX7 render driver | 42 KB | 0 | 100% |
| RZ framework (low-level runtime) | 149 KB | 0 | 100% |
| GZ framework (COM, messaging, persistence, windowing) | 655 KB | 0 | 100% |
| S3D models | 46 KB | 0 | 100% |
| Data and grid types | 72 KB | 0 | 100% |
| City, region, app, save | 162 KB | 1 KB | 100% |
| Rendering (game side) | 265 KB | 1 KB | 100% |
| Growth, advice, other | 170 KB | 0 | 100% |
| Game audio | 56 KB | 5 KB | 92% |
| HTML renderer | 38 KB | 3 KB | 92% |
| Audio engine | 66 KB | 9 KB | 88% |
| Lua wrappers | 19 KB | 5 KB | 80% |
| Simulators | 147 KB | 561 KB | 21% |
| Occupants and lots | 115 KB | 522 KB | 18% |
| UI: windows, dialogs, advisors | 0 | 429 KB | 0% |
| Agents | 0 | 216 KB | 0% |
| Tools, terrain, query | 0 | 191 KB | 0% |

Areas shown at 100% may still list a few hundred bytes: compiler runtime and helpers that stay as the original. The render stage was checked by a second model reading every function the city test cannot reach.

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
| 19 Nov 2026, 19:15 UTC | 819 | 7,038 |
| 21 Nov 2026, 04:30 UTC | 1,180 | 8,913 |
| 25 Nov 2026, 23:57 UTC | 2,079 | 12,994 |
