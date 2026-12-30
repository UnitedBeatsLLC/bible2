# bible2 — THE HOLIER BIBLE, a bibley undersea adventure

Robert Pelloni's project to take the Bible apart and put it back together so it makes sense.

## Current status (Dec 29, 2026)

**COMPLETE — released and published.** The canon stands at
66 of 66 books: 325 narrative units, 873,260 words, every
book with its trivia layer (VERIFIED / SPLIT / TRADITION).
GitHub Release: *The Holier Bible* (`the-holier-bible-v1`,
regenerated to the completed canon Dec 21, 2026). Published
in full at https://robertpelloni.com/bible2/ and
https://robertpelloni.com/bible2/full-text/. The family
since grown from this corpus: Bible 2.5 (staged), Bible 3
(complete; regeneration on 2.5 ruled Dec 29, 2026), the
Modernized Retelling (in production, paused), Bible 4
(staged), Bible 5 (staged, public), and the two Condensed
editions (parallel; Genesis calibrated). Series note: the
Old Testament stands as book 4 of the series — three
Pre-Trilogy volumes precede it (Robert's ruling, Dec 26,
2026; see `docs/HOLY-BOOKS-SEQUENCE.md`). Print editions
are on HOLD until revenue/lift. A work of United Beats
Technology Company (United Beats LLC).

*The charter below (Method and Rules) is the founding text
of Dec 16, 2026 and stands verbatim.*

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

## Sources

The project charter never designated a base translation, and this note
records the actual state of affairs rather than retroactively inventing
one (added Dec 16, 2026, after the question was raised by the bible2 show
adaptation):

- **§2 Reductions quote the English Standard Version (ESV), in effect.**
  A spot-check on Dec 16, 2026 compared 12 quoted lines sampled across
  Genesis and Exodus unit files against the ESV text (via BibleGateway /
  esv.org): 12 of 12 matched the ESV word-for-word, modulo punctuation
  and the small-caps rendering of the divine name. Sample: Gen 3:13;
  35:10; 38:26; 40:8; 41:16; 50:20; 50:25; Ex 4:21; 4:25; 5:2; 9:16;
  12:11. Treat every §2 quotation as an ESV quotation for rights and
  credit purposes (ESV © Crossway) unless and until the project formally
  designates otherwise.
- **§3 Rewrites are original bible2 paraphrase**, written from the
  reductions; they are not quotations of any published translation.
- **§4 Disagreements / tensions** frequently work from the underlying
  Hebrew and from comparison across translations.
- Adaptations (including the bible2 show) should credit bible2 and derive
  dialogue from the §3 rewrites; §2 verbatim lifts are ESV quotation and
  fall under Crossway's permission policy.

## Music

**Music:** Hymn remixes by **Resurrecting Beats** — electronic-worship remixes of
public-domain hymns, generated and produced with **Hymnmania**, the custom hymn-remix
automation platform engineered by **Bob & Lum** (Robert Pelloni and Lumbros Kourlos).
Channel: Resurrecting Beats (@ResurrectingBeats) on YouTube. Hymn melodies and texts are
public domain except where a modern author is credited in the track list.

The full track list, the licensing notes, the short-form credit block for episode
descriptions, and the approved Bibley season pairings (Genesis — "God Is So Good";
Psalms — "Thy Word," with Dundee as fallback; Habakkuk — "God Is in His Holy Temple";
Matthew — "Emmanuel"; Luke — "Glory to God on High"; Acts — "I've Found The Way";
Revelation — "How Long O Lord") live in [`MUSIC-CREDITS.md`](MUSIC-CREDITS.md).
"Thy Word" is a copyrighted 1984 composition by Amy Grant & Michael W. Smith and is
credited exactly and fully there; it is not public domain. Winchester and Dundee stay
deliberately unpaired as season beds.

## Status

Founded Dec 16, 2026. Seed work: the primitive hierarchy (`docs/PRIMITIVES.md`) and
the first worked example, Genesis 1 (`examples/genesis-1.md`).

