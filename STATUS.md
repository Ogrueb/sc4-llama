# Status

As of **17 December 2026, 20:15 UTC** (sizes from 9 December). Figures come from the project's port index and size table. "In scope" excludes the four bundled third-party libraries (Lua 5.0, zlib 1.1.3, libpng 1.0.5, libjpeg 6a), which are used unchanged.

## Overall

| Measure | Done | Total | Share |
|---|---:|---:|---:|
| Machine code translated | 5,545 KB | ~5,915 KB | 94% |
| Functions translated | 29,278 | | |

Every translated function is linked into a rebuilt executable in place of the original, and the latest full relink passes. With the translated code linked in, the game loads a test city, simulates 30 days and saves.

Each stage is checked with a 30-day city comparison against the untouched game on the main branch: every stable saved record must be equal. A few records that depend on how memory happens to be laid out are set aside rather than judged. The city-run harness now also drives the game with scripted input, records message traces and compares saves deterministically; the faults those runs found, a stall and two crashes, are fixed.

**The standalone executable links and runs.** Since the last update the source builds into its own 32-bit executable with nothing left unresolved and no code taken from the original. It boots cleanly, and it loads, simulates and saves the 30-day test city with the original executable absent. It also passes the two version rules that let existing DLL mods recognise it is not 1.1.641 and stand down. Getting there meant building the game's C++ standard library (STLport) from its source, the bundled libraries from upstream, the C runtime against the system's, and about 1,200 start-up initialisers that build the game's global objects. These are now counted in scope, which is why the totals grew.

The roughly 370 KB not counted as translated is code that is not ported by design: C runtime code the system library provides, compiler-generated code and two optional render drivers.

## Prove it (stage 7): done

Stage 7 checks that the standalone build behaves like the original. Since the last update:

