The XML is the instruction sheet that tells FSMP how your thing should move. The smallest useful one names a couple of bones, springs them together, and gives the mesh something to collide with. Here it is — for what each setting actually *does*, follow the links; the runtime pages are the reference.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/refs/heads/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.sch" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<system xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="FSMP-Validator" xsi:schemaLocation="FSMP-Validator https://raw.githubusercontent.com/DaymareOn/FSMP-Validator/main/skse/plugins/hdtSkinnedMeshConfigs/hdtSMP64.xsd">

  <!-- Defaults applied to every bone declared after this point -->
  <bone-default>
    <mass>1</mass>
  </bone-default>

  <!-- An anchor: mass 0 = kinematic, follows the animation -->
  <bone name="NPC Spine1 [Spn1]">
    <mass>0</mass>
  </bone>

  <!-- A mover: simulated, swings from the anchor -->
  <bone name="MyCape01">
    <mass>1</mass>
  </bone>

  <!-- A spring joining the two, pulling the mover back toward rest -->
  <generic-constraint bodyA="NPC Spine1 [Spn1]" bodyB="MyCape01">
    <linearStiffness x="0" y="0" z="0"/>
    <angularStiffness x="40" y="40" z="40"/>
    <angularDamping x="0.2" y="0.2" z="0.2"/>
    <angularLowerLimit x="-0.5" y="-0.5" z="-0.5"/>
    <angularUpperLimit x="0.5" y="0.5" z="0.5"/>
  </generic-constraint>

  <!-- A collision body read from the NIF mesh of the same name -->
  <per-vertex-shape name="MyCapeMesh">
    <margin>1</margin>
    <no-collide-with-bone>NPC Spine1 [Spn1]</no-collide-with-bone>
  </per-vertex-shape>
</system>
```

The `<?xml ?>` / `<?xml-model ?>` lines and the `xmlns` / `xsi:schemaLocation` attributes on `<system>` are a **validation header**. They don't change the physics — the game ignores them — but they tell your editor to check the file against FSMP's schema as you type, giving you errors, warnings, and hover hints on every tag. See [Validator for mod authors](10-‐-Validator-for-mod-authors) to set that up (and for an offline-files variant of this header).

# What each part means

- **Document order, `bone-default`, templates** → [How your XML becomes physics](32-‐-How-your-XML-becomes-physics)
- **`mass`, `inertia`, anchors vs movers** → [Bones: mass and weight](31-‐-Bones-mass-and-weight)
- **`linearStiffness` / `angularStiffness` / damping** → [Springs: stiffness and damping](33-‐-Springs-stiffness-and-damping)
- **`angularLowerLimit` / `angularUpperLimit` and softness** → [Limits and soft limits](34-‐-Limits-and-soft-limits)
- **`per-vertex-shape` / `margin`** → [Collision shapes](36-‐-Collision-shapes-per-vertex-vs-per-triangle)
- **`restitution` and how collisions push back** → [How collisions and rebound work](37-‐-How-collisions-and-rebound-work)
- **`no-collide-with-bone` / `can-collide-with-bone`** → [Collision filtering](38-‐-Collision-filtering-who-may-hit-whom)

<details><summary>Exact terms</summary>

Syntax rules that trip people up:
* Single-value tags carry their value as **text**: `<mass>1</mass>`.
* Vector tags use **`x`/`y`/`z` attributes**: `<angularStiffness x="40" y="40" z="40"/>`.
* The same tag name can change form by context — `<angularDamping>` is a single number inside a `<bone>` but a vector inside a `<generic-constraint>`.
* The names (`NPC Spine1 [Spn1]`, `MyCape01`, `MyCapeMesh`) must match real skeleton nodes and NIF meshes — see [Linking the NIF to the XML](27-‐-Linking-the-NIF-to-the-XML) for exactly how each is resolved.
</details>

# Next

[Linking the NIF to the XML](27-‐-Linking-the-NIF-to-the-XML).
