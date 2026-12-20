# Container — Warehouse Cockpit

Level 2. The deployable pieces. This demo is one browser application. The simulation, the screen, and the sample morning all run inside that one application.

A container is something that can be deployed on its own. SAPUI5 is loaded from SAP at runtime, so it stays outside the boundary. The engine, the presenter, and the floor map are parts of the application. They are drawn on the component diagrams.

```mermaid
C4Container
    title Container diagram for Warehouse Cockpit

    Person(supervisor, "Warehouse supervisor", "Plans waves and watches HM01")
    Container(spa, "Cockpit application", "SAPUI5 1.136", "Page and simulation in the browser")
    System_Ext(sapui5, "SAPUI5", "UI library from ui5.sap.com")
    System_Ext(work, "MindTek Work", "Showcase page for this demo")

    Rel(supervisor, spa, "Uses", "Web browser")
    Rel(spa, sapui5, "Loads UI controls", "HTTPS")
    Rel(spa, work, "Opens from the logo", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Containers

| Container | Technology | Responsibility |
| --- | --- | --- |
| Cockpit application | SAPUI5 1.136 freestyle, Horizon theme | Serves the floor map, the wave workflow, and the in-browser simulation |

There is no API container and no database container. The page does not call a warehouse service. Sample deliveries, bins, docks, and workers are created when the page loads and discarded when it is reloaded.

The published demo is the `webapp/` folder, copied to `https://mindtek-ltd.com/warehouse-cockpit/`. Locally the same folder is served by the UI5 CLI on port 8086.

## Legend

| Shape | Meaning |
| --- | --- |
| Person | A human user |
| Container | A separately deployed application |
| System_Ext | An outside system |
| Arrow | The direction of the action named on the label |
