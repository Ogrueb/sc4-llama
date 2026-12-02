# Roadmap

Stages, in order. Each stage ends with a check the next one depends on. The full dependency chart is in [DEPENDENCIES.md](DEPENDENCIES.md).

1. **Groundwork** ✓ Headless Ghidra pipeline, type library and GZCOM catalogue, known addresses from open-source DLL mods, class model, delink and relink harness.
2. **DBPF pilot and module** ✓ Decompile the resource layer against a purpose-built test harness to measure method, cost and accuracy, then finish the whole module. ([STATUS.md](STATUS.md#dbpf-resource-layer-complete))
3. **Framework** ✓ Port the RZ and GZ frameworks (memory, strings, COM, messaging, persistence, windowing) and the Windows platform layer and DX7 driver.
4. **Game logic** ● Port the game code from the Mac decompilation. Done by bytes: data and grid types, city and region, game-side rendering, growth and advice, and simulators; occupants are 81%, and audio, Lua and HTML are 80 to 92%. The UI has started. Still to do: tools and agents. The clean 30-day city comparison on the main branch is the check each stage must pass.
5. **Close the gaps** ○ Decompile functions that have no usable Mac source directly from the Windows binary.
6. **Link** ○ Build a standalone executable from the source, with the bundled libraries.
7. **Prove it** ○ Scripted-input scenarios and deterministic save comparison against the original, then a standalone build that passes regression with real cities and common mods.

✓ done · ● in progress · ○ not started
