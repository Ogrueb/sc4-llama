# Roadmap

Stages, in order. Each stage ends with a check the next one depends on. The full dependency chart is in [DEPENDENCIES.md](DEPENDENCIES.md).

1. **Groundwork** ✓ Headless Ghidra pipeline, type library and GZCOM catalogue, known addresses from open-source DLL mods, class model, delink and relink harness.
2. **DBPF pilot and module** ✓ Decompile the resource layer against a purpose-built test harness to measure method, cost and accuracy, then finish the whole module. ([STATUS.md](STATUS.md#dbpf-resource-layer-complete))
3. **Framework** ✓ Port the RZ and GZ frameworks (memory, strings, COM, messaging, persistence, windowing) and the Windows platform layer and DX7 driver.
4. **Game logic** ✓ Port the game code from the Mac decompilation. Every area is done by bytes; the last functions of finished classes that ran as the original are translated, and the third-party font engine is replaced by FreeType. The 30-day city comparison on the main branch is the check each stage passed.
5. **Close the gaps** ✓ Port or decompile the code no class owns, area by area in small windows. Every window has closed; the EA library code (image codecs, movie and MPEG audio decoders) is replaced by the project's own substitutes, checked byte for byte against the original.
6. **Link** ✓ Build a standalone executable from the source, with the bundled libraries. Done 9 December: it links with nothing taken from the original, boots and runs the 30-day test city.
7. **Prove it** ● Scripted-input scenarios and deterministic save comparison against the original, then a standalone build that passes regression with real cities and common mods. Done so far: the standalone build matches the relinked one in frames and saves; seven cities run and save with no difference of its own; all nine recorded scenarios run to the end; common data and DLL mods load with no new differences. Under way: the remaining save differences against the original game itself (four of seven cities now match it). Left: mods under scripted input, regression against known game faults, and a run on Windows itself.

After the recreation, the code stays C++ and one source tree is built in two ways:

8. **Reference profile (32-bit)** ○ Keep the faithful 32-bit rebuild as a permanent build profile that stays checkable against the original. Make runs deterministic and record a corpus of scenarios (saves, simulator state, rendering, scripted UI sessions) that every later change is judged against. The first corpus of nine scenarios is recorded in stage 7.
9. **GZCOM DLL compatibility** ✓ The 32-bit build loads unmodified GZCOM DLL plugins the way 1.1.641 does: the plugin folder scan, the enable switch, the framework's start-up order, and the same interface and message ids. Checked on 10 December with a probe DLL and six common DLL mods side by side: load order, the enable switch, framework hooks and services match 1.1.641, apart from a few explained differences.
10. **DBPF part 2: data mods in a running city** ● Prove that data mods behave as they do in the original inside a running city, through the reference corpus, with the Network Addon Mod and a current sc4pac plugin profile. Part 1, file-level checks of the resource layer against mod-shaped packages, is done, and a first common data profile adds no new difference on the standalone build.
11. **Extension interface** ● A versioned, stable C interface for outside projects, with supported entry points at the places DLL mods patch by address today, so mods no longer depend on one executable's layout. Designed together with mod authors. The fixes and features that DLL mods add by patching the game become built in: bug fixes and infrastructure on by default under one "Community fixes" switch, gameplay features on when their DLL is installed, and everything off in faithful mode. The first draft of the interface, the feature inventory and the feature registry are done, and the Network Addon Mod's DLL features, Submenus, community bug fixes and small DLL features are built in; the Query UI Hooks family, More Building Styles, Lua Extensions and Adaptive Lots are under way, and wiring the interface comes next.
12. **Modern port (64-bit), version 1.0** ○ The same source as a 64-bit build on a current C++ standard and toolchain, checked against the recorded corpus. The work, sized against today's source:
    - **Pointer-width cleanup** across the whole port (about 5,500 KB of translated code), with layout pins kept only in the reference profile.
    - **Own runtime** in place of the kept STLport and C runtime code (about 250 KB).
    - **Portable platform layer** on SDL3 (window, input, audio) behind the existing seams, in place of the Windows layer (about 150 KB).
    - **Vulkan renderer**: scvk, an open-source Vulkan back end, built in-tree, moved to 64-bit and the SDL3 window, as the default renderer; the ported DX7 driver stays the reference.
    - **Saves and floating point**: a table for identifiers that change width, and a rule for which 32-bit and 64-bit float results must match.
    - **Proof**: the corpus passes on the 64-bit build, clean under address and undefined-behaviour sanitizers and fuzzing, with rendered frames within a set threshold of the DX7 reference.

✓ done · ● in progress · ○ not started
