# System Context — Warehouse Cockpit

Level 1. Who uses the cockpit, and which outside systems it depends on.

The Warehouse Cockpit is a demonstration of a warehouse floor. A supervisor watches HM01 in Zürich, plans a pick wave, releases it, and follows the pickers on a live map. The morning is fictional sample data held in the browser. There is no warehouse system, ERP, or database behind the screen. HM02 and HM03 appear in the warehouse list and are marked not connected.

```mermaid
C4Context
    title System Context diagram for Warehouse Cockpit

    Person(supervisor, "Warehouse supervisor", "Plans waves and watches the HM01 floor")
    System(cockpit, "Warehouse Cockpit", "Floor map and pick-wave desk for HM01")
    System_Ext(sapui5, "SAPUI5", "UI library loaded from ui5.sap.com")
    System_Ext(work, "MindTek Work", "Showcase page that links to this demo")

    Rel(supervisor, cockpit, "Uses", "Web browser")
    Rel(cockpit, sapui5, "Loads UI controls", "HTTPS")
    Rel(cockpit, work, "Opens from the logo", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## What this means

| Concern | In this demo |
| --- | --- |
| Who uses it | A warehouse supervisor, on desktop, tablet, or phone |
| What the warehouse is | HM01, Zürich Distribution Centre, Helvetia Motion AG |
| Where the stock and waves live | In the browser, for this page only |
| What is real | The screen, the wave workflow, and the floor map |
| What is not connected | Other warehouses, and any live warehouse or ERP system |

Opening the page starts a seeded morning. Reloading restores that morning. A message strip says the data is sample data and changes are not saved.

## Legend

| Shape | Meaning |
| --- | --- |
| Person | A human user of the system |
| System | The software this diagram is about |
| System_Ext | Software this demo depends on and does not own |
| Arrow | The direction of the action named on the label |
