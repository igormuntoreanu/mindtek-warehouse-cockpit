# Dynamic — Release a pick wave

Release is the moment the planned wave becomes floor work. The engine assigns pickers, and the map, tiles, and activity log follow the work.

Mermaid numbers the arrows in the order below.

```mermaid
C4Dynamic
    title Dynamic diagram - Release a pick wave

    Person(supervisor, "Warehouse supervisor", "Confirms a planned wave")
    Component(cockpit, "Cockpit controller", "JavaScript", "Confirms and refreshes")
    Component(engine, "Simulation engine", "JavaScript", "Assigns pickers")
    Component(presenter, "Presenter", "JavaScript", "Names pickers and formats data")
    Component(floorMap, "Floor map", "UI5 control", "Shows pickers on routes")

    Rel(supervisor, cockpit, "Confirms")
    Rel(cockpit, engine, "Releases", "releaseWave")
    Rel(cockpit, presenter, "Names pickers")
    Rel(cockpit, presenter, "Reads floor")
    Rel(cockpit, floorMap, "Updates")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Flow

1. From the wave page the supervisor chooses release. The cockpit asks for confirmation with the wave id, the task count, and the pickers needed. Cancel leaves the wave planned.
2. `releaseWave` accepts only a planned wave. It prefers idle pickers, then pickers with the shortest queues, splits the open tasks, and marks the wave released.
3. A toast names the wave, the task count, and the pickers.
4. The controller refreshes from the presenter: clock and tiles on the slower cycle, bins and docks on the map cycle, workers on each frame while the morning is live.
5. The floor map shows the assigned pickers walking their routes.

## Legend

| Shape | Meaning |
| --- | --- |
| Person | The warehouse supervisor |
| Component | A part of the Warehouse Cockpit |
| Numbered arrow | The order of the flow |
