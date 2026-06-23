Springs are what make hair, cloth and bodies jiggle and settle. They're the single most important thing to understand — and the easiest to get wrong. This page also covers damping, distance-based shaping, and the StiffSpring constraint.

# A rubber band and a pot of honey

Picture each spring as a **rubber band** pulling a bone back toward its resting position, fighting a **pot of honey** that slows the bone down. Turn the rubber band up (`stiffness`) for snappier, bouncier motion; turn the honey up (`damping`) for slower, calmer motion that settles sooner. That resting position is the **equilibrium**.

# Picking a stiffness

You don't have to guess. Decide how many times per second you want it to wobble, and there's a formula. The engine won't let a spring be stronger than a safe ceiling (set by mass and the fixed step size, ≈ 1/60 s — see [The simulation step](30-‐-The-simulation-step)) — if you hit that ceiling you get jitter, which means your stiffness is too high for that mass, not that you need more.

<details><summary>Exact terms</summary>

* `stiffness = mass · 4π² · (turns_per_second)²` (quick: `mass · 40 · f²`). Per-axis on generic constraints: `linearStiffness` / `angularStiffness`.
* Each step the push direction = sign of `stiffness · (distance from equilibrium) − damping · velocity`.
* Caps: `maxStiffness = mass/(16·dt²)`, `maxDamping = mass/dt`.
* `*StiffnessLimited` (default true) caps frequency to 0.25 turns/step; `springDampingLimited` (default true) caps damping to `mass·fps`. **Recommended: set both false and pick correct values** — the caps are far too high and cause jitter when reached.
* `*SpringFrequency` (vector3, each 0–1, default 0.25) is a per-axis flood-control coefficient on effective stiffness; lower = softer + faster; 1.0 bypasses the cap but jitters (disable the cap with `*StiffnessLimited=false` instead).
* `enableLinearSprings` / `enableAngularSprings` (default true): false disables the spring (and saves performance). `linearEquilibrium` / `angularEquilibrium` set the rest position/orientation.
</details>

# Two kinds of "damping" — don't confuse them

"Damping" means opposite-quality things depending on where you put it. On a **constraint** (a spring), damping is the honey above — good, it calms the spring. On a **bone**, damping is a crude per-step velocity bleed — usually bad; it makes everything feel sluggish and is rarely what you want.

<details><summary>Exact terms</summary>

* On generic / StiffSpring constraints: `linearDamping` / `angularDamping` = Hookean spring damping (good).
* On bones: `linearDamping` / `angularDamping` = `velocity *= (1 − damping)^dt`, a correction, not a spring. Recommended on bones: **0**.
</details>

# Softer near home, firmer at the edges (non-Hookean)

A normal spring pulls equally hard everywhere. The non-Hookean settings let stiffness or damping *change* as the bone moves away from rest — e.g. loose around the resting position for natural sway, then firmer near the limit so it doesn't overshoot.

<details><summary>Exact terms</summary>

`*NonHookeanStiffness` / `*NonHookeanDamping` (default 0): effective value = `base · (1 − distanceFactor · k)`, where distanceFactor runs 0 at equilibrium → 1 at the limit. Positive `k` *reduces*, negative *increases*. Useful range −0.75…0.9. Pairs well together.
</details>

# StiffSpring: a leash between two bones

The generic spring above pulls a bone back to a resting position and angle. A **StiffSpring** instead keeps two bones at a comfortable *distance* — like a soft leash with a preferred length. Use it when the relationship you care about is "how far apart," not "what angle."

<details><summary>Exact terms</summary>

StiffSpring constraint: `stiffness`, `damping`, and an `equilibrium` [0,1] (default 0.5) that linearly interpolates the rest distance between `minDistanceFactor` and `maxDistanceFactor` (both default 1, expressed as multiples of the bodies' rest distance). `minDistanceFactor > maxDistanceFactor` inverts the limits.
</details>

# A recipe

1. Set `mass` first (see [Bones](31-‐-Bones-mass-and-weight)) — it bounds everything.
2. Choose wobbles-per-second `f` and set `stiffness = mass · 40 · f²`.
3. Add `damping` until it settles without feeling dead.
4. Turn off `*StiffnessLimited` and `springDampingLimited`.
5. If it overshoots at the extremes, add a little `*NonHookeanStiffness`.

# See also

* [The simulation step](30-‐-The-simulation-step) — why the caps exist.
* [Limits and soft limits](34-‐-Limits-and-soft-limits) — stopping a spring at the edge of its range.
