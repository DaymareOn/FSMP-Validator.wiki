Turning a static mesh into something that jiggles takes a handful of (mostly free) tools. Each has one job: shape and paint the mesh, move files in and out of Skyrim's format, copy weights between body shapes, wire up the physics link, and give you a reference skeleton so your bone names line up with what the engine expects.

<details><summary>Exact terms</summary>

* **Blender (3.6 or 4.0 recommended)** — the 3D modelling environment where you build and weight the mesh.
* **PyNIFly** — a Blender plugin to import/export `.nif` directly; preferred over the older NifTools scripts (which have export bugs).
* **Outfit Studio** — conform meshes to different body types and copy bone weights between meshes.
* **NifSkope (2.0 Pre-Alpha 3)** — edit NIF metadata and add the block that points the mesh at its physics XML (see [Linking the NIF to the XML](27-‐-Linking-the-NIF-to-the-XML)).
* **XP32 Maximum Skeleton Extended (XPMSSE)** — your reference skeleton; it holds the bone nodes the engine looks up by name.
</details>

# Next

With the tools installed, start with [Building the collision mesh](24-‐-Building-the-collision-mesh).
