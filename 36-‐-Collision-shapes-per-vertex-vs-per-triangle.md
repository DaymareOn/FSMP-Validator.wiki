Before two things can bump into each other, each needs a simple "collision suit." This page is about building that suit on a skinned mesh — and the cost/accuracy trade-off.

# Two ways to build a collision suit

* **Per-vertex** shapes treat the mesh as a cloud of little balls (one per point). Cheap and stable — great for soft, round things like a body.
* **Per-triangle** shapes use the actual surface triangles. More accurate (you can collide with a flat face), but heavier and a bit fussier.

For performance reasons, pick per-vertex unless you specifically need surface accuracy.

# The puffed-out skin (margin)

Every shape is wrapped in an invisible skin a little thicker than the mesh. That margin makes collisions trigger slightly *before* surfaces actually touch, which keeps things stable and stops clipping. Too much and shapes look "puffed out" and collide in mid-air.

<details><summary>Exact terms</summary>

* `per-vertex-shape` (spheres at vertices) vs `per-triangle-shape` (triangle colliders). Per-triangle also supports `penetration`.
* `margin` (default 1 for both): collision skin thickness; Bullet expands the shape outward by it. `margin-multiplier` (per bone, default 1) scales every shape's margin.
* `penetration` (per-triangle, default 1; deprecated alias `prenetration`): scales allowed penetration depth past the triangle plane; negative inverts the response direction.
* Primitive `shape` colliders (separate from mesh shapes) use `shapeType`: ref, box, sphere, capsule, hull, cylinder, compound.
</details>

# Don't let the floppy bits react

A vertex that's barely controlled by a bone shouldn't trigger collisions — it just twitches. `weight-threshold` tells a shape to ignore contributions from bones that barely hold that point.

**Why not just change the weights in the NIF?** Because the NIF's weights do two jobs at once: they bend the mesh to follow the bone (what you see), *and* they tell the physics how much each point may move in a collision. Lower a weight in the NIF and you change both — so the skin starts deforming worse right where you were trying to calm the twitching. `weight-threshold` lives in the XML and touches only the collision side, so the mesh still bends and jiggles exactly as before. It's also just a number you can tweak and `smp reset` — no re-exporting the mesh — and you can apply it to meshes you didn't make. (To block a collision outright, regardless of weight, use the filters on the [next page](38-‐-Collision-filtering-who-may-hit-whom) instead.)

<details><summary>Exact terms</summary>

`weight-threshold` (float + required `bone` attribute, inside a per-vertex / per-triangle shape) acts in two places: (1) when *preparing* collisions, no displacement if the bone's weight is 0 or below the threshold; (2) when *processing* a contact, effects are dropped if the weight at the collision point is below the threshold for that point's bone.
</details>

# See also

* [How collisions and rebound work](37-‐-How-collisions-and-rebound-work) — what happens once two suits touch.
* [Collision filtering](38-‐-Collision-filtering-who-may-hit-whom) — deciding which suits are allowed to touch.
