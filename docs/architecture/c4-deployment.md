# Deployment — Published demo

The published demo is static files. The browser downloads `webapp/` from the MindTek site and then loads SAPUI5 from SAP. The simulation runs in that browser tab. Nothing is stored on a server.

The live address is `https://mindtek-ltd.com/warehouse-cockpit/`. The MindTek site workflow copies this repository's `webapp/` folder into the site. This repository also has a GitHub Pages workflow that uploads `webapp/` when `main` changes.

```mermaid
C4Deployment
    title Deployment diagram - Published demo

    Deployment_Node(device, "Supervisor device", "Browser") {
        Container(spa, "Warehouse Cockpit", "SAPUI5 1.136", "Runs the screen and the simulation")
        Container_Ext(ui5, "SAPUI5 1.136.23", "JavaScript", "Loaded into this browser tab")
    }

    Deployment_Node(site, "MindTek site", "GitHub Pages") {
        Container(files, "webapp files", "Static files", "HTML, views, and scripts")
    }

    Deployment_Node(cdn, "SAPUI5 CDN", "ui5.sap.com") {
        Container_Ext(hosted, "SAPUI5 library", "HTTPS", "Source of the UI controls")
    }

    Rel(spa, files, "Loads demo files", "HTTPS")
    Rel(spa, ui5, "Uses controls from", "Browser")
    Rel(ui5, hosted, "Downloads", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Legend

| Shape | Meaning |
| --- | --- |
| Deployment node | A device, host, or CDN where software runs or is stored |
| Container | The cockpit running in the browser, or the static files that make it up |
| Container_Ext | SAPUI5, which this demo loads and does not host |
| Arrow | The direction of the load named on the label |
