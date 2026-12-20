# Components — Wave workflow

Level 3. The parts used to create a wave, release it, and resolve a short pick or blocked bin. The live floor is on the previous component diagram.

The supervisor works on the cockpit screen. The dialogs call the engine. The presenter supplies the texts and the lists those dialogs show.

```mermaid
C4Component
    title Component diagram for the wave workflow

    Container_Boundary(spa, "Cockpit application") {
        Component(cockpit, "Cockpit controller", "JavaScript", "Opens dialogs and refreshes")
        Component(engine, "Simulation engine", "JavaScript", "Waves and exceptions")
        Component(createWave, "Create wave dialog", "JavaScript", "Deliveries, strategy, preview")
        Component(resolve, "Resolve dialog", "JavaScript", "Another bin, or skip")
        Component(presenter, "Presenter", "JavaScript", "Dialog lists and texts")
    }

    Rel(cockpit, createWave, "Opens")
    Rel(cockpit, resolve, "Opens")
    Rel(cockpit, engine, "Releases")
    Rel(createWave, engine, "Creates")
    Rel(resolve, engine, "Resolves")
    Rel(createWave, presenter, "Reads")
    Rel(resolve, presenter, "Reads")
    Rel(presenter, engine, "Reads state")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Components

| Component | What the supervisor does with it |
| --- | --- |
| Cockpit controller | Opens the dialogs. After a change it refreshes the map, the tiles, and the open wave. Release is confirmed here, then sent to the engine. |
| Create wave dialog | Shows open deliveries and the strategy. The preview counts tasks, duration, and pickers. Create stores a planned wave. |
| Resolve dialog | Offers another bin that has the product, or skips the quantity. |
| Presenter | Builds the delivery list, the preview texts, and the exception details. |
| Simulation engine | `previewWave`, `createWave`, `releaseWave`, and `resolveException`. |

## Legend

| Shape | Meaning |
| --- | --- |
| Container boundary | The cockpit application |
| Component | A part of that application that is not deployed separately |
| Arrow | The direction of the call named on the label |
