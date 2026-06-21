A spring decides where a bone *wants* to be; limits decide how far it's *allowed* to go. This page is about boxing a bone in without making it rattle.

# An invisible box

Each bone lives in an invisible box. On every axis you set how far it may move (linear) or rotate (angular). `limitSoftness` decides whether the walls are **padded** — the bone eases into them — or **concrete**, where it slams and jitters. Pad them.

# The "no limit" trick

If you set a lower limit *higher* than the upper limit on an axis, FSMP reads that as "no limit at all" on that axis. This is deliberate, and it's actually the default — so a bone is free until you give it a sensible low-then-high range.

<details><summary>Exact terms</summary>

* `linearLowerLimit` / `linearUpperLimit`, `angularLowerLimit` / `angularUpperLimit` (angular in radians, folded to [−π, π]). Lower > upper ⇒ axis unconstrained. Defaults are inverted on purpose: lower (1,1,1), upper (−1,−1,−1) ⇒ free.
* `limitSoftness` [0,1], default 1, Bullet rec 0.8–1: the fraction of the range that's free; beyond it the limit ramps to hard.
* `biasFactor` [0,1], default 0.3, Bullet rec 0–0.6: strength resisting *position* (zeroth-order) limit violation.
* `stopERP` (default 0.2) / `stopCFM` (default 0): error-correction and softness of the limit stop (ODE-style).
</details>

# ConeTwist limits (same idea, different names)

Some bones use a **ConeTwist** constraint instead of plain X/Y/Z limits. It splits the bone's freedom into two everyday ideas:

- **Swing** — how far the bone can tip away from its resting direction, like a joystick leaning inside a cone. It takes *two* numbers, because the cone can be wider in one direction than the other (an oval cone).
- **Twist** — how far the bone can spin around its own length, like a screwdriver.

The part that trips people up: these are the **same three limits** as the X/Y/Z ones, just under different names. FSMP accepts three spellings for each one — a ConeTwist name, an X/Y/Z name, and a "span" name — and they all set the exact same value. So two mods can produce identical behaviour while their XML looks completely different.

<details><summary>Exact terms</summary>

Equivalent triples: `coneLimit` = `limitZ` = `swingSpan1`; `planeLimit` = `limitY` = `swingSpan2`; `twistLimit` = `limitX` = `twistSpan`. `relaxationFactor` [0,1] default 1 (Bullet rec 0.8–1) sets how fast error is reduced after a violation.
</details>

# See also

* [Springs](33-‐-Springs-stiffness-and-damping) — what pushes the bone toward the limit.
* [Motors and servos](35-‐-Motors-and-servos) — actively holding a bone inside its range.
