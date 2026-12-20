# Deployment — Local run

`npm start` serves the same `webapp/` folder with the UI5 CLI at `http://localhost:8086/index.html`. The browser still loads SAPUI5 from `ui5.sap.com`. The simulation runs in the browser tab. Query parameters `wc-seed`, `wc-exceptions`, `wc-speed`, and `wc-paused` set the morning before the engine starts.

```mermaid
C4Deployment
    title Deployment diagram - Local run

    Deployment_Node(device, "Developer device", "Browser") {
        Container(spa, "Warehouse Cockpit", "SAPUI5 1.136", "Runs the screen and the simulation")
        Container_Ext(ui5, "SAPUI5 1.136.23", "JavaScript", "Loaded into this browser tab")
    }

    Deployment_Node(machine, "Developer machine", "UI5 CLI") {
        Container(server, "Local server", "ui5 serve, port 8086", "Serves the webapp folder")
    }

    Deployment_Node(cdn, "SAPUI5 CDN", "ui5.sap.com") {
        Container_Ext(hosted, "SAPUI5 library", "HTTPS", "Source of the UI controls")
    }

    Rel(spa, server, "Loads demo files", "HTTP")
    Rel(spa, ui5, "Uses controls from", "Browser")
    Rel(ui5, hosted, "Downloads", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```

## Legend

| Shape | Meaning |
| --- | --- |
| Deployment node | A device, host, or CDN where software runs or is stored |
| Container | The cockpit running in the browser, or the local server that serves it |
| Container_Ext | SAPUI5, which this demo loads and does not host |
| Arrow | The direction of the load named on the label |
