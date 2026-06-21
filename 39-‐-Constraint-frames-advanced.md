> **You usually don't need this.** Frames only matter when a constraint behaves oddly and you suspect its reference point is in the wrong place. If your physics works, skip this page.

# Where is the joint anchored?

A constraint joins two bones, A and B. The "frame" is the shared anchor — a point and orientation the joint measures everything against. You author it in *one* body's local space and FSMP works out the matching frame for the other.

# Two separate questions

People conflate two things that are actually independent:

1. **Where do I write the anchor?** — `frameInA`, `frameInB`, or `frameInLerp` (somewhere between them).
2. **Which body is the linear reference?** — `useLinearReferenceFrameA`.

You can mix them freely (e.g. author the frame in A but reference B).

<details><summary>Exact terms</summary>

* `frameInB` is the runtime default (identity if omitted). `frameInA` authors the frame in A's space; `frameInLerp` interpolates (`translationLerp` / `rotationLerp`: 0 = A, 1 = B; both 1 ≡ `frameInB`).
* If multiple frame tags appear in one constraint, the **last wins**; best practice is one per constraint.
* `useLinearReferenceFrameA` (default false): false = body B is the linear reference frame, true = body A. Independent of which frame tag you used.
</details>

# See also

* [How your XML becomes physics](32-‐-How-your-XML-becomes-physics) — the "last frame tag wins" rule.
* [Limits and soft limits](34-‐-Limits-and-soft-limits).
