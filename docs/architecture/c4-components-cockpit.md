# Components — Live floor

Level 3. The parts that keep the floor moving. A component is not deployed on its own. These parts ship together in `webapp/`. Wave creation and exception handling are on the next component diagram, so this one stays readable.

While the morning is live, the cockpit controller advances the engine, asks the presenter for screen data, and updates the floor map.

```mermaid
C4Component
    title Component diagram for the live floor

    Container_Boundary(spa, "Cockpit application") {
        Component(shell, "App shell", "init.js", "Brand bar and component host")
        Component(component, "UI component", "Component.js", "Creates engine, presenter, router")
        Component(cockpit, "Cockpit controller", "JavaScript", "Clock, routes, and refresh")
        Component(views, "Cockpit views", "XML", "Map, tiles, lists, details")
        Component(model, "View model", "JSONModel", "Data the views bind to")
        Component(presenter, "Presenter", "JavaScript", "Formats engine state")
        Component(engine, "Simulation engine", "JavaScript", "HM01 state and clock")
        Component(floorMap, "Floor map", "UI5 control", "SVG floor and selection")
    }

    Rel(shell, component, "Starts")
    Rel(component, engine, "Creates")
    Rel(cockpit, engine, "Ticks")
    Rel(cockpit, presenter, "Reads")
    Rel(presenter, engine, "Reads state")
    Rel(cockpit, model, "Writes")
    Rel(views, model, "Binds")
    Rel(cockpit, floorMap, "Updates")
    Rel(views, floorMap, "Hosts")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Components

| Component | What it does for the floor |
| --- | --- |
| App shell | Draws the MindTek bar and starts the UI component. The logo opens the MindTek Work page. |
| UI component | Builds the engine from the seed, exception rate, speed, and pause settings. Creates the presenter once the texts load, then starts routing. |
| Cockpit controller | Runs the animation loop while the morning is live. Refreshes tiles, the wave list, and the map. Opens a wave, bin, dock, or worker when a route matches. |
| Cockpit views | The Dynamic Page, the map, the side panel, and the detail fragments. |
| View model | Holds clock, KPIs, waves, and the open detail page. |
| Presenter | Turns engine ids and numbers into the texts and map data the screen shows. |
| Simulation engine | Owns HM01. Time moves only when the controller calls `tick`. The same seed repeats the same morning. |
| Floor map | Draws bins, docks, pickers, and forklifts. The renderer writes the HTML frame. The control builds the SVG. |

On startup the engine releases one wave and leaves another planned, then runs a short warm-up so the floor is already busy.

The UI component also creates the presenter and the view model. Those two links are left off the drawing so the live path stays readable.

The clock step is real elapsed time, capped, multiplied by 5 and by the chosen speed of 1, 5, or 10. Pause, or a hidden browser tab, stops the loop.

## Legend

| Shape | Meaning |
| --- | --- |
| Container boundary | The cockpit application |
| Component | A part of that application that is not deployed separately |
| Arrow | The direction of the call named on the label |
