# SC4 LL(a)Ma

**A functional decompilation of SimCity 4 Deluxe for Windows, in progress.**
This repository is a public progress record only. It contains **no game code, no decompiled code and no game data**.

## What this is

A project to rebuild `SimCity 4.exe` (version 1.1.641, the current Steam and GOG digital release, 32-bit x86) as readable C++ source that behaves the same as the original. The goal is a native, maintainable codebase that keeps compatibility with the game's data files and with existing mods (NAM, DLL plugins, lots and other content).

"Functional" means each function has to behave like the original. Making the compiled output byte-identical is a possible later step, not the goal.

## Status

<!-- status:start -->
| | |
|---|---:|
| Started | 15 November 2026 |
| Machine code translated | **90%** (5,277 of ~5,880 KB in scope) |
| Functions translated | **25,535** |
| Platform layer, S3D, DBPF module | **complete** |
| RZ and GZ frameworks | **complete** (the third-party font engine is replaced by FreeType) |
| Game logic | every stage ported; all areas 100% except agents, 99% |
| Audio, Lua and HTML layers | **complete** |
| Code with no class | gap windows closed; EA library code replaced by byte-checked substitutes |
| Standalone executable | linking **started** 8 December |
| Last updated | 8 December 2026, 01:00 UTC |
<!-- status:end -->

The detailed figures and the chart are in [STATUS.md](STATUS.md). The plan is in [ROADMAP.md](ROADMAP.md), and what each piece of work depends on is charted in [DEPENDENCIES.md](DEPENDENCIES.md).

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

