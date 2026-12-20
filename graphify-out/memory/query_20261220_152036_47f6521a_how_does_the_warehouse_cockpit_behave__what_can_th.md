---
type: "query"
date: "2026-12-20T15:20:36.576844+00:00"
question: "How does the Warehouse Cockpit behave: what can the user do, how do navigation and the floor map work, and how do the main views and controllers connect?"
contributor: "graphify"
outcome: "useful"
source_nodes: ["Warehouse Cockpit", "Engine()", "FloorMap.js", "Cockpit.controller.js", "Pick-wave workflow", "Live floor map"]
---

# Q: How does the Warehouse Cockpit behave: what can the user do, how do navigation and the floor map work, and how do the main views and controllers connect?

## Answer

Expanded from original query via vocab: [warehouse, cockpit, wave, tiles, create, release, resolve, floor, map, bins, docks, workers] plus floor-map and routing expansions. Graph query reached Engine preview/create/release/resolve, FloorMap zoom/layers/tooltip/keyboard, and manifest routing target cockpit. Controllers Cockpit.controller.js, CreateWaveDialog.js, ResolveDialog.js, Presenter.js and init.js are degree-0 or near-isolated. No path connects Cockpit.controller.js to Engine() or FloorMap.js. callers rg found controller calls the graph has no edge for.

## Outcome

- Signal: useful

## Source Nodes

- Warehouse Cockpit
- Engine()
- FloorMap.js
- Cockpit.controller.js
- Pick-wave workflow
- Live floor map