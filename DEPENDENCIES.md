# How the work depends on itself

What each piece of the work needed, and what it unlocks. Status as of **17 November 2026, 18:30 UTC**. Sizes are machine code still to translate. Arrows run from a piece of work to the work that needs it.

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
    citytest["City test: load, simulate, save<br/>(fault after day 5 open)"]:::doing
    libs["Bundled libraries matched<br/>to upstream (Lua, zlib, png, jpeg)"]:::done
    seh["Structured exception<br/>handling support"]:::done
  end

  subgraph P["Port from the Mac source"]
    direction TB
    plat["Windows platform layer<br/>100%"]:::done
    dx7["DX7 render driver<br/>93%, 3 KB left"]:::doing
    rz["RZ runtime<br/>56%, 57 KB left"]:::doing
    gz["GZ framework: COM, messaging,<br/>persistence, windowing<br/>44%, 391 KB left"]:::doing
    dbpf["DBPF resource module<br/>complete"]:::done
    sim["Simulators<br/>21%, 558 KB left"]:::doing
    occ["Occupants and lots<br/>18%, 511 KB left"]:::doing
    ui["UI, dialogs, advisors<br/>422 KB"]:::todo
    rend["Game rendering, S3D models<br/>264 KB"]:::todo
    agent["Agents<br/>216 KB"]:::todo
    rest["Growth, data, advice, grid<br/>195 KB"]:::todo
    tool["Tools, terrain, query<br/>191 KB"]:::todo
    city["City, region, app, save<br/>152 KB"]:::todo
    audio["Audio engine and sound back end<br/>114 KB + ~240 functions"]:::todo
    lua["Lua wrappers, HTML renderer<br/>58 KB"]:::todo
    unmapped["Mac source with no<br/>Windows address yet, ~865 KB"]:::todo
  end

  subgraph X["Close the gaps"]
    direction TB
    ppc["Names from the PowerPC Mac build<br/>~3,100 functions"]:::todo
    decomp["Decompile what the Mac<br/>source lacks, ~1,245 KB"]:::todo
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
  gz --> sim
  gz --> occ
  gz --> ui
  gz --> rend
  gz --> agent
  gz --> rest
  gz --> tool
  gz --> city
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

Green: done. Yellow: in progress. Grey: not started.

The DBPF pilot came first on purpose. It was small, it had a self-contained oracle (the game's own resource loading at start-up), and its cost per KB decided the route. Decompiling everything directly cost more than porting the existing Mac decompilation, so the project switched to porting, with direct decompilation kept for the code the Mac source lacks.
