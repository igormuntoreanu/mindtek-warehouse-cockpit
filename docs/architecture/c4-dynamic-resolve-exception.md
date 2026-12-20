# Dynamic — Resolve a short pick or blocked bin

About one pick in ten raises an exception, at the default exception rate of 0.1. The supervisor can take the missing quantity from another bin that has the product, or ship that quantity short.

Mermaid numbers the arrows in the order below.

```mermaid
C4Dynamic
    title Dynamic diagram - Resolve a pick exception

    Person(supervisor, "Warehouse supervisor", "Clears a short pick or blocked bin")
    Component(cockpit, "Cockpit controller", "JavaScript", "Opens resolve")
    Component(resolve, "Resolve dialog", "JavaScript", "Another bin, or skip")
    Component(presenter, "Presenter", "JavaScript", "Exception and alternatives")
    Component(engine, "Simulation engine", "JavaScript", "Applies the resolution")

    Rel(supervisor, cockpit, "Opens")
    Rel(cockpit, resolve, "Shows dialog")
    Rel(resolve, presenter, "Loads bins")
    Rel(supervisor, resolve, "Chooses")
    Rel(resolve, engine, "Resolves", "resolveException")
    Rel(resolve, cockpit, "Refreshes")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Flow

1. The supervisor opens resolve from the wave detail or from the bin detail.
2. The cockpit controller opens the resolve dialog.
3. The presenter supplies the exception and the bins that can replace it.
4. The first option, when alternatives exist, is to pick from another bin. The other choice skips the quantity.
5. `resolveException` runs that choice. An exception that is no longer open is rejected, and the dialog shows the error.
6. The dialog closes with a toast, and the cockpit refreshes the map, the wave, and the bin.

## Legend

| Shape | Meaning |
| --- | --- |
| Person | The warehouse supervisor |
| Component | A part of the Warehouse Cockpit |
| Numbered arrow | The order of the flow |
