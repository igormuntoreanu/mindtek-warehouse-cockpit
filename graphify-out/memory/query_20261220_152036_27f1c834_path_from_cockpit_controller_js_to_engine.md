---
type: "path_query"
date: "2026-12-20T15:20:36.671323+00:00"
question: "Path from Cockpit.controller.js to Engine()"
contributor: "graphify"
outcome: "useful"
source_nodes: ["Cockpit.controller.js", "Engine()"]
---

# Q: Path from Cockpit.controller.js to Engine()

## Answer

Directed and undirected graphify path both found no path between Cockpit.controller.js and Engine(). The same isolation holds for FloorMap.js, CreateWaveDialog.js to previewWave, Presenter.js to Engine(), and Live floor map to FloorMap.js. The graph does not connect the UI controllers to the simulation or the map control.

## Outcome

- Signal: useful

## Source Nodes

- Cockpit.controller.js
- Engine()