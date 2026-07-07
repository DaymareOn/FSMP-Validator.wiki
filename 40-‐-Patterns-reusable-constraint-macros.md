A **pattern** is a reusable shortcut. Instead of hand-writing the same ten crossed constraints every time you make a cape — or a skirt, or any springy cloth — you describe the shape *once* and then drop it in with a single tag. FSMP expands it back into ordinary bones and constraints when the file loads, so the physics is exactly what you'd have typed by hand; you just type a lot less.

If you've used `template=` on a constraint, the idea is familiar: `*-default` defines, the short tag uses. A pattern does the same thing, but for a *whole cluster* of bones and constraints at once instead of one element's settings.

> Patterns are expanded **before** validation, so everything on the [How your XML becomes physics](32-‐-How-your-XML-becomes-physics) and runtime pages applies to the result exactly as if you'd written it out.

---

## Define it, then use it

A definition is a `<pattern-default>` with a `name`, some `<param>`s, and a `<body>` — the template. A use is a `<pattern>` that fills the parameters in:

```xml
<pattern-default name="cape">
  <param name="prefix"/>            <!-- required: no default given -->
  <param name="rows" default="6"/>  <!-- optional: used if you omit it -->
  <body>
    <!-- the real bones and constraints go here, with ${placeholders} -->
  </body>
</pattern-default>

<pattern name="cape" prefix="MyCape" rows="8"/>
```

`${prefix}` and `${rows}` get replaced with whatever the use site passed (`MyCape`, `8`). Leave out a parameter that has a `default` and the default is used; leave out one without a default and FSMP reports an error — nothing is silently skipped.

---

## Filling in the blanks: `${...}`

Inside the `<body>`, `${name}` is replaced by a parameter (or a loop counter, below). It works in attribute values and in text:

```xml
<bone name="${prefix}_${i}"/>
```

You can also do simple **counting maths** on a whole number — the previous one, the next one, one less than a count:

```xml
bodyA="${prefix}_${i-1}"   <!-- one before i -->
bodyB="${prefix}_${i+1}"   <!-- one after i  -->
count="${rows-1}"          <!-- one fewer than rows -->
```

Only `+` and `-` by a whole number. That's deliberate — patterns stay easy to read. Reference a name that doesn't exist, or do maths on something that isn't a number, and you get a clear error.

---

## Repeating: `<repeat>`

`<repeat var="i" count="N" from="K">` stamps out its contents once for each value, with `${i}` running `K, K+1, … , K+N-1` (`from` defaults to `0`). Put one inside another for a grid.

A **cape** — a single chain of bones, each sprung to the one above it:

```xml
<pattern-default name="cape">
  <param name="prefix"/>
  <param name="rows"/>
  <body>
    <repeat var="i" count="${rows}">
      <bone name="${prefix}_${i}"><mass>1</mass></bone>
    </repeat>
    <repeat var="i" count="${rows-1}" from="1">
      <generic-constraint bodyA="${prefix}_${i-1}" bodyB="${prefix}_${i}" template="capeLink"/>
    </repeat>
  </body>
</pattern-default>

<pattern name="cape" prefix="MyCape" rows="8"/>
```

A **tissue** — a grid of bones whose constraints also cross on the diagonal:

```xml
<pattern-default name="tissue">
  <param name="prefix"/>
  <param name="rows"/>
  <param name="cols"/>
  <body>
    <repeat var="i" count="${rows}">
      <repeat var="j" count="${cols}">
        <bone name="${prefix}_${i}_${j}"><mass>1</mass></bone>
      </repeat>
    </repeat>
    <!-- diagonal cross-links; rows-1 / cols-1 keeps every neighbour in range -->
    <repeat var="i" count="${rows-1}">
      <repeat var="j" count="${cols-1}">
        <generic-constraint bodyA="${prefix}_${i}_${j}" bodyB="${prefix}_${i+1}_${j+1}" template="cloth"/>
      </repeat>
    </repeat>
  </body>
</pattern-default>

<pattern name="tissue" prefix="Skirt" rows="6" cols="4"/>
```

The `template="capeLink"` / `template="cloth"` references are ordinary [constraint defaults](33-‐-Springs-stiffness-and-damping) you declare elsewhere in the file — patterns and `*-default` templates work together, they don't replace each other.

---

## Sharing a pattern with other mods

You can keep a pattern in the same file that uses it, or **publish it** so any mod can use it. To publish, drop a file of `<pattern-default>`s into:

```
Data/SKSE/Plugins/hdtSkinnedMeshConfigs/patterns/<yourMod>.xml
```

FSMP reads every `*.xml` there once at startup, and those patterns become available to **every** physics file. Someone using your cape just writes `<pattern name="..."/>` and never has to copy your definition.

Two rules make sharing safe:

- **Namespace your patterns with `author=`** so your `cape` can't clash with someone else's. The full name becomes `author.name`:

  ```xml
  <!-- patterns/myMod.xml -->
  <patterns>
    <pattern-default name="cape" author="myMod">
      <param name="prefix"/>
      <body> ... </body>
    </pattern-default>
  </patterns>
  ```

  Used as:

  ```xml
  <pattern name="myMod.cape" prefix="MyCape"/>
  ```

- **Version with `version=`** when you change a published pattern but don't want to break mods that relied on the old one. A use pins the version it wants:

  ```xml
  <pattern-default name="cape" author="myMod" version="2"> ... </pattern-default>
  <pattern name="myMod.cape" version="2" prefix="MyCape"/>
  ```

  A use with no `version=` takes the unversioned definition, or the only one if there's just one; if several versions exist and none is unversioned, you must pin one.

If two published files define the same full name, the one loaded later wins (filename order) — so namespace with `author=` and you never have to think about load order. A pattern defined *in your own file* always wins over a published one of the same name.

---

## Safety and good manners

- A pattern can use another pattern. A pattern that ends up using *itself* forever stops with an error instead of hanging.
- Run-away sizes are capped: a single `<repeat>` is limited to 10,000 copies and a whole file to 50,000 elements. Hit a cap and you get a clear error, not a freeze.
- A broken pattern (unknown `${x}`, missing required parameter, bad `count`, …) means **no physics for that item**, and `smp report` tells you why — pointing at the pattern and the line where you used it.

---

## Editor validation

Patterns are part of the schema, so an editor wired up as in [Validator for mod authors](10-‐-Validator-for-mod-authors) accepts `<pattern>` / `<pattern-default>` and won't flag them — as long as you're on the schema version that ships them (`hdtSMP64.xsd` 2.2.0 or later). The body of a pattern isn't checked element-by-element (it's a template full of `${...}`); FSMP checks the *expanded* result strictly, and `smp report` is the final word.

A complete, runnable cape + tissue example lives in the FSMP source at `docs/examples/patterns_cape_tissue.xml`. For an installable one, see **[Crossed Cloak — FSMP Pattern Example](https://www.nexusmods.com/skyrimspecialedition/mods/184560)** on Nexus: it rebuilds a Cloaks of Skyrim cloak from a shared pattern library — one `<pattern>` tag expands into 18 bones and 25 constraints — and doubles as a working example of publishing a pattern in the `patterns/` folder.
