# How the work depends on itself

What each piece of the work needed, and what it unlocks. Status as of **27 November 2026, 06:55 UTC**. Sizes are machine code still to translate. Arrows run from a piece of work to the work that needs it.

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
    gz["GZ framework: COM, messaging,<br/>persistence, windowing<br/>100%"]:::done
    s3d["S3D models<br/>100%"]:::done
    data["Data and grid types<br/>100%"]:::done
    dbpf["DBPF resource module<br/>complete"]:::done
    sim["Simulators<br/>21%, 561 KB left"]:::doing
    occ["Occupants and lots<br/>18%, 522 KB left"]:::doing
    ui["UI, dialogs, advisors<br/>429 KB"]:::todo
    rend["Game rendering<br/>100%"]:::done
    agent["Agents<br/>216 KB"]:::todo
    rest["Growth, advice, other<br/>100%"]:::done
    tool["Tools, terrain, query<br/>191 KB"]:::todo
    city["City, region, app, save<br/>100%"]:::done
    audio["Audio engine, game audio<br/>88 to 92%, 14 KB left"]:::doing
    lua["Lua wrappers, HTML renderer<br/>80 to 92%, 8 KB left"]:::doing
    unmapped["Mac source with no<br/>Windows address yet, ~520 KB"]:::todo
  end

  subgraph X["Close the gaps"]
    direction TB
    ppc["Names from the PowerPC Mac build<br/>~3,100 functions"]:::todo
    decomp["Decompile what the Mac<br/>source lacks, ~1,330 KB"]:::todo
    scen["Scripted-input scenarios"]:::todo
    save["Deterministic save comparison"]:::todo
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
```

Green: done. Yellow: in progress. Grey: not started. The city comparison on the main branch is clean again. Simulators, at about a fifth done, are the stage now under way; occupants are paused at a similar share, and the UI, tools and agents follow.

The DBPF pilot came first on purpose. It was small, it had a self-contained oracle (the game's own resource loading at start-up), and its cost per KB decided the route. Decompiling everything directly cost more than porting the existing Mac decompilation, so the project switched to porting, with direct decompilation kept for the code the Mac source lacks.
