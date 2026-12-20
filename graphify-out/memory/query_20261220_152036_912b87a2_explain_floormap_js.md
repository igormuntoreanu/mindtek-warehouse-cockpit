---
type: "explain"
date: "2026-12-20T15:20:36.857136+00:00"
question: "Explain FloorMap.js"
contributor: "graphify"
outcome: "useful"
source_nodes: ["FloorMap.js"]
---

# Q: Explain FloorMap.js

## Answer

FloorMap.js is the custom floor-map control. Its file node connects only to svg, setClass, setAttr, round and a call to _applyLayers. The floor-map query shows setBins/setDocks/setWorkers, zoomIn/zoomOut/fitToScreen, layers, tooltips, pointer selection, and arrow-key navigation among methods inside the file. No graph edge ties FloorMap.js to a controller or to Engine().

## Outcome

- Signal: useful

## Source Nodes

- FloorMap.js