Genesis is complete: all 16 narrative units reduced and rewritten
(Gen 1:1 – 50:26) under `books/genesis/`, with a book-close summary in
`books/genesis/README.md`.

In progress: Exodus, under `books/exodus/` (index:
`books/exodus/README.md`; 12 units planned at Genesis granularity), with the
registry exactly as Genesis left it (21 primitives added beyond the seed
set, plus Harden, Test, Fear, and Forgive, added in Exodus; the open
candidates and their reopening tests are listed in `docs/PRIMITIVES.md`).

Exodus is complete: all 12 narrative units reduced and rewritten
(Ex 1:1 – 40:38) under `books/exodus/`, with a book-close summary in
`books/exodus/README.md`. Exodus added four primitives beyond Genesis's
21 — Harden, Test, Fear, and Forgive, each the resolution of a candidacy
opened earlier. Leviticus is complete: all 12 narrative units reduced
and rewritten (Lev 1:1 – 27:34) under `books/leviticus/`, with a
book-close summary in `books/leviticus/README.md`. Leviticus added no
primitives — the registry stands at 25 additions beyond the seed set —
and its candidacy work was closures: Clean/Unclean and Atonement both
considered, tested on their strongest evidence, and closed without
addition. Numbers is complete: 13 of 13 units reduced and rewritten
(Num 1:1 – 36:13) under `books/numbers/`, with the book close in that
folder's index. Numbers added Believe (Unit 6, at its named proving
ground, Num 14:11) — the registry stands at 26 additions beyond the
seed set. Deuteronomy is complete: 14 of 14 units reduced and
rewritten (Deut 1:1 – 34:12) under `books/deuteronomy/`, with the
book close in that folder's index. Deuteronomy added Love (Unit 6,
at the narrowed test of Deut 10:18–19) — the registry stands at 27
additions beyond the seed set.

