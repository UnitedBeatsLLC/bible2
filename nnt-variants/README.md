# NNT variants — imported record (Dec 20, 2026)

Imported per Robert's ruling (Dec 20, 2026, ~22:58 EST:
"Import the NNT variants into bible2 + bible4 — skip the
staging directory"). Sources: bible3's `nnt/runs/` (imported
there Dec 20, 2026, commit `27d846a`) and the
christocentric-wisdom-framework record. The bible4-stage
directory was NOT a source — it stays gated and untouched.

## Contents

- `mimo-v2.6-pro.md` — **Input B variant B2**: the MiMo v2.6
  Pro NNT run (Dec 18, 2026, via the Bifrost gateway).
  SHA-256 `074126df7591e3e3efec6557fa108d90f568a4e281847aee71b1049936d26f7a`
- `helium.md` — **REMOVED Dec 21, 2026** (was Input B variant
  B3: the Helium NNT run, Dec 19, 2026, Gemini web app;
  SHA-256 `1626c61348fca9b24f9bcfc9120ccb8098ecbcde67dc83db976556a2f50eea62`).
  See the removal record below.
- `SOURCE-README.md` — bible3's own `nnt/runs/README.md`,
  imported byte-identical as the source's own labeling of the
  two runs. SHA-256 `c9c3fa6f67403d92a0b7ff3485b6a36b0a8453dadf6a5ed64bd610389057a5ae`

## Status

These are **variants**, kept under their own labels. The
canonical NNT apparatus — Input B1, the Muse Wonder package
at pin `440c654` — is unchanged; it lives in bible3 and the
christocentric-wisdom-framework repo. Nothing in bible2 is
re-based on these files; bible2's corpus and registry do not
draw on them. This folder is a record, not an input.

This record also serves the **bible2.5** generation: bible2.5
is a generation inside bible2 and has no separate repository,
so the variants' bible2 home is their 2.5 home as well.

Roster note (Dec 20, 2026): the going-forward NNT set is Neon
+ Carbon, with Argon a named candidate; Helium is out of the
roster and its section was removed from robertpelloni.com/NNT.
Its run is preserved here as history — which is what a variants
record is for.

**Removal record (Dec 21, 2026).** The preservation above was
superseded by Robert's extension ruling (main chat, Dec 21,
2026 ~05:21 EST, widget-147462a1): "Remove helium.md from the
bible2 + bible4 imports too" — following the same morning's
removal of the B3 run from bible3 itself. `helium.md` is
therefore REMOVED from this import. The removal is from the
import, not from history: the file's hash is recorded above,
and the source of record remains in the
christocentric-wisdom-framework repo (`nnt/runs/helium.md` @
`1802c283`). The standing preference recorded with the
removals: only large flagship models in the NNT roster/runs.
B2 (MiMo) stands; B1 canonical is untouched.
