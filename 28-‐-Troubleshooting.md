> ⚠️ The console commands below are verified. The "Common glitches" causes and fixes are experienced-author lore, not confirmed from the code — a starting point, not gospel.

# Poking the physics while the game runs

You can talk to the physics engine straight from the in-game console — reload your XML after an edit, see what's currently simulating, or switch physics off.

<details><summary>Exact terms</summary>

* `smp reset` — reload the XML configs and reinitialise the physics world (fastest way to see edits without a restart).
* `smp list` — list tracked skeletons and their active/inactive state.
* `smp detail` — like `list`, plus each tracked armor addon and head part with its physics status and active collision meshes.
* `smp on` / `smp off` — enable/disable SMP physics globally.
* More exist: `smp help` lists them all; `smp report` runs the asset validator.
</details>

# Common glitches

- **Melting / stretching into the floor** — usually unweighted vertices or a missing anchor bone (see [Rigging for physics](25-‐-Rigging-for-physics)). If the weights are fine, the simulation may be unstable.
- **Invisible meshes** — often a DLL built for the wrong Skyrim version (SE vs AE).
- **Jumping / flapping** — usually damping too low or constraints too loose.

<details><summary>Exact terms</summary>

* Unstable simulation: reduce `angularStiffness` / `linearStiffness`, or raise damping, on the constraints (see [Springs](33-‐-Springs-stiffness-and-damping)). If it affects *every* character, raise `min-fps` or `maxSubSteps` in `configs.xml` (see [The simulation step](30-‐-The-simulation-step)).
* `<hkparam name="maxLinearVelocity">` is legacy HDT-PE (Havok) syntax — it has **no effect** in FSMP, which uses the Bullet engine and a different schema.
</details>
