When you equip armor, FSMP has to do two things: find the physics rules to use, and connect them to the right bones and meshes. It does this as a chain of name-matching steps. Each one is described here in plain terms, with the precise details in the spoilers. *(All of this is verified against the FSMP source.)*

# 1. Finding the physics file

First, FSMP looks inside the NIF for a little note that names a physics file. If it finds one, that's the file it uses.

<details><summary>Exact terms</summary>

FSMP scans the NIF's **Extra Data List** for a `NiStringExtraData` whose **Name** is exactly `HDT Skinned Mesh Physics Object` (case-sensitive). If found with non-empty **String Data**, that value is the XML path, verbatim, relative to the Skyrim root — e.g. `SKSE\Plugins\hdtSkinnedMeshConfigs\MyMod.xml`. If the block exists but String Data is empty, FSMP falls through to step 2 — it does *not* reuse any previously loaded XML.

**In NifSkope:** right-click the Scene Root NiNode → `Block > Insert` → `NiStringExtraData`; set **Name** to `HDT Skinned Mesh Physics Object`; set **String Data** to your XML path; make sure the block's index is in the Scene Root's Extra Data List.
</details>

# 2. If the NIF says nothing: the shared list

If the NIF has no such note, FSMP checks a shared list that says "meshes named X get physics file Y." This lets you add physics to meshes you didn't make, without editing them.

<details><summary>Exact terms</summary>

Fallback file: `SKSE\Plugins\hdtSkinnedMeshConfigs\defaultBBPs.xml`, with entries like `<map shape="SomeMeshName" file="...xml"/>`. FSMP collects the names of all **direct `BSTriShape` children** of the armor node; the **first** one that appears as a `shape` wins. `<remap>` entries resolve one canonical shape name from several alternative mesh names, with priority ordering.
</details>

# 3. The file must start with `<system>`

The physics file has to be wrapped in a `<system>` element. If the top element is anything else, FSMP throws the whole file out.

<details><summary>Exact terms</summary>

The root element is checked; if it isn't `<system>`, the file is rejected entirely and no physics is created.
</details>

# 4. Matching bones by name

Each `<bone>` you write is matched by name to a bone in the *character's skeleton*. Spelling and capitalisation must match exactly. If there's no match, that bone is ignored.

<details><summary>Exact terms</summary>

Lookup is against the **NPC skeleton** (not the armor NIF), exact and case-sensitive. No match → the bone is skipped with a warning and no rigid body is created, so names must correspond to real XPMSSE (or custom) skeleton nodes. On equip, FSMP merges the armor's bone nodes into the skeleton under a unique prefix (to avoid clashes between equipped items) and passes a rename map to the parser, so lookups adjust automatically — you never write the prefix yourself.
</details>

# 5. Matching meshes by name

Each collision shape is matched by name to a mesh *inside your NIF*. No match → it's quietly skipped.

<details><summary>Exact terms</summary>

`<per-vertex-shape>` / `<per-triangle-shape>` names are looked up as a `BSTriShape` in the **armor NIF** (not the skeleton). No match → **silently** skipped (no warning), no collision body. With `defaultBBPs.xml` remapping in effect, the name resolves through the remap table, so one shape can aggregate several NIF meshes into a single collision body.
</details>

# 6. Bones you didn't write get made for you

FSMP brings bones into existence on its own — from your mesh's skin weights, or from any constraint or filter that names them — so you usually only declare the ones whose behaviour you want to change. Two things to know:

- **A bone is created the first time *anything* references it** — a shape's skin weights, a constraint's `bodyA`/`bodyB`, a collision filter, or an explicit `<bone>` — by matching the name to a node in the skeleton. You rarely need to declare a bone just to make it exist.
- **But an auto-created bone isn't automatically an anchor.** Whatever creates it first stamps it with the **unnamed `<bone-default>`** active at that line in the file. Out of the box that's mass 0 (a kinematic anchor), but if you've already raised the default mass for your moving bones, the bone is born *dynamic*. To pin a static anchor: declare it with `<mass>0</mass>` (an explicit `<bone>` always uses its own values, wherever it appears), or keep mass 0 as the active default when it's first created — e.g. place a body/collision shape or the anchor `<bone>`s near the top, before you raise the default mass.

<details><summary>Exact terms</summary>

Which bones exist comes from the **NIF**, their physics from the **XML**. A bone with no `<bone>` of its own is created by the first reference that names it — each looks the name up in the skeleton (functions in `hdtSkyrimSystem.cpp`):
- a shape's skin data — `generateMeshBody`, over `NiSkinData` / `skinInstance->bones`;
- a constraint's `bodyA`/`bodyB` — `findBones` → `createBoneFromNodeName`;
- a `can`/`no-collide-with-bone` filter — `getOrCreateBone`.

All three build it from `getBoneTemplate("")` — the **unnamed** `<bone-default>`, never a named template (these references carry no template name). Mass chain: a `BoneTemplate` defaults to mass 0; an unnamed `<bone-default>` reads `<mass>` and overwrites `m_boneTemplates[""]` in document order; the bone is then kinematic only if that mass is 0 (the `SkyrimBone` constructor, in `hdtSkyrimBone.cpp`, sets the kinematic flag from the mass). So whichever reference comes first fixes the mass to the unnamed default in effect then. An explicit `<bone>` instead reads its own `<mass>`, pinning it regardless of order.
</details>

# 7. Joining bones with constraints

A constraint links two bones, named by `bodyA` and `bodyB`. If a name can't be found, the constraint is dropped. Joining two pinned (anchor) bones is also dropped — neither could move anyway.

<details><summary>Exact terms</summary>

`bodyA` / `bodyB` resolve against already-created bones (explicit or auto-created). If a name can't be resolved and can't be auto-created from the skeleton, the constraint is skipped. A constraint between two kinematic bones is discarded too, with a warning in `hdtSMP64.log`.
</details>

# 8. Choosing who collides with whom

Inside a bone or a shape you can list, by name, the bones it should or shouldn't collide with.

<details><summary>Exact terms</summary>

`can-collide-with-bone` / `no-collide-with-bone` work inside `<bone>`, `<per-vertex-shape>` and `<per-triangle-shape>`; names resolve at parse time like constraint names (a real skeleton node or an already-declared `<bone>`). For precedence between can/no filters, see [Collision filtering](38-‐-Collision-filtering-who-may-hit-whom).
</details>

# Summary

```
NIF File                            XML File
─────────────────────────────────   ──────────────────────────────────────
NiStringExtraData                   <system>
  Name = "HDT Skinned Mesh          │
          Physics Object"   ──────► │  <bone name="...">  ──► NIF skeleton node (by name)
  String Data = "path/to/xml"       │  </bone>
                                    │
BSTriShape "SomeName"      ◄─────── │  <per-vertex-shape name="SomeName">
  NiSkinData                        │    <no-collide-with-bone>...</no-collide-with-bone>
    bone[0] = "NPC Spine1..." ─────►│  </per-vertex-shape>
    bone[1] = "NPC L Thigh..." ────►│
                                    │  <generic-constraint
                                    │    bodyA="NPC Spine1..."  ──► declared/implicit bone
                                    │    bodyB="NPC Spine2..."> ──► declared/implicit bone
                                    │  </generic-constraint>
                                    │</system>
                                    │
defaultBBPs.xml (fallback)          │
  <map shape="SomeName"    ────────►│
       file="path/to/xml"/>
```

# Next

[Troubleshooting](28-‐-Troubleshooting).
