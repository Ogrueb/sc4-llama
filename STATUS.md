# Status

As of **8 December 2026, 01:00 UTC**. Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 5,277 KB | ~5,880 KB | 90% |
| Functions translated | 25,535 | | |

Every translated function is linked into a rebuilt executable in place of the original, and the latest full relink passes. With the translated code linked in, the game loads a test city, simulates 30 days and saves.

Each stage is checked with a 30-day city comparison against the untouched game on the main branch: every stable saved record must be equal. A few records that depend on how memory happens to be laid out are set aside rather than judged. The city-run harness now also drives the game with scripted input, records message traces and compares saves deterministically; the faults those runs found, a stall and two crashes, are fixed.

Since the last update the port has closed. The last functions of finished classes that still ran as the original, about 48 KB, are decompiled, rewritten or confirmed as compiler thunks, and the third-party font engine is replaced by FreeType. The 30-day, Tegel and tools city runs and the full relink pass with them. Of the roughly 600 KB not counted as translated, nearly all is code that is not ported by design: the C runtime, the bundled libraries, compiler-generated code and two optional render drivers. About 2 KB of agent functions is left. **Linking a standalone executable started on 8 December.**

Work on mods has also begun ahead of the link:

- **DBPF part 1.** The resource layer is checked at file level against mod-shaped package files: plugin discovery and override order, start-up at the scale of the Network Addon Mod, and the text and UI formats mods use. Part 2, data mods in a running city, comes after the link.
- **Extension interface.** A first draft of the versioned C interface is written: a header, a map of the places DLL mods hook today, a dispatcher and a sample plugin.
- **Built-in DLL features.** The fixes and features that common DLL mods add by patching the game are being built in. Bug fixes and infrastructure are on by default under one "Community fixes" switch, gameplay features follow their DLL, and faithful mode turns everything off. The inventory, the small DLLs and a feature registry with its settings are done; wiring them in waits for the link.
- **Scripted scenarios.** New-city, tutorial, camera, region, budget, data-view and advisor scenarios are recorded, including a year-long new city that reaches planes.

<!-- Insert chart: progress.svg, cumulative KB translated per day since 15 Nov 2026 -->

## By area

KB done and KB remaining per area. Code no class owned has been placed in areas by the gap windows and is counted with them; what no area holds is library, runtime and compiler code, which is not ported.

| Area | Done | Remaining | Share done |
|---|---:|---:|---:|
| Windows platform layer | 79 KB | 0 | 100% |
| DX7 render driver | 64 KB | 0 | 100% |
| RZ framework (low-level runtime) | 192 KB | 0 | 100% |
| GZ framework (COM, messaging, persistence, windowing) | 1,172 KB | 0 | 100% |
| S3D models | 50 KB | 0 | 100% |
| Data and grid types | 94 KB | 0 | 100% |
| City, region, app, save | 178 KB | 0 | 100% |
| Rendering (game side) | 265 KB | 0 | 100% |
| Growth, advice, other | 554 KB | 0 | 100% |
| Simulators | 733 KB | 0 | 100% |
| Game audio | 71 KB | 0 | 100% |
| HTML renderer | 46 KB | 0 | 100% |
| Audio engine | 114 KB | 0 | 100% |
| Lua wrappers | 25 KB | 0 | 100% |
| Agents | 241 KB | 2 KB | 99% |
| UI: windows, dialogs, advisors | 463 KB | 0 | 100% |
| Tools, terrain, query | 242 KB | 0 | 100% |
| Occupants and lots | 681 KB | 0 | 100% |

Areas shown at 100% may still list a few hundred bytes: compiler runtime and helpers that stay as the original. The third-party font engine in GZ is replaced by FreeType rather than translated. The render stage was checked by a second model reading every function the city test cannot reach.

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
| 8 Dec 2026, 01:00 UTC | 5,277 | 25,535 |
