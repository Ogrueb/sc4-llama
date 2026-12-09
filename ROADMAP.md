# Roadmap

Stages, in order. Each stage ends with a check the next one depends on. The full dependency chart is in [DEPENDENCIES.md](DEPENDENCIES.md).

1. **Groundwork** ✓ Headless Ghidra pipeline, type library and GZCOM catalogue, known addresses from open-source DLL mods, class model, delink and relink harness.
2. **DBPF pilot and module** ✓ Decompile the resource layer against a purpose-built test harness to measure method, cost and accuracy, then finish the whole module. ([STATUS.md](STATUS.md#dbpf-resource-layer-complete))
3. **Framework** ✓ Port the RZ and GZ frameworks (memory, strings, COM, messaging, persistence, windowing) and the Windows platform layer and DX7 driver.
4. **Game logic** ✓ Port the game code from the Mac decompilation. Every area is done by bytes; the last functions of finished classes that ran as the original are translated, and the third-party font engine is replaced by FreeType. The 30-day city comparison on the main branch is the check each stage passed.
5. **Close the gaps** ✓ Port or decompile the code no class owns, area by area in small windows. Every window has closed; the EA library code (image codecs, movie and MPEG audio decoders) is replaced by the project's own substitutes, checked byte for byte against the original.
6. **Link** ✓ Build a standalone executable from the source, with the bundled libraries. Done 9 December: it links with nothing taken from the original, boots and runs the 30-day test city.
7. **Prove it** ● Scripted-input scenarios and deterministic save comparison against the original, then a standalone build that passes regression with real cities and common mods. Done so far: the standalone build matches the relinked one in frames and saves; seven cities run and save with no difference of its own; eight of nine recorded scenarios run to the end; common data and DLL mods load with no new differences. Left: the last scenario, mods under scripted input, regression against known game faults, and a run on Windows itself.

After the recreation, the code stays C++ and one source tree is built in two ways:

8. **Reference profile (32-bit)** ○ Keep the faithful 32-bit rebuild as a permanent build profile that stays checkable against the original. Make runs deterministic and record a corpus of scenarios (saves, simulator state, rendering, scripted UI sessions) that every later change is judged against. The first corpus of nine scenarios is recorded in stage 7.
9. **GZCOM DLL compatibility** ○ The 32-bit build loads unmodified GZCOM DLL plugins the way 1.1.641 does: the plugin folder scan, the enable switch, the framework's start-up order, and the same interface and message ids. Tested first with real DLLs, starting with Maxis's Extra Cheats.
10. **DBPF part 2: data mods in a running city** ○ Prove that data mods behave as they do in the original inside a running city, through the reference corpus, with the Network Addon Mod and a current sc4pac plugin profile. Part 1, file-level checks of the resource layer against mod-shaped packages, is done, and a first common data profile adds no new difference on the standalone build.
11. **Extension interface** ● A versioned, stable C interface for outside projects, with supported entry points at the places DLL mods patch by address today, so mods no longer depend on one executable's layout. Designed together with mod authors. The fixes and features that DLL mods add by patching the game become built in: bug fixes and infrastructure on by default under one "Community fixes" switch, gameplay features on when their DLL is installed, and everything off in faithful mode. The first draft of the interface, the feature inventory and the feature registry are done, and the Network Addon Mod's DLL features and Submenus are built in; wiring the interface comes next.
12. **Modern port (64-bit)** ○ The same source as a 64-bit build on a current C++ standard and toolchain, with a portable platform layer and a modern renderer back end, checked against the recorded corpus.

✓ done · ● in progress · ○ not started
