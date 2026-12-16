# bible2 — a bibley undersea adventure

Robert Pelloni's project to take the Bible apart and put it back together so it makes sense.

## What this is

The Bible is a library written across centuries by many hands. bible2 reduces it to
**hierarchical primitives** — the smallest reusable units of meaning (actors, actions,
places, objects, relations, states) — and then **rewrites it from those primitives**:
same stories, same claims, expressed in a structure a modern reader can actually hold
in their head and navigate like a system.

"Undersea" is the working metaphor: the text is an ocean. Primitives are the water,
the currents, the creatures — dive below the surface wording and map what's actually
down there, then surface with a version that reads clean.

## Method

1. **Reduce.** Every passage is mapped to the primitives it uses. No primitive exists
   without at least one source passage; no passage is skipped because it is awkward.
2. **Organize.** Primitives live in a hierarchy (see `docs/PRIMITIVES.md`):
   Canon → Testament → Book → Narrative unit → Scene → Beat → Primitive.
3. **Rewrite.** Each narrative unit is rewritten using only defined primitives, in
   plain modern language, with the primitive map kept alongside so any sentence in
   the rewrite can be traced back to its sources.

## Rules

- The rewrite clarifies; it does not editorialize. Where the sources disagree with
  each other, the primitive map shows both — the disagreement is data, not a defect
  to be silently harmonized away.
- Primitives stay generic and minimal-assumption, the way a good systems library does:
  the same "covenant" primitive must work for Noah, Abraham, and Moses or it is not
  yet a primitive.
- Tooling, when it arrives, follows the workspace language policy: Go by default.

## Status

Founded Dec 16, 2026. Seed work: the primitive hierarchy (`docs/PRIMITIVES.md`) and
the first worked example, Genesis 1 (`examples/genesis-1.md`).

In progress: Genesis, book by book in narrative units under `books/genesis/`
(index: `books/genesis/README.md`). Units 1–14 are reduced and rewritten
(Gen 1:1 – 40:23); Unit 15 (Gen 41–47, Joseph rises; the family moves to
Egypt) is next.
