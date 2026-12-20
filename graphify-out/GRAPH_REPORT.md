# Graph Report - mindtek-warehouse-cockpit  (2026-12-20)

## Corpus Check
- Corpus is ~21,507 words - fits in a single context window. You may not need a graph.

## Summary
- 374 nodes · 507 edges · 38 communities (17 shown, 21 thin omitted)
- Extraction: 95% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 22 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Warehouse Simulation Engine
- UI5 Manifest Configuration
- App Docs and Bootstrap
- Floor Map Rendering
- NPM Package Scripts
- UI5 YAML Config
- Pages Workflow Triggers
- Pages Build and Deploy
- Manifest Routing
- Test Runner Scripts
- Screenshot Script
- Seed Data Builders
- Manifest App Metadata
- Warehouse Layout Geometry
- Demo Data Query Params
- Large Favicon Artwork
- Floor Map SVG Build
- Small Favicon Artwork
- Floor Map Renderer
- Seeded Random Generator

## God Nodes (most connected - your core abstractions)
1. `Engine()` - 54 edges
2. `Warehouse Cockpit` - 13 edges
3. `config` - 8 edges
4. `sap.app` - 7 edges
5. `sap.ui5` - 7 edges
6. `create()` - 7 edges
7. `SAP UI bootstrap` - 7 edges
8. `main()` - 6 edges
9. `svg()` - 6 edges
10. `libs` - 6 edges

## Surprising Connections (you probably didn't know these)
- `mindtek/warehouse/cockpit/test/integration/AllJourneys` --conceptually_related_to--> `Pick-wave workflow`  [AMBIGUOUS]
  webapp/test/integration/opaTest.qunit.html → README.md
- `Warehouse Cockpit` --references--> `Warehouse Cockpit HTML shell`  [INFERRED]
  README.md → webapp/index.html
- `SAPUI5 1.136` --shares_data_with--> `SAPUI5 1.136.23 core`  [INFERRED]
  README.md → webapp/index.html
- `Horizon theme` --shares_data_with--> `sap_horizon theme`  [INFERRED]
  README.md → webapp/index.html
- `QUnit engine tests` --references--> `Warehouse Cockpit unit tests`  [INFERRED]
  README.md → webapp/test/unit/unitTests.qunit.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Pick-wave create, preview, release and watch** — readme_pick_wave_workflow, readme_create_wave, readme_wave_strategy, readme_opa_wave_release_journey [EXTRACTED 1.00]
- **SAPUI5 Horizon bootstrap across app and test pages** — webapp_index_sap_ui_bootstrap, webapp_test_integration_opatest_qunit_sap_ui_bootstrap, webapp_test_unit_unittests_qunit_sap_ui_bootstrap [INFERRED 0.95]
- **Publishing Warehouse Cockpit on the MindTek site** — readme_mindtek_site, readme_github_pages_workflow, github_workflows_pages, readme_portfolio_controller, readme_i18n_portfolio_description, readme_mindtek_work_page_patch [EXTRACTED 1.00]
- **Favicon Icon Composition** — webapp_img_favicon_180x180_app_icon, webapp_img_favicon_180x180_blue_tile, webapp_img_favicon_180x180_geometric_brand_mark [EXTRACTED 1.00]
- **Favicon visual composition** — webapp_img_favicon_32x32_peak_mark, webapp_img_favicon_32x32_numeral_7, webapp_img_favicon_32x32_cyan_gradient, webapp_img_favicon_32x32_navy_outline [EXTRACTED 1.00]

## Communities (38 total, 21 thin omitted)

### Community 0 - "Warehouse Simulation Engine"
Cohesion: 0.08
Nodes (5): compareLocation(), Engine(), pad4(), pickSeconds(), splitEvenly()

### Community 1 - "UI5 Manifest Configuration"
Cohesion: 0.05
Nodes (37): minUI5Version, compact, cozy, libs, minUI5Version@1.136.0, desktop, phone, tablet (+29 more)

### Community 2 - "App Docs and Bootstrap"
Cohesion: 0.07
Nodes (37): Create wave, Live floor map, Helvetia Motion AG, HM01 – Zürich Distribution Centre, Horizon theme, portfolioFreestyleDescription i18n, Local app on port 8086, MindTek showcase apps (+29 more)

### Community 3 - "Floor Map Rendering"
Cohesion: 0.11
Nodes (3): round(), setAttr(), setClass()

