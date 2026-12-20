# Warehouse Cockpit architecture

C4 diagrams for the Warehouse Cockpit, written for a business reader and a developer.

Start with the context diagram if you want the business picture. Use the container and component diagrams for the technical shape. The dynamic diagrams follow the three floor actions: create a wave, release it, and resolve a short pick.

| Diagram | File | Audience |
| --- | --- | --- |
| System context | [c4-context.md](c4-context.md) | Everyone |
| Containers | [c4-containers.md](c4-containers.md) | Technical |
| Live floor components | [c4-components-cockpit.md](c4-components-cockpit.md) | Developers |
| Wave workflow components | [c4-components-waves.md](c4-components-waves.md) | Developers |
| Create a wave | [c4-dynamic-create-wave.md](c4-dynamic-create-wave.md) | Business and technical |
| Release a wave | [c4-dynamic-release-wave.md](c4-dynamic-release-wave.md) | Business and technical |
| Resolve an exception | [c4-dynamic-resolve-exception.md](c4-dynamic-resolve-exception.md) | Business and technical |
| Published demo | [c4-deployment.md](c4-deployment.md) | Technical |
| Local run | [c4-deployment-local.md](c4-deployment-local.md) | Technical |

Open [index.html](index.html) through a local web server to see the diagrams rendered. Opening the HTML file directly will not load the diagram library.

```bash
python3 -m http.server 8765 --directory docs/architecture
```

Then open `http://127.0.0.1:8765/`.
