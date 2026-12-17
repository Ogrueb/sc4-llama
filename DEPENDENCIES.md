# How the work depends on itself

What each piece of the work needed, and what it unlocks. Status as of **17 December 2026, 20:15 UTC**. Sizes are machine code still to translate. Arrows run from a piece of work to the work that needs it.

```mermaid
flowchart LR
  classDef done fill:#d8f0d8,stroke:#2e7d32,color:#1b3d1b
  classDef doing fill:#fff1c9,stroke:#b8860b,color:#4a3800
  classDef todo fill:#f2f2f2,stroke:#888,color:#333

  subgraph G["Groundwork"]
    direction TB
    ghidra["Headless Ghidra pipeline"]:::done
    types["Type library, GZCOM ids<br/>(gzcom-dll, Scion)"]:::done
    addrs["Known addresses from<br/>open-source DLL mods"]:::done
    measure["Function boundaries,<br/>library split"]:::done
    classes["Class model<br/>(vtables, RTTI, interfaces)"]:::done
    delink["Delink and relink harness<br/>(swap functions into the original)"]:::done
    dx7ref["DX7 reference renderer"]:::done
    modmap["Structure of major mods<br/>(NAM, CAM, DLL plugins)"]:::done
  end

  subgraph M["Method"]
    direction TB
    dbpfpilot["DBPF pilot: spec, oracle,<br/>direct decompilation"]:::done
    descai4["Reuse DeSCAi4<br/>(Mac decompilation, GPL-3.0)"]:::done
    addrmap["Map Mac functions to<br/>Windows addresses (+ OpenSC4)"]:::done
    verify["Per-class swap and<br/>full-relink tests"]:::done
    citytest["City test: load, simulate 30 days, save"]:::done
    baseline["Clean 30-day comparison<br/>on the main branch"]:::done
    libs["Bundled libraries matched<br/>to upstream (Lua, zlib, png, jpeg)"]:::done
    seh["Structured exception<br/>handling support"]:::done
  end

  subgraph P["Port from the Mac source"]
    direction TB
    plat["Windows platform layer<br/>100%"]:::done
    dx7["DX7 render driver<br/>100%"]:::done
    rz["RZ runtime<br/>100%"]:::done
    gz["GZ framework: COM, messaging,<br/>persistence, windowing<br/>100%, FreeType for fonts"]:::done
    s3d["S3D models<br/>100%"]:::done
    data["Data and grid types<br/>100%"]:::done
    dbpf["DBPF resource module<br/>complete"]:::done
    sim["Simulators<br/>100%"]:::done
    occ["Occupants and lots<br/>100%"]:::done
    ui["UI, dialogs, advisors<br/>100%"]:::done
    rend["Game rendering<br/>100%"]:::done
    agent["Agents<br/>99%"]:::done
    rest["Growth, advice, other<br/>100%"]:::done
    tool["Tools, terrain, query<br/>100%"]:::done
    city["City, region, app, save<br/>100%"]:::done
    audio["Audio engine, game audio<br/>100%"]:::done
    lua["Lua wrappers, HTML renderer<br/>100%"]:::done
    unmapped["Code no class owned<br/>gap windows closed"]:::done
  end

  subgraph X["Close the gaps"]
    direction TB
    ppc["Names from the PowerPC Mac build<br/>~3,100 functions"]:::done
    decomp["Decompile what the Mac<br/>source lacks, inside the gaps"]:::done
    scen["Scripted-input scenarios<br/>recorded"]:::done
    save["Deterministic save comparison"]:::done
  end

  subgraph L["Link"]
    direction TB
    shells["Replace remaining calls<br/>into the original"]:::done
    link["Standalone executable<br/>links, boots, runs 30 days"]:::done
    byte["Byte matching<br/>pilot done, not pursued"]:::done
  end

  subgraph V["Prove it"]
    direction TB
    match["Matches the relinked build<br/>frames and saves"]:::done
    cities["Seven cities<br/>no difference of its own"]:::done
    corpus["Scenario corpus<br/>all 9 run to the end"]:::done
    orig["Matches the original<br/>tick by tick, all 10 scenarios"]:::done
    common["Common data and DLL mods<br/>load, no new differences"]:::done
    fast["Fast relinks,<br/>parallel game runs"]:::done
    win["Runs on Windows itself<br/>runs repeat there"]:::done
    regress["Regression against<br/>known game faults"]:::done
    mods["Mod compatibility<br/>all mods on hand pass, CAM too"]:::done
  end

  subgraph A["After the recreation"]
    direction TB
    refprof["Reference profile (32-bit)<br/>frozen from the corpus"]:::done
    gzdll["Unmodified GZCOM DLLs load<br/>as on 1.1.641"]:::done
    dbpf1["DBPF part 1: file-level checks<br/>against mod-shaped packages"]:::done
    dbpf2["DBPF part 2: data mods in a<br/>running city, saves, UI files"]:::done
    abi["Extension interface<br/>wired: 34 hooks, Mod Options"]:::done
    builtin["Built-in DLL fixes and features<br/>(Community fixes switch, faithful mode)<br/>built in, running on the hooks"]:::done
  end

  subgraph W["Modern port (64-bit), 1.0"]
    direction TB
    ptr["Pointer-width cleanup<br/>every file passes the check build"]:::done
    build64["64-bit build<br/>links and boots"]:::done
    city64["64-bit build on main:<br/>all 10 scenarios run, Windows 11"]:::done
    ownrt["Runtime: current C runtime,<br/>STLport kept for 1.0"]:::doing
    sdl["SDL3 platform layer<br/>own window; default at 64 bits,<br/>audio, window, clipboard checked"]:::done
    vk["scvk Vulkan renderer<br/>default at 64 bits;<br/>tighter threshold to come"]:::doing
    rule["Save identifier table"]:::done
    fprule["Float rule applied<br/>across the game"]:::done
    reach["Wider test reach: 63% of functions,<br/>play-test, one check command"]:::done
    saves["Community cities sourced<br/>for testing"]:::done
    reach2["More coverage with<br/>community cities and sound:<br/>about 66%"]:::done
    review["Reviews against an independent<br/>decompilation: about 90 fixes"]:::done
    pass64["64-bit pass: sanitizers, fuzzing,<br/>save exchange, Windows 11;<br/>ticks match 32 in 8 of 10"]:::done
    guards["Crash guards (64-bit only),<br/>emergency save"]:::done
    mods64["Built-in mods at 64 bits:<br/>NAM, Submenus, CAM match 32"]:::done
  end

  subgraph I["1.0 release"]
    direction TB
    playtest["In-depth play-test<br/>by the project owner<br/>(last stage before 1.0)"]:::doing
    installer["Installer: builds on the player's PC<br/>with their own copy, GOG or Steam 1.1.641;<br/>ships the 64-bit build"]:::doing
  end

  subgraph Z["After 1.0: compatibility"]
    direction TB
    otherexe["Other 1.1.641 releases"]:::todo
    datasrc["Game data from source"]:::todo
    linux["Native Linux build<br/>(Windows object layout)"]:::todo
    itanium["Linux object layout<br/>(optional)"]:::todo
    binary["Ready-built binary"]:::todo
    libcxx["Containers on libc++"]:::todo
    hidpi["City rendered at true<br/>high-DPI resolution<br/>(1.0: render scale)"]:::todo
  end

  ghidra --> measure
  addrs --> measure
  types --> classes
  measure --> classes
  measure --> delink
  classes --> dbpfpilot
  delink --> dbpfpilot
  dbpfpilot -- "cost per KB made reuse the cheaper route" --> descai4
  descai4 --> addrmap
  delink --> verify
  addrmap --> rz
  rz --> gz
  gz --> dbpf
  gz --> data
  data --> city
  city --> rend
  city --> rest
  citytest --> baseline
  baseline --> sim
  baseline --> occ
  baseline --> ui
  baseline --> agent
  baseline --> tool
  gz --> sim
  gz --> occ
  gz --> ui
  gz --> s3d
  s3d --> rend
  gz --> agent
  gz --> tool
  gz --> lua
  dx7ref --> dx7
  dx7 --> rend
  plat --> audio
  addrmap --> unmapped
  verify --> P
  ppc --> decomp
  unmapped --> decomp
  P --> shells
  decomp --> shells
  shells --> link
  delink --> link
  libs --> link
  seh --> link
  citytest --> scen
  citytest --> save
  link --> byte
  link --> match
  save --> match
  match --> cities
  match --> corpus
  scen --> corpus
  match --> common
  modmap --> common
  corpus --> fast
  link --> win
  corpus --> regress
  cities --> regress
  win --> regress
  regress --> mods
  common --> mods
  modmap --> mods
  corpus --> refprof
  fast --> refprof
  link --> gzdll
  types --> gzdll
  gzdll --> mods
  dbpf --> dbpf1
  dbpf1 --> dbpf2
  refprof --> dbpf2
  dbpf2 --> mods
  modmap --> abi
  gzdll --> abi
  abi --> builtin
  mods --> builtin
  common --> builtin
  cities --> orig
  orig --> regress
  link --> ptr
  link --> ownrt
  plat --> sdl
  sdl --> vk
  dx7 --> vk
  orig --> rule
  refprof --> pass64
  regress --> pass64
  ptr --> build64
  build64 --> city64
  city64 --> pass64
  ownrt --> pass64
  vk --> pass64
  rule --> pass64
  rule --> fprule
  fprule --> pass64
  corpus --> reach
  reach --> saves
  saves --> reach2
  reach2 --> pass64
  review --> pass64
  pass64 --> guards
  guards --> playtest
  pass64 --> playtest
  playtest --> installer
  builtin --> mods64
  mods --> mods64
  mods64 --> installer
  installer --> otherexe
  otherexe --> datasrc
  datasrc --> linux
  datasrc --> binary
  linux --> itanium
  ownrt --> libcxx
  installer --> hidpi
```

