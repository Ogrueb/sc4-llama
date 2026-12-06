# Status

As of **6 December 2026, 22:00 UTC**. Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 5,148 KB | ~5,880 KB | 88% |
| Functions translated | 25,081 | | |

Every translated function is linked into a rebuilt executable in place of the original, and the latest full relink passes. With the translated code linked in, the game loads a test city, simulates 30 days and saves.

Each stage is checked with a 30-day city comparison against the untouched game on the main branch: every stable saved record must be equal. A few records that depend on how memory happens to be laid out are set aside rather than judged. The city-run harness now also drives the game with scripted input, records message traces and compares saves deterministically; the faults those runs found, a stall and two crashes, are fixed.

Since the last update the gap windows have closed: every function an earlier window claimed now has a port, or a recorded and checked reason why it is not a function of its own (switch cases, code inside another function). The EA library code (the image codecs and the intro-movie and MPEG audio decoders) is now handled by the project's own substitutes, which decode byte for byte like the original in the city runs: movies, JPEG, TGA, GIF, PNG including palette and grey images, and the info words of FSH and BMP images. Of the roughly 730 KB not counted as translated, nearly 600 KB is code that is not ported by design: the C runtime, the bundled libraries, compiler-generated code and two optional render drivers. The rest, about 130 KB, is functions of finished classes that are still left to the original, most of it a third-party font engine. The next stage is linking a standalone executable; it has not started.

<!-- Insert chart: progress.svg, cumulative KB translated per day since 15 Nov 2026 -->

## By area

KB done and KB remaining per area. Code no class owned has been placed in areas by the gap windows and is counted with them; what no area holds is library, runtime and compiler code, which is not ported.

| Area | Done | Remaining | Share done |
|---|---:|---:|---:|
| Windows platform layer | 79 KB | 0 | 100% |
| DX7 render driver | 64 KB | 0 | 100% |
| RZ framework (low-level runtime) | 192 KB | 0 | 100% |
| GZ framework (COM, messaging, persistence, windowing) | 1,092 KB | 80 KB | 93% |
| S3D models | 50 KB | 0 | 100% |
| Data and grid types | 94 KB | 0 | 100% |
| City, region, app, save | 178 KB | 0 | 100% |
| Rendering (game side) | 265 KB | 0 | 100% |
| Growth, advice, other | 553 KB | 1 KB | 100% |
| Simulators | 730 KB | 3 KB | 100% |
| Game audio | 71 KB | 0 | 100% |
| HTML renderer | 46 KB | 0 | 100% |
| Audio engine | 114 KB | 0 | 100% |
| Lua wrappers | 25 KB | 0 | 99% |
| Agents | 241 KB | 2 KB | 99% |
| UI: windows, dialogs, advisors | 463 KB | 0 | 100% |
| Tools, terrain, query | 240 KB | 1 KB | 100% |
| Occupants and lots | 639 KB | 42 KB | 94% |

Areas shown at 100% may still list a few hundred bytes: compiler runtime and helpers that stay as the original. Most of GZ's remaining 80 KB is a third-party font engine left to the original for now. The render stage was checked by a second model reading every function the city test cannot reach.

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
| 6 Dec 2026, 22:00 UTC | 5,148 | 25,081 |
