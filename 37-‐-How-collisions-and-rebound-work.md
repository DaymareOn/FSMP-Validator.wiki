When two physics shapes touch, FSMP pushes them apart and can make them bounce. This page explains what actually happens and which settings control it, so you can get the rebound you want.

# Two different "bounces" — don't mix them up

Two settings sound like bouncing but mean completely different things:

* **Bouncing off another body** (a breast hits an arm) → this is **`restitution`**. This is the one you want for collision rebound.
* **Bouncing off its own leash** (a bone reaches the end of how far it's allowed to travel) → **`linearBounce`** / **`angularBounce`**. Leave these at 0. They don't make collisions bouncier; they just cause jitter.

<details><summary>Exact terms</summary>

* `restitution` is the restitution coefficient set on the bone's `btRigidBody`. 0 = perfectly inelastic, 1 = perfectly elastic.
* `linearBounce` / `angularBounce` are the bounce fields on a generic-constraint's linear/angular **limit motors** (Bullet's 6-DoF spring-2 limit bounce). They fire at `linearLowerLimit`/`linearUpperLimit` and `angularLowerLimit`/`angularUpperLimit` — i.e. at the *constraint limit*, not at a contact. At SMP velocities any non-zero value reads as jitter; shape limit behaviour with `linearStiffness`/`linearDamping` (and angular equivalents) instead.
</details>

# What happens when two shapes touch

Picture each shape wrapped in a thin, soft skin. Every frame the game checks whether two skins overlap, measures how deeply they're squished into each other, and the next frame pushes them apart by about that much. If they were moving fast and the material is bouncy, they spring back; otherwise they just stop touching.

<details><summary>Exact terms</summary>

Per physics step:
1. **Broadphase** finds `SkinnedMeshBody` pairs whose AABBs overlap.
2. **Narrowphase** runs per-vertex-shape and per-triangle-shape checks. A contact exists when the distance between a vertex and the other vertex/triangle drops below the combined margin; penetration `depth = distance − (radius + margin)` (negative = overlapping).
3. **Merge**: all contacts that share the same *bone pair* are accumulated into a single entry, and the depth is encoded into the contact-normal's magnitude (`src/hdtSkinnedMesh/hdtSkinnedMeshAlgorithm.cpp`).
4. **Apply**: each merged entry becomes a `btManifoldPoint` carrying combined friction / restitution / rolling-friction, handed to Bullet's solver, which produces the actual push (and bounce) during `stepSimulation`.
</details>

# Why `restitution` often seems to do nothing

Two reasons. **(1)** Things only bounce if they hit *fast enough* — a slow squish just stops, it doesn't spring back. **(2)** *Both* shapes must be bouncy; if the thing you hit has restitution 0, you get no bounce even if yours is 1.

<details><summary>Exact terms</summary>

* FSMP **combines the two bodies' restitution by multiplication**: `combinedRestitution = rbA.restitution × rbB.restitution`. Any 0 → 0. (Friction and rolling friction are combined the same multiplicative way.)
* Bullet only applies restitution above a **restitution velocity threshold**, which FSMP sets explicitly to **0.2 units/s** (`m_restitutionVelocityThreshold`). Below it the contact is treated as resting → no bounce. Gentle jiggle contacts rarely exceed it, which is why restitution looks dead in normal use.
</details>

# The knobs that matter

* **`restitution`** — bounciness. 0 = dead stop, 1 = full bounce. Needs speed *and* both sides bouncy (see above).
* **`penetration`** — how far things may sink in before being pushed out (per-triangle shapes). Higher = softer, deeper contact.
* **`margin` / `margin-multiplier`** — thickness of the invisible soft skin. Bigger = collisions trigger sooner (shape looks "puffed out").
* **`weight-threshold`** — ignore the collision where a bone barely controls the skin. Stops floppy low-weight edges from twitching.
* **`friction` / `rollingFriction`** — how much surfaces grip instead of slide, and how much they resist rolling.

<details><summary>Exact terms</summary>

* `restitution`: per-bone, on the `btRigidBody`. Combined multiplicatively at contact time.
* `penetration` (per-triangle-shape; deprecated alias `prenetration`): scales the allowed penetration depth. `penetration × margin` extends how far past the triangle plane a vertex may sit and still count as a (soft) contact. 1 = natural depth; negative inverts the response direction.
* `margin` (per-vertex/per-triangle-shape) and `margin-multiplier` (per-bone): effective radius ≈ `vertexMarginMultiplier × shapeMargin`, then scaled by the bone's `margin-multiplier`. Drives both when a contact triggers and the AABB size.
* `weight-threshold` (per-bone, inside a per-vertex/per-triangle-shape): a contact's effect on a bone is skipped when that bone's vertex/triangle weight ≤ the threshold. Also gates the "flexible" weight that scales the push.
* `friction` / `rollingFriction`: per-bone `btRigidBody` properties, combined multiplicatively.
</details>

# A recipe for visible rebound

1. Set `restitution` > 0 on **both** colliding bones (try 0.4–0.8).
2. Make sure they actually meet at speed — heavily damped springs never reach bounce velocity, so ease off `linearDamping` / `angularDamping` a little.
3. Keep `linearBounce` / `angularBounce` at 0.
4. Tune `margin` so contact triggers where the skins *visually* meet, not floating apart or clipping through.
5. If edges twitch, raise `weight-threshold` so barely-weighted vertices stop reacting.

# See also

* [4 bones limitation and weight painting](20-‐-4-bones-limitation-and-weight-painting) — weights decide which bones a collision can move.
* The `restitution`, `penetration`, `margin`, `weight-threshold` and `friction` entries in the [hdtSMP64.xsd](https://github.com/DaymareOn/FSMP-Validator/blob/master/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd) schema for the per-parameter reference.