- **Matches the relinked build.** Its rendered frames match the relinked build's pixel for pixel, including the region view, and its saves match record by record. The last gaps, a missing glyph on the splash screen and a few traffic simulator records, are fixed.
- **Seven cities.** Seven cities from the game's sample regions load, simulate and save on the standalone build. It adds no difference of its own beyond the relinked build; four crashes these cities exposed in the port are fixed.
- **Scenario corpus: complete.** Nine scripted scenarios (new city, tutorial, tools, disasters, driving, panels, camera and region, and two 30-day runs) are recorded on the original as references. All nine now run to the end on the standalone build with only known, listed differences. Three heap-corruption bugs in the port were behind the last crash.
- **Against the original game.** The simulation now matches the original game's, not only the relinked build's, in the sample cities, in New City, and tick by tick in all ten test scenarios on Windows. The port is built with strict floating point so that x87 roundings follow the original's.
- **On real Windows.** The standalone build and the original both run all ten test scenarios to the end on Windows 11. Two fixes were needed: the standalone now has its own exception-frame handler (the system's restarted the game at boot), and the test harness keeps the game window focused. Windows runs now repeat, and in all ten scenarios the standalone's simulation matches the original's there, tick by tick. The last two needed the same window size as the recorded input, a pinned time zone, and harness pins for a few bytes the original leaves uninitialised.
- **Common mods.** A common data-mod profile (including the Network Addon Mod's controller) and five common DLL mods load on the standalone build and add no new save differences. The DLL mods correctly stand down on it, as the version rules intend.
- **GZCOM DLLs.** A probe DLL built against the port's own interface headers, alone and beside six common DLL mods, sees the same load order, enable switch, framework hooks and services as on 1.1.641, apart from a few explained differences. One crash it found in the port is fixed.
- **Built-in features.** The features of the Network Addon Mod's DLL and of Submenus are now built into the port, behind the feature switches, and checked against a run with no mods.
- **Faster test runs.** Relinks now take seconds instead of minutes, several game runs can go side by side, and new work starts from a prebuilt environment.

- **Known game faults.** Documented faults of 1.1.641 are replayed on the original and the standalone. The prop pox fault behaves as in the original in faithful mode, and as fixed when the community fix (or the fix DLL) is on.

- **Mods under scripted input.** The common mod profiles are rerun with scripted input.

- **Mod compatibility.** Every mod on hand (13 DLL mods, the Network Addon Mod's controller and data mods) runs all ten scenarios against the original with no crash and no difference the mod causes, and all 34 extension hooks have effect tests. The Colossus Addon Mod is still to run.

Stage 7 is done.

## Mods

Work on mods began ahead of the link:

- **DBPF part 1.** The resource layer is checked at file level against mod-shaped package files: plugin discovery and override order, start-up at the scale of the Network Addon Mod, and the text and UI formats mods use. - **DBPF part 2: done.** Inside the running game, with common mod profiles up to the Network Addon Mod, the resources loaded at start-up are identical to 1.1.641's: every file, winning file and byte. Saves load when the mods they used are removed or changed, including one case that crashes the original. Mod-edited UI scripts, key configuration, terrain settings and Lua behave as in the original; three port bugs these checks found are fixed.
- **Extension interface.** A first draft of the versioned C interface is written: a header, a map of the places DLL mods hook today, a dispatcher and a sample plugin.
- **Built-in DLL features.** The fixes and features that common DLL mods add by patching the game are being built in. Bug fixes and infrastructure are on by default under one "Community fixes" switch, gameplay features follow their DLL, and faithful mode turns everything off. The inventory, the small DLLs and a feature registry with its settings are done, and the Network Addon Mod's DLL features, Submenus, community bug fixes and small DLL features are built in. The Query UI Hooks family, Data View Helper, More Building Styles, Lua Extensions and Adaptive Lots are now built in too, each checked side by side against its released DLL.

## Modern port (64-bit): in progress

Version 1.0 is the same source built as a 64-bit Windows program; on Linux it is meant to run through Wine or Proton. The planned form is an installer that finishes the build on the player's PC with data from their own copy of the game (the GOG release of 1.1.641 to start). Built-in mod support is part of 1.0: the mod features built into the port must work at 64 bits, since a 64-bit program cannot load 32-bit DLL mods. It is sized in the [roadmap](ROADMAP.md): pointer-width cleanup across about 5,500 KB of translated code, the game's own STLport and the current Windows C runtime, an SDL3 platform layer in place of the 150 KB Windows layer, the open-source scvk Vulkan back end as the default renderer, the floating-point rule applied across the game, and a full corpus pass with sanitizers and fuzzing.

The first parts are under way on the 32-bit standalone. The C runtime now comes from the current Windows runtime. The move of the game's containers to libc++ has first slices in but is no longer on the 1.0 path: 1.0 keeps STLport, which already runs at 64 bits. A census counts what stands between the port and 64 bits, and the cleanup is checked so that every 32-bit object stays identical: pointer casts and narrowing are cleared, and raw field offsets are replaced by named ones: about 15,000 at the start, 13 documented leftovers now. Record layouts are declared, the unknown records are identified, and the behaviour changes 64 bits needs are in. The pointer-width cleanup is done: every source file passes the 64-bit check build. The 64-bit build is now on the main branch: it runs all 10 corpus scenarios to the end (15 December) and runs on a real Windows 11 PC. Saves of three real community cities pass both ways between it and the original game: each side loads, simulates and saves the other's. Its simulation now matches the 32-bit reference tick by tick in eight of the ten scenarios; the other two (disasters and a new city) still differ in fire and pollution. Sanitizer builds (address and undefined behaviour) ran over the corpus, fuzzing covered the save and package readers, and the faults both found are fixed. The built-in mod features are checked at 64 bits, with Network Addon Mod runs clean. The save identifier table is done, and the floating-point rule is designed, tested and now applied across the game. The 32-bit reference profile is frozen: ten scenarios recorded on the original, with one command that judges any build against it.

The SDL3 platform layer handles input, key state and timing around the game's own window behind a build switch, with identical frames and input and the same verdict on every corpus scenario; audio, cursor and clipboard now go through SDL3 too, and text input and an SDL3-created window are next. The scvk Vulkan renderer runs on the SDL3 window and passes an in-city frame comparison against the DX7 reference; the one colour difference found was a fault in the reference run. Since 16 December the 64-bit build uses SDL3 and the scvk Vulkan renderer by default, with audio on in every scenario; 64-bit Windows has no DirectX 7, so this is the 1.0 setup. An opt-in layer of gameplay fixes, off in faithful mode, is also in. A review that compares the port with an independent decompilation of the original, function by function, and a check that runs original and port code side by side in an emulator found and fixed about 90 small behaviour differences. Test reach is now about 66% of functions, with shutdown, the lot editor and dispatched aircraft newly covered, helped by real community-made cities (sourced by hand), most recently a rail-heavy one; a play-test build with audio and intro movies on, all-cores runs and one local command that runs every check are done, and a follow-up stage that uses the community cities and sound to reach more is done. The installer finishes the build on the player's PC and bundles the 64-bit build with SDL3 and Vulkan; it now carries its licence notices, shows a clear message on PCs with no Vulkan driver, is smaller, and accepts the Steam copy of 1.1.641 as well as the GOG one. Other releases are refused with a clear message. A compatibility stage follows 1.0: other releases of 1.1.641 first, then the game's data built from source, which is what a ready-built binary or a native Linux build would need. A first trial build on Linux shows the port can run natively there while keeping the Windows C++ object layout, which 1.0 uses.

### Since 16 December: play-test stage

- **On Windows.** The installed 64-bit game starts plainly on a Windows 11 PC, plays the intro movie and quits cleanly; crashes found there in music, the graphs panel and memory pools are fixed. City sounds, which were silent at 64 bits, now play, and SDL3 audio, window creation and clipboard are checked at 64 bits.
- **No more boot shortcuts.** The temporary workarounds the 64-bit build needed to boot are removed, and it also runs with its image loaded above 4 GB.
- **Closer to 32 bits.** A chase of the remaining 64-bit versus 32-bit differences fixed float arguments passed as integers, roads on raised land, school and hospital grade maps, the new city's weather drift, early saves whose date stood still, and fixed-size stand-ins that were too small for the real 64-bit records; one particle routine is now a real port instead of a stand-in. The Network Addon Mod, its FLEX pieces, Submenus and the Colossus Addon Mod were rerun at 64 bits and compared with 32 bits tick by tick; two fixes made them match, and the one difference left with the Colossus Addon Mod is an update order the original game shows too.
- **Crash guards.** The 64-bit build now carries on instead of crashing with no sound device, with broken model files and with bad data, and makes an emergency save if it does crash. These guards are for the 64-bit build only; the 32-bit build keeps the original's behaviour.
- **Oracles.** A third pass against the independent decompilation, on code it newly covers, fixed three more differences.
- **Play-test.** Installers for both builds were made from the current main branch, and the project owner has started an in-depth play-test looking for conspicuous bugs. It is the last stage before a 1.0 is drafted.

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
| Agents | 243 KB | 0.4 KB | 100% |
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
| 9 Dec 2026, 04:40 UTC | 5,545 | 29,278 |