### Community 4 - "NPM Package Scripts"
Cohesion: 0.14
Nodes (16): description, devDependencies, puppeteer@^24.43.1, @ui5/cli@^3.9.0, ui5-middleware-livereload@^3.4.0, name, private, scripts (+8 more)

### Community 5 - "UI5 YAML Config"
Cohesion: 0.12
Nodes (16): extraExts, watchPath, afterMiddleware, configuration, name, framework, libraries, name (+8 more)

### Community 6 - "Pages Workflow Triggers"
Cohesion: 0.13
Nodes (15): concurrency, cancel-in-progress, group, name, on, push, workflow_dispatch, permissions (+7 more)

### Community 7 - "Pages Build and Deploy"
Cohesion: 0.13
Nodes (16): runs-on, steps, environment, needs, runs-on, steps, name, url (+8 more)

### Community 9 - "Manifest Routing"
Cohesion: 0.13
Nodes (15): id, level, name, async, controlAggregation, controlId, path, routerClass (+7 more)

### Community 10 - "Test Runner Scripts"
Cohesion: 0.20
Nodes (9): load(), http, main(), puppeteer, qunit(), ready(), sleep(), { spawn } (+1 more)

### Community 11 - "Screenshot Script"
Cohesion: 0.27
Nodes (10): clickSuffix(), fs, main(), openCockpit(), path, puppeteer, shot(), sleep() (+2 more)

### Community 12 - "Seed Data Builders"
Cohesion: 0.32
Nodes (11): buildBins(), buildDeliveries(), buildProducts(), buildWorkers(), completedWave(), create(), createTruck(), fillLevel() (+3 more)

### Community 13 - "Manifest App Metadata"
Cohesion: 0.18
Nodes (11): version, bundleUrl, fallbackLocale, supportedLocales, sap.app, applicationVersion, description, i18n (+3 more)

### Community 14 - "Warehouse Layout Geometry"
Cohesion: 0.33
Nodes (7): buildAisles(), buildBins(), buildDocks(), buildStaging(), buildStations(), create(), pad()

### Community 15 - "Demo Data Query Params"
Cohesion: 0.22
Nodes (9): Short pick and blocked-bin resolution, Fictional in-browser data, Fictional-data message strip, Reproducible-page query parameters, Seeded morning, wc-exceptions query parameter, wc-paused query parameter, wc-seed query parameter (+1 more)

### Community 16 - "Large Favicon Artwork"
Cohesion: 0.33
Nodes (6): Blue Rounded-Square App Icon, Vivid Blue Rounded-Square Tile, Central Diagonal Slash, White Geometric Brand Mark, Open Left Bracket Stroke, Right Angular Chevron

### Community 18 - "Small Favicon Artwork"
Cohesion: 0.50
Nodes (5): Blue to cyan gradient fill, 32x32 brand favicon image, Dark navy outline and border, Numeral 7 glyph, Geometric peak logo mark

## Ambiguous Edges - Review These
- `Pick-wave workflow` → `mindtek/warehouse/cockpit/test/integration/AllJourneys`  [AMBIGUOUS]
  webapp/test/integration/opaTest.qunit.html · relation: conceptually_related_to

## Knowledge Gaps
- **21 isolated node(s):** `Helvetia Motion AG`, `UI5 CLI`, `MindTek showcase apps`, `Fictional-data message strip`, `screenshots directory` (+16 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 154 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **21 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Warehouse Cockpit` connect `App Docs and Bootstrap` to `Pages Workflow Triggers`, `Demo Data Query Params`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._
- **What connects `Helvetia Motion AG`, `UI5 CLI`, `MindTek showcase apps` to the rest of the system?**
  _21 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Warehouse Simulation Engine` be split into smaller, more focused modules?**
  _Cohesion score 0.07890122735242548 - nodes in this community are weakly interconnected._
- **Why does `sap.ui5` connect `UI5 Manifest Configuration` to `Manifest Routing`?**
  _High betweenness centrality (0.022) - this node is a cross-community bridge._
- **Should `UI5 Manifest Configuration` be split into smaller, more focused modules?**
  _Cohesion score 0.05405405405405406 - nodes in this community are weakly interconnected._
- **Should `App Docs and Bootstrap` be split into smaller, more focused modules?**
  _Cohesion score 0.06906906906906907 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Pick-wave workflow` and `mindtek/warehouse/cockpit/test/integration/AllJourneys`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._