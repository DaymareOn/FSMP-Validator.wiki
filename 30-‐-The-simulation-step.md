FSMP doesn't move bones smoothly — it advances them in small, **fixed-size** time steps. Understanding the step explains why framerate affects your physics far less than you'd expect, and where it still does.

# The heartbeat

Each step, the engine takes a snapshot: it looks at where every bone is, works out the spring, gravity, motor and collision forces, and nudges everything forward a little. Then it does it again. Everything in your XML is applied *every single step*, not once per second.

The step has a target size of 1/60 second. If a frame took longer than that, the engine just runs the step **several times** to catch up.

# Framerate is (mostly) handled for you

You might expect low FPS to make physics go wild. It mostly doesn't. At 30 FPS the engine simply runs the 1/60 step **twice**; at 120 FPS it runs smaller, finer steps. Because the step size stays the same, your jiggle behaves the same — consistently, roughly down to **15 FPS** by default. Below that the engine runs out of catch-up steps and physics goes into slow-motion rather than exploding.

So the spring ceilings are set by the engine's **minimum-FPS** setting (1/60 s), *not* by the player's actual framerate. A spring that's calm at 60 FPS is just as calm at 30.

<details><summary>Exact terms</summary>

* Step size `tick = min(averageFrameInterval, 1/min_fps)`; `min_fps` default 60 ⇒ `tick ≤ 1/60 s`. Above min-fps the step shrinks (finer, more accurate, higher stiffness headroom); at or below min-fps it's pinned at 1/60.
* Per frame: `remainingTimeStep = min(accumulated, tick · maxSubSteps)` (`maxSubSteps` default 4) is consumed as a `while` loop of fixed `tick` steps, plus one final remainder step.
* Behaviour is guaranteed consistent down to ≈ `min_fps / maxSubSteps` (default 60 / 4 = **15 FPS**). Below that the clamp drops simulated time → slow-motion, not jitter.
* The caps `maxStiffness = mass/(16·dt²)` and `maxDamping = mass/dt` use the step's `dt` (≈ 1/60 at or below min-fps), so they're governed by `min_fps`, not the player's instantaneous FPS.
* Damping is dt-correct either way: `velocity *= (1 − damping)^dt`.
* `min_fps` and `maxSubSteps` are **engine settings** (global config), not tags in your per-mesh physics XML.
</details>

# The one real framerate gotcha

There's a small exception. Each frame ends with a **leftover step** of an odd size, to use up the time that didn't divide evenly into 1/60. Because the physics library's limit and motor corrections react to step size, constraints can look *slightly* stiffer or differently damped at different framerates. It's subtle — not the "calm at 60, chaos at 30" myth.

<details><summary>Exact terms</summary>

The final remainder step is variable-sized. Bullet's ERP/CFM — used by limit stops and motors (see [Limits](34-‐-Limits-and-soft-limits), [Motors](35-‐-Motors-and-servos)) — are delta-time-sensitive, so constraints can appear marginally stiffer / differently damped across framerates. Remainders below 1/300 s are skipped.
</details>

# What to do

You don't need to tweak your physics to match the player's frame rate — the engine's substepping already keeps it steady across the normal range. Just pick a sensible `stiffness` (see [Springs](33-‐-Springs-stiffness-and-damping)) instead of relying on the safety cap. The tiny frame-rate difference from the leftover step can't be turned off by any setting in your file, so it isn't worth trying to remove.

# See also

* [Springs — stiffness and damping](33-‐-Springs-stiffness-and-damping) — the caps in action.
* [Bones — mass and weight](31-‐-Bones-mass-and-weight) — mass sets where the caps land.
