# How the work depends on itself

What each piece of the work needed, and what it unlocks. Status as of **6 December 2026, 22:00 UTC**. Sizes are machine code still to translate. Arrows run from a piece of work to the work that needs it.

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
    gz["GZ framework: COM, messaging,<br/>persistence, windowing<br/>93%, font engine left"]:::done
    s3d["S3D models<br/>100%"]:::done
    data["Data and grid types<br/>100%"]:::done
    dbpf["DBPF resource module<br/>complete"]:::done
    sim["Simulators<br/>100%"]:::done
    occ["Occupants and lots<br/>94%, 42 KB bound"]:::doing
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
    scen["Scripted-input scenarios"]:::todo
    save["Deterministic save comparison"]:::done
  end

  subgraph L["Link"]
    direction TB
    shells["Replace remaining calls<br/>into the original"]:::todo
    link["Standalone executable"]:::todo
    byte["Byte matching (optional)"]:::todo
  end

  subgraph V["Prove it"]
    direction TB
    run["Runs standalone on Windows"]:::todo
    regress["Regression with real cities"]:::todo
    mods["Mod compatibility"]:::todo
  end

  subgraph A["After the recreation"]
    direction TB
    refprof["Reference profile (32-bit)<br/>and scenario corpus"]:::todo
    gzdll["Unmodified GZCOM DLLs load<br/>(first: Extra Cheats)"]:::todo
    dbpf1["DBPF part 1: file-level checks<br/>against the original"]:::doing
    dbpf2["DBPF part 2: data mods in a<br/>running city (NAM, sc4pac profile)"]:::todo
    abi["Extension interface<br/>first draft done"]:::doing
    builtin["Built-in DLL fixes and features<br/>(Community fixes switch, faithful mode)"]:::todo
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
  link --> run
  scen --> run
  run --> regress
  save --> regress
  regress --> mods
  modmap --> mods
  run --> refprof
  save --> refprof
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
```

Green: done. Yellow: in progress. Grey: not started. Every game-logic stage has been through: the UI and tools are at 100%, agents 99%, occupants 94%. The gap windows have closed, and the EA library code is handled by byte-checked substitutes. What is left before linking is about 130 KB of functions of finished classes still bound to the original, most of it a third-party font engine. Linking has not started; it waits for a planning decision. After the link, two checks open the mod work: unmodified GZCOM DLLs must load as they do in 1.1.641, and data mods must be proven in a running city (DBPF part 2). DBPF part 1, the file-level checks, runs before the link.

The DBPF pilot came first on purpose. It was small, it had a self-contained oracle (the game's own resource loading at start-up), and its cost per KB decided the route. Decompiling everything directly cost more than porting the existing Mac decompilation, so the project switched to porting, with direct decompilation kept for the code the Mac source lacks.