Green: done. Yellow: in progress. Grey: not started. Every game-logic area is done, and the third-party font engine is replaced by FreeType. The standalone executable links with nothing taken from the original, boots, and runs the 30-day test city. It now matches the relinked build in frames and saves, runs seven cities, and runs all nine recorded scenarios to the end; saves of four of the seven cities now match the original game's; common data and DLL mods load on it with no new differences. Regression against known game faults passes. Stage 7 is done: on Windows itself the simulation matches the original in all ten scenarios, and every mod on hand passes. Byte matching was piloted and is not pursued. Unmodified GZCOM DLLs already load as they do in 1.1.641, and data mods behave as in the original in a running city (DBPF part 2). Work on the 64-bit port, version 1.0 for Windows x64, is under way: pointer-width cleanup is done, the float rule is applied, and the 64-bit build is on the main branch, runs all ten scenarios, runs on Windows 11, matches the 32-bit reference tick by tick in eight of them and guards against crashes; the installer ships it; mod runs at 64 bits match 32 bits. The last stage before a 1.0 is drafted, an in-depth play-test by the project owner, started on 17 December; a tighter Vulkan frame threshold is still to come. 1.0 keeps the game's STLport; 1.0 is planned as an installer that builds with the player's own copy of the game. A compatibility stage follows: other releases of 1.1.641, then game data from source, which a ready-built binary or a native Linux build would need; libc++ also comes after 1.0. The reference profile is frozen. DBPF part 1, the extension interface draft and the built-in feature registry are already done, and the Network Addon Mod's DLL features and Submenus are built in.

The DBPF pilot came first on purpose. It was small, it had a self-contained oracle (the game's own resource loading at start-up), and its cost per KB decided the route. Decompiling everything directly cost more than porting the existing Mac decompilation, so the project switched to porting, with direct decompilation kept for the code the Mac source lacks.
