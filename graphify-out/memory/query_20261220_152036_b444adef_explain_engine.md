---
type: "explain"
date: "2026-12-20T15:20:36.765853+00:00"
question: "Explain Engine()"
contributor: "graphify"
outcome: "useful"
source_nodes: ["Engine()"]
---

# Q: Explain Engine()

## Answer

Engine() at webapp/sim/Engine.js L85 is the god node (degree 54). It owns previewWave, createWave, releaseWave, resolveException, tick, picker and forklift stepping, KPI getters, and event emit/log. All 54 connections stay inside Engine.js. Bootstrap creates and releases an initial wave. The graph does not show which view or controller calls these methods.

## Outcome

- Signal: useful

## Source Nodes

- Engine()