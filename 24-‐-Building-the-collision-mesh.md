> ⚠️ **Work in progress.** The guidance below hasn't been confirmed by experienced SMP authors yet — treat it as a draft.

The physics engine doesn't need your beautiful, high-detail mesh. Checking thousands of tiny triangles for collisions every frame is exactly what wrecks framerate. So you give the engine a cheap, simple stand-in to collide with — a **proxy mesh** — and let the detailed mesh you actually see just follow along.

<details><summary>Exact terms</summary>

* **Proxy mesh:** a low-resolution body used *only* for simulation; the high-detail visual mesh is weighted to follow it.
* **Topology:** keep faces to triangles or quads. N-gons (faces with 5+ sides) cause calculation failures and visual artifacts on export.
* **Vertex density:** low for a simple cape, medium for layered skirts. Don't exceed vanilla polycounts for collision assets.
</details>

# Next

[The 4-bone limit and weight painting](20-‐-4-bones-limitation-and-weight-painting), then [Rigging for physics](25-‐-Rigging-for-physics).
