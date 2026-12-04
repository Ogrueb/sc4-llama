# Status

As of **4 December 2026, 15:21 UTC**. Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 4,384 KB | ~5,870 KB | 75% |
| Functions translated | 20,901 | | |

Every translated function is linked into a rebuilt executable in place of the original, and the latest full relink passes. With the translated code linked in, the game loads a test city, simulates 30 days and saves.

Each stage is checked with a 30-day city comparison against the untouched game on the main branch: every stable saved record must be equal. A few records that depend on how memory happens to be laid out are set aside rather than judged. The city-run harness now also drives the game with scripted input and records message traces; the faults those found are being fixed.

Since the last update the UI (windows, dialogs, advisors), tools and agents stages ran side by side and are at 97%, 96% and 99%; occupants reached 94% and audio, Lua and HTML 100%. The code no class owns yet is now being closed in small gap windows, each claiming about 30 KB and porting or decompiling it from whatever evidence there is: the GZ framework's windows are finished, and the occupant area's are under way.

<!-- Insert chart: progress.svg, cumulative KB translated per day since 15 Nov 2026 -->

## By area

KB done and KB remaining for the code the port index ties to a class. About 1,100 KB is not yet tied to a class: about 920 KB of game code, placed in areas by the code around it, and about 180 KB of EA library code with no Mac source. The gap windows close it area by area.

| Area | Done | Remaining | Share done |
|---|---:|---:|---:|
| Windows platform layer | 77 KB | 0 | 100% |
| DX7 render driver | 42 KB | 0 | 100% |
| RZ framework (low-level runtime) | 172 KB | 7 KB | 96% |
| GZ framework (COM, messaging, persistence, windowing) | 927 KB | 85 KB | 92% |
| S3D models | 46 KB | 0 | 100% |
| Data and grid types | 72 KB | 0 | 100% |
| City, region, app, save | 162 KB | 0 | 100% |
| Rendering (game side) | 265 KB | 0 | 100% |
| Growth, advice, other | 215 KB | 0 | 100% |
| Simulators | 731 KB | 3 KB | 100% |
| Game audio | 61 KB | 0 | 100% |
| HTML renderer | 41 KB | 0 | 100% |
| Audio engine | 74 KB | 0 | 100% |
| Lua wrappers | 23 KB | 0 | 99% |
| Agents | 216 KB | 2 KB | 99% |
| UI: windows, dialogs, advisors | 427 KB | 12 KB | 97% |
| Tools, terrain, query | 184 KB | 8 KB | 96% |
| Occupants and lots | 636 KB | 40 KB | 94% |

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
