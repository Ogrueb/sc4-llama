# Status

As of **6 December 2026, 00:12 UTC**. Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 4,844 KB | ~5,870 KB | 83% |
| Functions translated | 23,879 | | |

Every translated function is linked into a rebuilt executable in place of the original, and the latest full relink passes. With the translated code linked in, the game loads a test city, simulates 30 days and saves.

Each stage is checked with a 30-day city comparison against the untouched game on the main branch: every stable saved record must be equal. A few records that depend on how memory happens to be laid out are set aside rather than judged. The city-run harness now also drives the game with scripted input, records message traces and compares saves deterministically; the faults those runs found, a stall and two crashes, are fixed.

Since the last update gap windows have run in every area: simulators and rendering, data, grid and city, the frameworks and drivers, occupants, and the UI and tools. Each claims about 30 KB of code no class owns and ports or decompiles it from whatever evidence there is. About 340 KB is left: the last UI window, agent and occupant gaps, and about 180 KB of EA library code whose handling is still to be decided. Further work is paused while the next steps are planned.

<!-- Insert chart: progress.svg, cumulative KB translated per day since 15 Nov 2026 -->

## By area

KB done and KB remaining for the code the port index ties to a class. About 340 KB is not yet tied to a class: about 160 KB of game code, placed in areas by the code around it, and about 180 KB of EA library code with no Mac source.

| Area | Done | Remaining | Share done |
|---|---:|---:|---:|
| Windows platform layer | 78 KB | 0 | 100% |
| DX7 render driver | 64 KB | 0 | 100% |
| RZ framework (low-level runtime) | 192 KB | 8 KB | 96% |
| GZ framework (COM, messaging, persistence, windowing) | 930 KB | 80 KB | 92% |
| S3D models | 50 KB | 0 | 100% |
| Data and grid types | 93 KB | 0 | 100% |
| City, region, app, save | 178 KB | 1 KB | 100% |
| Rendering (game side) | 265 KB | 0 | 100% |
| Growth, advice, other | 464 KB | 0 | 100% |
| Simulators | 731 KB | 3 KB | 100% |
| Game audio | 71 KB | 0 | 100% |
| HTML renderer | 46 KB | 0 | 100% |
| Audio engine | 86 KB | 1 KB | 98% |
| Lua wrappers | 25 KB | 0 | 99% |
| Agents | 216 KB | 2 KB | 99% |
| UI: windows, dialogs, advisors | 463 KB | 0 | 100% |
| Tools, terrain, query | 240 KB | 1 KB | 100% |
| Occupants and lots | 639 KB | 40 KB | 94% |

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
| 2 Dec 2026, 01:24 UTC | 3,080 | 16,142 |
| 4 Dec 2026, 15:21 UTC | 4,384 | 20,901 |
| 6 Dec 2026, 00:12 UTC | 4,844 | 23,879 |