**The Torah is complete** — Genesis, Exodus, Leviticus, Numbers,
Deuteronomy: five books, 67 narrative units. Joshua is complete:
12 of 12 units reduced and rewritten (Josh 1:1 – 24:33) under
`books/joshua/`, with the book close in that folder's index. Joshua
added no primitives and closed the Hide candidacy without addition
(Unit 1, on its named test at Josh 2) — the registry stands at 27
additions beyond the seed set. Judges is open: Units 1–2 reduced and
rewritten (Judg 1:1 – 21:25) under `books/judges/`, with the book
close in that folder's index. Judges added no primitives. Ruth is
complete: 2 of 2 units (Ruth 1:1 – 4:22) under `books/ruth/`, with
the book close in that folder's index; Ruth added no primitives and
logged one candidate (Hesed). First Samuel is open: Units 1–2
reduced and rewritten (1 Sam 1:1 – 31:13) under
`books/first-samuel/`, with the book close in that folder's index.
First Samuel added no primitives. Second Samuel is open: Units 1–2
reduced and rewritten (2 Sam 1:1 – 24:25) under
`books/second-samuel/`, with the book close in that folder's index.
Second Samuel added no primitives. First Kings is now in progress:
Units 1–10 (1 Kings 1:1 – 22:53) are reduced and rewritten under
`books/first-kings/`, with the book close in that folder's index.
First Kings added no primitives. Second Kings is now in progress:
Units 1–11 (2 Kings 1:1 – 25:30) are reduced and rewritten under
`books/second-kings/`, with the book close in that folder's index.
Second Kings added no primitives. First Chronicles is complete:
Units 1–8 (1 Chr 1:1 – 29:30) are
reduced and rewritten under `books/first-chronicles/`, with the
book close in that folder's index. First Chronicles added no
primitives. Second Chronicles is now in progress: Units 1–10
(2 Chr 1:1 – 36:23) are reduced and rewritten under
`books/second-chronicles/`, with the book close in that
folder's index. Second Chronicles added no primitives.
Ezra is complete: Units 1–4 (Ezra 1:1 – 10:44) are
reduced and rewritten under `books/ezra/`, with the book
close in that folder's index. Ezra added no primitives.
Nehemiah is complete: Units 1–4 (Neh 1:1 – 13:31)
are reduced and rewritten under `books/nehemiah/`, with the
book close in that folder's index. Nehemiah added no
primitives. Esther is complete: Units 1–4 (Esth 1:1 – 10:3) are
reduced and rewritten under `books/esther/`, with the book
close in that folder's index. Esther added no primitives.
Job is complete: Units 1–4 (Job 1:1 – 42:17) are
reduced and rewritten under `books/job/`, with the book
close in that folder's index. Job added no primitives.
Psalms is complete: Units 1–5 (Ps 1:1 – 150:6) are
reduced and rewritten under `books/psalms/`, with the
book close — including the Hesed candidacy's disposition
(closed without addition, reasoning at Psalms Unit 5 §5
and in the registry's candidate table) — in that folder's
index. Proverbs is complete: Units 1–3 (Prov 1:1 – 31:31)
are reduced and rewritten under `books/proverbs/`, with
the book close in that folder's index. Proverbs added no
primitives. Ecclesiastes is complete: Units 1–2 (Eccl 1:1 – 12:14)
are reduced and rewritten under `books/ecclesiastes/`,
with the book close in that folder's index. Ecclesiastes
added no primitives. Song of Songs is complete: Units 1–2 (Song 1:1 – 8:14)
are reduced and rewritten under `books/song-of-songs/`,
with the book close in that folder's index. Song of Songs
added no primitives. Isaiah is now in progress: Units 1–2 (Isa 1:1 – 12:6)
are reduced and rewritten under `books/isaiah/`; Units 3–4
(Isa 13:1 – 39:8, the oracles, the apocalypse, Hezekiah)
followed; Units 5–6 (Isa 40:1 – 66:24, comfort, the
servant, the new heavens) complete the book, with the
book close in that folder's index. Isaiah added no
primitives. Jeremiah is now in progress: Units 1–2
(Jer 1:1 – 20:18) are reduced and rewritten under
`books/jeremiah/`; Units 3–4 (Jer 21:1 – 33:26, kings, the
letter, the new covenant) followed; Units 5–6
(Jer 34:1 – 52:34, the fall, Egypt, the appendix) complete
the book, with the book close in that folder's index.
Jeremiah added no primitives. Lamentations is complete:
its single unit (Lam 1:1 – 5:22) is reduced and rewritten
under `books/lamentations/`, with the book close in that
folder's index. Lamentations added no primitives. Ezekiel
is now in progress: Units 1–2 (Ezek 1:1 – 17:24) are
reduced and rewritten under `books/ezekiel/`; Units 3–4
(Ezek 18:1 – 32:32) followed; Units 5–6 (Ezek 33:1 –
48:35) complete the book, with the book close in that
folder's index. Ezekiel added no primitives. Daniel is
now in progress: Units 1–2 (Dan 1:1 – 6:28) are reduced
and rewritten under `books/daniel/`; Units 3–4
(Dan 7:1 – 12:13) complete the book, with the book
close in that folder's index. Daniel added no
primitives. Hosea opens the twelve minor prophets:
Units 1–2 (Hos 1:1 – 10:15) are reduced and rewritten
under `books/hosea/`; Unit 3 (Hos 11:1 – 14:9)
completes the book, with the book close in that
folder's index. Hosea added no primitives. Joel
follows among the twelve: its single unit (Joel 1:1 –
3:21) is reduced and rewritten under `books/joel/`,
with the book close in that folder's index. Joel added
no primitives. Amos follows: Units 1–2 (Amos 1:1 –
6:14) are reduced and rewritten under `books/amos/`;
Unit 3 (Amos 7:1 – 9:15) completes the book, with
the book close in that folder's index. Amos added
no primitives. Obadiah follows among the twelve:
its single unit (Obad 1–21) is reduced and rewritten
under `books/obadiah/`, with the book close in that
folder's index. Obadiah added no primitives. Jonah
follows: Units 1–2 (Jonah 1:1 – 4:11) complete the
book, with the book close in that folder's index.
Jonah added no primitives. Micah follows: Units
1–2 (Mic 1:1 – 5:15) are reduced and rewritten
under `books/micah/`; Unit 3 (Mic 6:1 – 7:20)
completes the book, with the book close in that
folder's index. Micah added no primitives. Nahum
follows: Units 1–2 (Nah 1:1 – 3:19) complete the
book, with the book close in that folder's index.
Nahum added no primitives. Habakkuk follows:
Units 1–2 (Hab 1:1 – 3:19) complete the book, with
the book close in that folder's index. Habakkuk
added no primitives. Zephaniah follows: Units
1–2 (Zeph 1:1 – 3:20) complete the book, with the
book close in that folder's index. Zephaniah added
no primitives. Haggai follows: Unit 1 (Hag 1:1 –
2:23) completes the book, with the book close in
that folder's index. Haggai added no primitives.
Zechariah opens: Units 1–2 (Zech 1:1 – 8:23) are
under `books/zechariah/`; Units 3–4 (Zech 9:1 –
14:21) complete the book, with the book close in
that folder's index. Zechariah added no
primitives. Malachi follows: Units 1–2 (Mal 1:1 –
4:6) complete the book, with the book close in
that folder's index. Malachi added no primitives.
**With Malachi, the Old Testament is complete —
all 39 books. The New Testament follows, Matthew
first.** Matthew opens: Units 1–2 (Matt 1:1 –
7:29) are under `books/matthew/`; Units 3–4
(Matt 8:1 – 13:58) follow; Units 5–6 (Matt
14:1 – 22:46) follow; Units 7–8 (Matt 23:1 –
28:20) complete the book, with the book close
in that folder's index. Matthew added no
primitives. Mark opens: Units 1–2 (Mark 1:1 –
8:26) are under `books/mark/`; Units 3–4
(Mark 8:27 – 16:8) complete the book, with
the book close in that folder's index and
the longer ending logged in Unit 4 §4. Mark
added no primitives. Luke opens: Units
1–2 (Luke 1:1 – 8:56) are under
`books/luke/`; Units 3–4 (Luke 9:1 – 18:30)
follow; Units 5–6 (Luke 18:31 – 24:53)
complete the book, with the book close in
that folder's index. Luke added no
primitives. John opens: Units 1–2
(John 1:1 – 8:59) are under
`books/john/`; Units 3–4 (John 9:1 –
17:26) follow; Unit 5 (John 18:1 –
21:25) and the book close complete
John. Acts opens: Units 1–2 (Acts
1:1 – 9:31) are under `books/acts/`;
Units 3–4 (Acts 9:32 – 15:35)
follow; Units 5–6 (Acts 15:36 –
23:35) follow; Unit 7 (Acts 24:1 –
28:31) and the book close complete
Acts. Romans Units 1–2
(Rom 1:1 – 5:21) follow; Units 3–4
(Rom 6:1 – 11:36) follow; Unit 5
(Rom 12:1 – 16:27) and the book
close complete Romans.
1 Corinthians Units 1–2
(1 Cor 1:1 – 7:40) follow; Units
3–4 (1 Cor 8:1 – 14:40) follow;
Unit 5 (1 Cor 15:1 – 16:24) and
the book close complete
1 Corinthians. 2 Corinthians
Units 1–2 (2 Cor 1:1 – 5:21)
follow; Units 3–4 (2 Cor 6:1 –
13:14) and the book close
complete 2 Corinthians.
Galatians Units 1–2 (Gal 1:1 –
4:31) follow; Unit 3 (Gal 5:1 –
6:18) and the book close
complete Galatians. Ephesians
Units 1–2 (Eph 1:1 – 5:21)
follow; Unit 3 (Eph 5:22 –
6:24) and the book close
complete Ephesians.
Philippians Units 1–2 (Phil 1:1 –
3:21) follow; Unit 3 (Phil 4:1 –
4:23) and the book close complete
Philippians — the first book closed
with the trivia layer in place.
Colossians Units 1–3 (Col 1:1 –
4:18) and the book close complete
Colossians. 1 Thessalonians and
2 Thessalonians and 1 Timothy each
follow in three units with their
book closes, trivia included.
2 Timothy Units 1–3 (2 Tim 1:1 –
4:22) and the book close complete
2 Timothy. Titus Units 1–2 (Titus 1:1 –
3:15) and the book close complete
Titus. Philemon Unit 1 (Phlm 1 –
25) and the book close complete
Philemon. Hebrews Units 1–5
(Heb 1:1 – 13:25) and the book
close complete Hebrews. James Units
1–3 (Jas 1:1 – 5:20) and the book
close complete James. 1 Peter Units
1–3 (1 Pet 1:1 – 5:14) and the book
close complete 1 Peter. 2 Peter Units
1–2 (2 Pet 1:1 – 3:18) and the book
close complete 2 Peter. 1 John Units
1–3 (1 John 1:1 – 5:21) and the book
close complete 1 John. 2 John Unit 1
(2 John 1–13) and the book close
complete 2 John. 3 John Unit 1
(3 John 1–14) and the book close
complete 3 John. Jude Unit 1 (Jude
1–25) and the book close complete
Jude. Revelation Units 1–6 (Rev
1:1 – 22:21) and the book close
complete Revelation — and with it
the whole Bible: 66 of 66 books,
Genesis to Revelation, every book
reduced and rewritten, every book
with its trivia layer (natively
from Philippians on, by the R1–R7
retrofits before). The registry
closes at 27 additions beyond the
seed set, none added after
Deuteronomy.
`MASTER-SUMMARY.md` at the root
compiles all 66 completed books'
closing summaries.

**Scope (Dec 16, 2026):** Robert's direction — "bible2 keep going
full thing and then do the quran why not" — sets the full canon as
the mandate, with the Quran as the successor work after Revelation.
See `docs/ROADMAP.md` for the recorded direction and the Quran
phase's open design questions (held open, not settled).

**Latest state (Dec 21, 2026 — superseded by the Dec 29, 2026 status above):** the canon is COMPLETE — 66 of 66
books, closed Dec 20, 2026, and the primitive registry closed with
it (27 additions beyond the seed set; the set's sufficiency across
all 66 books is the reduction program's final finding).
`THE-HOLIER-BIBLE.md` has been regenerated to the completed
canon, and the GitHub Release "The Holier Bible"
(`the-holier-bible-v1`) carries the completed-canon edition
statement, its tag retargeted to the completed tree. The NNT
variant runs (MiMo v2.6 Pro, Helium) are preserved under
`nnt-variants/` as a variants record — B1 (Muse Wonder) remains
the canonical apparatus, and nothing was re-based. The Quran
phase's design questions are ANSWERED (see `docs/ROADMAP.md`):
Pickthall (1930) as base, traditional Uthmanic ordering, one
primitive registry across canons. **The complete text is
published at
https://robertpelloni.com/bible2/full-text/** (index, all 66
book pages, and the Master Summary).

## Origins layer (added Dec 20, 2026)

`docs/ORIGINS.md` carries an origins entry for each of the 66
books (tradition/authorship, era, language, earliest witnesses,
translation-base note), and `docs/GROUPINGS.md` treats the
collections themselves — the Old Testament's groupings and the
Tanakh's, the New Testament's, and the grouping level of the
other corpora in the holy-books program (Quran, Sumerian
corpus, Hindu texts, Buddhist sutras, Taoist/Confucian texts,
Talmud), whose per-book dossiers live in their own repos.
