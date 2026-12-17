# SC4 LL(a)Ma

**A functional decompilation of SimCity 4 Deluxe for Windows, in progress.**
This repository is a public progress record only. It contains **no game code, no decompiled code and no game data**.

## What this is

A project to rebuild `SimCity 4.exe` (version 1.1.641, the current Steam and GOG digital release, 32-bit x86) as readable C++ source that behaves the same as the original. The goal is a native, maintainable codebase that keeps compatibility with the game's data files and with existing mods (NAM, DLL plugins, lots and other content).

"Functional" means each function has to behave like the original. Byte-identical compiled output is not a goal: a pilot found the game's compiler (Visual Studio .NET 2003) and showed that about 39% of the ported functions it compiles already come out byte for byte, but matching the rest would cost far more than it is worth for no change in behaviour, so it is not pursued.

## Status

> 📊 **[See the dependency chart](DEPENDENCIES.md)**: every piece of the work, what it needed, what it unlocks, and what is done, in progress or still to come.

<!-- status:start -->
| | |
|---|---:|
| Started | 15 November 2026 |
| Machine code translated | **94%** (5,545 of ~5,915 KB in scope) |
| Functions translated | **29,278** |
| Platform layer, S3D, DBPF module | **complete** |
| RZ and GZ frameworks | **complete** (the third-party font engine is replaced by FreeType) |
| Game logic | **complete** (under 1 KB of agent code left) |
| Audio, Lua and HTML layers | **complete** |
| Code with no class | gap windows closed; EA library code replaced by byte-checked substitutes |
| Standalone executable | **links and runs**: boots and plays a 30-day city with the original exe absent (9 December) |
| Prove it (stage 7) | **done**: matches the relinked build; all 9 scripted scenarios pass; on real Windows the simulation matches the original game's tick by tick in all 10 test scenarios; common mods load; known game faults behave as in the original and as fixed by mods |
| GZCOM DLL mods | **check done**: third-party DLLs load and work on the standalone as on 1.1.641 |
| Data mods (DBPF part 2) | **done**: resources load identically to 1.1.641 with common mod profiles; saves survive mods being added or removed |
| Extension interface | **wired in**: all 34 mod hooks fire and each has an effect test, a Mod Options window is in, and the built-in features run on the hooks |
| Mod compatibility | **done**: every mod on hand (13 DLL mods, the Network Addon Mod's controller, data mods) runs all 10 scenarios with no crash and no difference the mod causes; the Colossus Addon Mod, built from its public source, passes the mod corpus too, with one small open difference |
| Built-in mod features | built in: Network Addon Mod DLL features, Submenus, community bug fixes, Query UI Hooks family, Data View Helper, More Building Styles, Lua Extensions, Adaptive Lots and small DLL features |
| Reference profile (32-bit) | **done**: ten scenarios recorded on the original and frozen, with one command to judge any build |
| Modern port (64-bit), 1.0 | **in progress**, Windows x64 (Linux through Wine or Proton): the 64-bit build is on the main branch, runs all 10 test scenarios to the end on the SDL3 platform layer and the scvk Vulkan renderer with audio on, and runs on a real Windows 11 PC, installed, with the intro movie and a clean quit; its simulation now matches the 32-bit reference tick by tick in 8 of the 10 scenarios (the other two differ in fire and pollution), and the Network Addon Mod and Colossus Addon Mod runs match the 32-bit build too, apart from one explained ordering difference; the 64-bit build guards against crashes (missing sound device, broken model files, bad data, with an emergency save), where the 32-bit build keeps the original's behaviour; it also runs loaded above 4 GB; real community city saves pass both ways with the original game; sanitizers and fuzzing are done; test reach is about 66% of functions; reviews against an independent decompilation fixed about 90 small behaviour differences; the installer that builds with the player's own copy (GOG or Steam 1.1.641) ships the 64-bit build. **Now: an in-depth play-test by the project owner, the last stage before a 1.0 is drafted** (started 17 December) |
| Compatibility (after 1.0) | **not started**: other 1.1.641 releases, then game data from source (needed for a ready-built binary or native Linux) |
| Last updated | 17 December 2026, 20:15 UTC |
<!-- status:end -->

The detailed figures are in [STATUS.md](STATUS.md), the plan is in [ROADMAP.md](ROADMAP.md), and the **[dependency chart](DEPENDENCIES.md)** shows how the pieces fit together.

## Method

- **Starting point.** The project builds on [DeSCAi4](https://github.com/CadenKalez/DeSCAi4), a public GPL-3.0 C++ decompilation of the Mac build, and on Windows address and name data from [OpenSC4](https://github.com/tloriato/OpenSC4) (GPL-3.0). Much of the work is moving that code over to the Windows build. Functions with no usable Mac source are decompiled directly from the Windows binary.
- **Verification.** Each translated function is swapped into the running original game in place of the original function. The game then has to give the same answers as before, under scripted test scenarios. A function counts as done only when it passes.
- **Tooling.** Ghidra for analysis. The translation is AI-assisted: it is done by language-model agents working in small batches, and every batch is checked by the test harness above.
- **Prior community work.** The project also uses gzcom-dll and Scion headers (LGPL-2.1), sc4-gzids (Apache-2.0), and function addresses published by open-source DLL mods. Each source is credited where it's used.

## Why this repository has no code

SimCity 4's code is copyrighted by Electronic Arts. The decompiled source is kept private. This page reports scope, method and progress so that other people working on SimCity 4 internals know the effort exists and can avoid duplicating it.

## Contact

Open an issue in this repository. Coordination with other reverse-engineering and reimplementation projects is very welcome.

## Legal

SimCity is a trademark of Electronic Arts Inc. This project is not affiliated with, endorsed by or sponsored by Electronic Arts or Maxis. Nothing here is taken from the game's files.

Text in this repository is licensed under [CC BY 4.0](LICENSE).

