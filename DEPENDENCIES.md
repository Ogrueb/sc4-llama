# How the work depends on itself

What each piece of the work needed, and what it unlocks. Status as of **9 December 2026, 04:40 UTC**. Sizes are machine code still to translate. Arrows run from a piece of work to the work that needs it.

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
    scen["Scripted-input scenarios<br/>first set recorded"]:::doing
    save["Deterministic save comparison"]:::done
  end

  subgraph L["Link"]
    direction TB
    shells["Replace remaining calls<br/>into the original"]:::done
    link["Standalone executable<br/>links, boots, runs 30 days"]:::done
    byte["Byte matching (optional)"]:::todo
  end

  subgraph V["Prove it"]
    direction TB
    run["Runs standalone<br/>frames and saves being compared"]:::doing
    regress["Regression with real cities"]:::todo
    mods["Mod compatibility"]:::todo
  end

  subgraph A["After the recreation"]
    direction TB
    refprof["Reference profile (32-bit)<br/>and scenario corpus"]:::todo
    gzdll["Unmodified GZCOM DLLs load<br/>(first: Extra Cheats)"]:::todo
    dbpf1["DBPF part 1: file-level checks<br/>against mod-shaped packages"]:::done
    dbpf2["DBPF part 2: data mods in a<br/>running city (NAM, sc4pac profile)"]:::todo
    abi["Extension interface<br/>first draft done"]:::doing
    builtin["Built-in DLL fixes and features<br/>(Community fixes switch, faithful mode)<br/>registry done"]:::doing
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

Green: done. Yellow: in progress. Grey: not started. Every game-logic area is done, and the third-party font engine is replaced by FreeType. The standalone executable links with nothing taken from the original, boots, and runs the 30-day test city; its frames and saves are now being compared with the relinked build. Next, two checks open the mod work: unmodified GZCOM DLLs must load as they do in 1.1.641, and data mods must be proven in a running city (DBPF part 2). DBPF part 1, the extension interface draft and the built-in feature registry are already done.

The DBPF pilot came first on purpose. It was small, it had a self-contained oracle (the game's own resource loading at start-up), and its cost per KB decided the route. Decompiling everything directly cost more than porting the existing Mac decompilation, so the project switched to porting, with direct decompilation kept for the code the Mac source lacks.
