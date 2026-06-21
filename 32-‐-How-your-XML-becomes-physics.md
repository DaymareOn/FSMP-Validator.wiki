Your physics file isn't a settings form — it's read top to bottom like a recipe, and the order changes the result. This explains how the parser turns your XML into live physics.

# Read like a to-do list

FSMP reads the file line by line. Every `*-default` block you write (like `bone-default`) sets the recipe for everything that comes *after* it. Write a default near the top and it shapes the whole file; redefine it halfway down and only the bones below change. Move a block and you can change the outcome without editing a single number.

# Bones are made once

You don't have to declare every bone — if your skeleton has a node with the right name, FSMP creates a bone for it on the fly using the *current* defaults. But a bone is only ever created **once**. Declaring the same bone again does nothing except print a warning.

<details><summary>Exact terms</summary>

* Document-order evaluation: `bone-default` / `per-*-shape-default` / `*-constraint-default` apply to subsequent matching elements; redefining them mid-file changes later defaults only.
* On-the-fly creation: a referenced skeleton node becomes a bone using the in-scope `bone-default`.
* Re-declaration is ignored and logged: *"bone is skipped"* in `hdtSMP64.log`.
* Within one constraint block, if several frame tags are present the **last one wins** (see [Constraint frames](39-‐-Constraint-frames-advanced)).
</details>

# Reuse settings instead of copy-pasting

Don't copy the same numbers onto every bone. Write a block of settings once, give it a name, and let other blocks start from it — then change only the bits that differ. Point a bone at a named block with `template`, or build one block on top of another with `extends`.

<details><summary>Exact terms</summary>

The `defaults` attribute group: optional `name` (unnamed = `""`) and `extends`. `extends` chains `*-default` blocks (inheritance); `template` on a bone/constraint selects the named default as its base. Both resolve against the named-key tables the schema enforces (e.g. `bone-default` names must be unique).
</details>

# See also

* [Bones — mass and weight](31-‐-Bones-mass-and-weight).
* [Constraint frames (advanced)](39-‐-Constraint-frames-advanced).
