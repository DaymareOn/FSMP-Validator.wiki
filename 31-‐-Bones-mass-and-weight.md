Before any physics happens, FSMP decides which bones it actually simulates and how heavy they feel. This is the bone basics everything else builds on.

# Puppeteers and puppets

Some bones are **puppeteers**: they just follow the game's animation and never get pushed around. Others are **puppets**: physics moves them. The switch is **mass** — give a bone mass and it becomes a puppet; leave it at zero and it stays a puppeteer that drives the skeleton. We call that kind of puppeteer bone a 'kinematic' bone.

# Mass is the master dial

Mass does more than make a bone feel heavy. It secretly sets how strong that bone's springs are allowed to be, so if your jiggle feels weak or jittery, mass is often the real cause — not stiffness. As a rule, doubling mass and doubling gravity give the same motion, so prefer to tune mass.

<details><summary>Exact terms</summary>

* `mass` > 0 → dynamic `btRigidBody`. `mass` = 0 or unset → fixed/kinematic body (drives the skeleton, immune to forces).
* When `mass` = 0, `inertia`, `linearDamping` and `angularDamping` are **forbidden** (no effect on a static body).
* `gravity-factor` [0,1], default 1; no effect if mass 0. Doubling gravity ≈ doubling mass — **except** the stiffness limiter uses mass *without* gravity, so they aren't perfectly interchangeable.
* `wind-factor`, default 1; no effect if mass 0.
* `inertia` (default (0,0,0) = Bullet auto): the computed inertia tensor is **divided component-wise** by this — values <1 increase resistance to rotation, >1 decrease it, 0 zeroes that axis (numerically unstable). Strongly recommended (1,1,1).
* `centerOfMassTransform` offsets/rotates the centre of mass and the principal axes of inertia.
</details>

# How weight ties in

A point of the skin (a vertex) is shared between several bones by **weight** (see the [4-bone page](20-‐-4-bones-limitation-and-weight-painting)). Physics only moves a vertex as much as the *movable* bones control it: a vertex barely weighted to a physics bone barely moves, and collisions on it are gated.

<details><summary>Exact terms</summary>

The runtime computes a per-vertex **"flexible"** value = the summed weight of the non-kinematic bones influencing that vertex. It scales how much a collision can displace that point; if it's ≈0 the contact is skipped. `weight-threshold` (per bone, inside a shape) additionally drops any contribution where the bone's weight ≤ the threshold.
</details>

# See also

* [How your XML becomes physics](32-‐-How-your-XML-becomes-physics) — bones are created in document order, only once.
* [4 bones limitation and weight painting](20-‐-4-bones-limitation-and-weight-painting).
