# Dynamic — Create a pick wave

A planned wave is a batch of picks the supervisor has checked and has not yet released. The floor does not start this wave until release.

Mermaid numbers the arrows in the order below.

```mermaid
C4Dynamic
    title Dynamic diagram - Create a pick wave

    Person(supervisor, "Warehouse supervisor", "Chooses deliveries and a strategy")
    Component(cockpit, "Cockpit controller", "JavaScript", "Opens the dialog")
    Component(createWave, "Create wave dialog", "JavaScript", "Selection and preview")
    Component(presenter, "Presenter", "JavaScript", "Deliveries and preview texts")
    Component(engine, "Simulation engine", "JavaScript", "Preview and planned wave")

    Rel(supervisor, cockpit, "Opens")
    Rel(cockpit, createWave, "Shows dialog")
    Rel(createWave, presenter, "Loads list")
    Rel(createWave, engine, "Previews", "previewWave")
    Rel(supervisor, createWave, "Confirms")
    Rel(createWave, engine, "Creates", "createWave")
    Rel(createWave, cockpit, "Opens wave")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Flow

1. The supervisor opens **Create wave**. Deliveries already selected can be passed in.
2. The cockpit controller opens the dialog.
3. The dialog asks the presenter for open deliveries and defaults the strategy to due time.
4. Each change of selection or strategy calls `previewWave`. The preview counts tasks, units, duration, and pickers needed. An empty selection is an error. Short stock is a warning.
5. Create stays disabled while the preview has an error.
6. `createWave` builds the preview again. If it has an error, the dialog shows that error. Otherwise the engine stores a planned wave.
7. The dialog closes, the screen refreshes, and the new wave opens in the side panel. Pickers are not assigned yet.

## Legend

| Shape | Meaning |
| --- | --- |
| Person | The warehouse supervisor |
| Component | A part of the Warehouse Cockpit |
| Numbered arrow | The order of the flow |
