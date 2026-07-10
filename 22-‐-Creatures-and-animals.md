# Creatures and animals

> ⚠️ **Unreleased — planned for FSMP 4.1.0.** This documents an upcoming feature; it isn't in a released FSMP build yet.

As of FSMP 4.1.0, an actor of **any race** can get SMP physics from a config file alone: creatures
and animals (wolves, dogs, horses, dragons, werewolves…) and also **modded playable races with
native physics parts** — a succubus tail, wings, ears. The physics-XML format is exactly the one you
already use for armor — nothing new to learn there. What changed is **how the physics reaches the
actor**, and this page covers that.

> **Turn it on first.** This feature is **off by default**. Enable it in the FSMP configuration
> menu → *Experimental* → *Creatures & animals* → **Enable creature & animal physics** (or set
> `enableCreaturePhysics` to `true` in `configs.json`). Regular equipped physics (armor, hair,
> bodies) works with or without this option — it only controls baked tags and skeleton defaults.

## The three ways to give a creature physics

All three use the same `<system>` XML; they differ only in how FSMP is told to apply it.

1. **Equippable armor addon** — identical to humanoid armor. Equip an SMP armor addon on the
   creature and it works with no special handling. Use this when your content is an equippable item
   (a saddle, a barding, a collar).

2. **Baked into the mesh** *(recommended for body-integral outfits — conflict-free)* — add an
   `HDT Skinned Mesh Physics Object` `NiStringExtraData` (its string value = the path to your XML)
   to a node in the creature's body or skeleton NIF. When the creature loads, FSMP scans it and
   applies the physics — no armor slot, no equip. Because the tag lives on your mesh, it never
   conflicts with other mods. See [Linking the NIF to the XML](27-‐-Linking-the-NIF-to-the-XML)
   for how to add the extra-data block; it is the same block used for armor.

3. **Skeleton default** — add a `<skeleton>` entry to `defaultBBPs.xml`, keyed on the race's
   skeleton model path:

   ```xml
   <skeleton model="Actors\Canine\Character Assets\skeleton.nif"
             file="SKSE\Plugins\hdtSkinnedMeshConfigs\MyCreature.xml"/>
   ```

   FSMP applies the file to any actor using that skeleton that has no baked (embedded-tag) outfit.
   Equipped SMP items do **not** suppress it: a horse wearing SMP barding, or a modded playable
   race wearing SMP hair, still gets its skeleton default. This needs no mesh editing, which makes
   it the fastest way to physics-enable a whole race — including a modded playable race with a
   native tail.

   **Ship it in the `defaultBBPs/` folder, not as `defaultBBPs.xml`.** Since FSMP 4.1.0, put your
   entries in their own file under `SKSE\Plugins\hdtSkinnedMeshConfigs\defaultBBPs\` (for example
   `defaultBBPs\MyCreatureMod.xml`, same `<default-bbps>` root). FSMP reads every file there in
   addition to the single `defaultBBPs.xml`, so your file coexists with everyone else's instead of
   fighting over the one shared file. See the caveat below.

## Bone-only physics: tails, ears, wings without touching a mesh

You do **not** need a mesh shape (`<per-vertex-shape>` / `<per-triangle-shape>`) to move a
creature. A system made only of `<bone>` definitions and constraints is valid: SMP simulates those
bones and writes their transforms back to the skeleton every frame, and the creature's existing
(vanilla) mesh — already skinned to those bones — simply follows. This is the easiest way to add a
floppy tail, ear, or wing to a standard creature without editing any mesh:

- Declare the **anchor** bone (the one that stays put, e.g. the pelvis or a spine bone) **before**
  any `<bone-default>`, so it inherits the built-in default template (mass 0 → kinematic).
- Declare the **dynamic** segment bones **after** a `<bone-default>` that gives them mass.
- Chain them with constraints (each segment to the previous one; the first to the anchor).

The shipped examples are exactly this: a canine tail and a horse tail. See
[`creature-wolf-tail`](https://github.com/DaymareOn/FSMP-Validator/tree/main/examples/creature-wolf-tail)
and [`creature-horse-tail`](https://github.com/DaymareOn/FSMP-Validator/tree/main/examples/creature-horse-tail).

## Finding the names you need

Creature skeletons vary a lot between mods, so **do not guess** — read the real names:

- **Bone names** (for `<bone>` / `bodyA` / `bodyB`): target the creature in the console and run
  `smp dumptree`. It lists every node; find the tail/ear/wing chain there.
- **The skeleton model path** (for a `<skeleton model="…">` key): this comes from the *race
  record*, not the mesh, so `dumptree` does not show it. Instead set the FSMP log level to Debug
  and look for the line:

  ```
  skeleton default: race 0001320A skeleton model 'Actors\Canine\Character Assets Wolf\skeleton.nif'
  ```

  Copy that path verbatim into your `<skeleton>` entry. Note that setups differ: vanilla shares
  `Actors\Canine\Character Assets\skeleton.nif` across wolves and dogs, while XPMSSE-style skeletons
  split them into `…Character Assets Wolf\skeleton.nif` and `…Character Assets Dog\skeleton.nif`.
  List every variant you want to cover.

## Caveats

- **The single `defaultBBPs.xml` is one-winner** — only the highest-priority `defaultBBPs.xml` in the
  virtual file system is read, so two mods that each ship one overwrite each other. **Use the
  `defaultBBPs/` folder** (FSMP 4.1.0+): a file you drop there is read alongside everyone else's with
  no clash, so you never have to overwrite or ask users to merge. Precedence: the single
  `defaultBBPs.xml` stays authoritative and the folder only adds mappings it does not already define;
  among folder files the alphabetically-earlier name wins (prefix `00-` to raise a file's priority).
  On an older FSMP without the folder, fall back to merging your `<skeleton>` line into the user's
  `defaultBBPs.xml` — overwriting a body mod's file would drop its humanoid mappings. The baked-tag
  method (option 2) has no such conflict at all.
- **Content is required.** The engine makes creature physics *possible*; a vanilla wolf has no
  jiggle bones by itself. A visible result needs either a skeleton with extra bones, or (as with the
  tail example) driving existing animation bones with physics.
- **Performance.** Creatures often travel in packs. Every active creature sim costs frame time; the
  usual FSMP culling (distance, screen-size, max-active) applies, but keep creature outfits modest.
- **Takes effect within a couple of seconds.** Actors that load while the option is on are scanned
  right away, and a background pass also picks up actors already in the world (including the
  player's own mount) shortly after the option is turned on.
