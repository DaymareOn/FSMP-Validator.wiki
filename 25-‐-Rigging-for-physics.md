Rigging for physics isn't like rigging for animation. Here the bones aren't just handles that bend the mesh — they're physical objects the engine throws around, with weight and momentum.

# Anchors and movers

Some bones stay put and follow the animation (anchors); others are simulated and swing freely (movers). Which is which comes down to one setting — see [Bones: mass and weight](31-‐-Bones-mass-and-weight).

# Every point must be glued down

How each point of the skin is shared between bones decides both how it bends *and* how physics moves it — and a point can only be glued to four bones at once (see [The 4-bone limit and weight painting](20-‐-4-bones-limitation-and-weight-painting)). If a point is glued to *no* bone at all, it has nothing to follow, so it drops to the dead centre of the world and the mesh looks like it's melting into the floor.

<details><summary>Exact terms</summary>

* Anchor = kinematic bone (`mass` 0); mover = dynamic bone (`mass` > 0). See [Bones: mass and weight](31-‐-Bones-mass-and-weight).
* Up to 4 bone influences per vertex (a hard engine limit). See [The 4-bone limit and weight painting](20-‐-4-bones-limitation-and-weight-painting).
* An unweighted vertex has no parent reference and snaps to the world origin `(0, 0, 0)` — the classic "melting" / infinite-stretch symptom. Check for unweighted vertices first.
</details>

# Next

[Writing the XML — a worked example](26-‐-Writing-the-XML-a-worked-example).
