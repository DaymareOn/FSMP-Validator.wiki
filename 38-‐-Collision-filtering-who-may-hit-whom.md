Not everything should collide with everything — a breast shouldn't fight its own clothing, and your body shouldn't shove an NPC across the room. This is the bouncer's checklist for which shape pairs are allowed to touch.

# Whitelist beats blacklist

You can say "only collide with these" (a whitelist) or "collide with everything except these" (a blacklist). If you write both, the **whitelist always wins** and the blacklist is ignored entirely. Bone-name rules beat tag rules.

<details><summary>Exact terms</summary>

Priority, highest first: `can-collide-with-bone` > `can-collide-with-tag` > `no-collide-with-bone` > `no-collide-with-tag`. Defining any `can-collide-with-*` makes collisions exclusive to that list and overrides the negative filters; `can-collide-with-bone` additionally overrides `can-collide-with-tag`. With no `can-/no-` tags, all collisions are allowed. `tag` names a shape so others can reference it.
</details>

# How far does a collision reach?

`shared` controls whether a shape can touch things on *other* characters, only its own, only its own mesh, and so on. It's how you stop, say, two NPCs' bodies from colliding while still letting a body collide with its own outfit.

<details><summary>Exact terms</summary>

`shared` (default `public`; case-sensitive, mistyped → `public`):
* **public** — collide anywhere, including other skeletons.
* **internal** — not across skeletons (same skeleton → public).
* **external** — only across skeletons (same skeleton blocked; other → public).
* **private** — only within the same mesh.
</details>

# Turning one of two overlapping shapes off

When two shapes occupy the same space and shouldn't both be active, `disable-tag` + `disable-priority` let you switch one off automatically — the lower-priority one yields.

<details><summary>Exact terms</summary>

When two shapes share a matching `disable-tag`, the shape with the lower `disable-priority` (int) is disabled.
</details>

# See also

* [Collision shapes](36-‐-Collision-shapes-per-vertex-vs-per-triangle).
* [How collisions and rebound work](37-‐-How-collisions-and-rebound-work).
