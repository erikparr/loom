# LOOM v3 — PATCH / ADDENDUM to `loom-experiment-3-spec.md`

Apply these changes on top of the v3 spec **before building**. They fix a single class of problem: as written, v3 can trustworthily prove the grammar **REAL**, but a **DECORATION** verdict would be ambiguous (false-negative-prone). The patch makes a negative verdict interpretable and pins the empirically-located test range. Section references are to the v3 spec.

---

## A. Development test window (replaces the "locate empirically" note in §6)

Located from the score (Beethoven Op. 18 No. 1, mvt. 1, Violin I):

- **Exposition: mm. 1–114** — ends at a `repeat dir=backward` barline at m114; no first/second endings, so the development continues at m115.
- **Development test window (USE THIS): mm. 115–161 = Violin I note indices 506–718 (213 notes).**
- **Recapitulation onset: m162** (note index 719) — the opening motif returns at original pitch here for the first time since the exposition.

**Why 161, not the textbook ~178.** The opening motif `[F F G F E F]` appears at original pitch only at mm. 1, 3, 9, 11, then **nowhere until m162**. Accidental density (a modulation proxy) peaks across mm. 115–160 (the most chromatic region of the movement, max in mm. 153–160) and collapses at m161+. So mm. 115–161 is the span where the motif is *only* ever transposed/transformed — the ideal residual-test window. Extending to m178 pulls the m162 tonic motif-return into the window, where it would be captured as a literal `repeat` in Phase A and contaminate the residual. **Pin `DEV_RANGE = mm 115–161 (notes 506–718)` in a comment with this reasoning.** Keep exposition (1–114) and full-movement as alternate selectable sources.

---

## B. Fix 1 — make transposition/sequence VISIBLE (patches §5; this is the most important change)

The v3 Phase A (`repeat`) silently absorbs far more than literal restatement. Because diatonic-`iv` matching is transposition-invariant, **every transposition of the motif — including sequences (a fragment restated at rising pitch levels, the #1 Classical development device) and plain fragmentation — matches as `repeat`.** So Phase B is left to reclaim only the rare non-transpositional transforms (inversion, retrograde, augmentation, diminution). The experiment therefore tests a much narrower question than "is the transformational grammar real," and a low `reclaim` could simply mean "this movement develops by sequence, not inversion" — a true musicological fact, **not** decoration.

Fix: **sub-classify every `repeat`-match by its transposition**, and report recurrence as two distinct buckets.

For each repeat occurrence found at line offset `j` for pattern `P`:
```
transposition = dpos(line[firstNoteOfSpan]).pos  -  dpos(P[0]).pos   // in local-diatonic steps
  transposition === 0  -> LITERAL bucket   (same-register restatement)
  transposition !== 0  -> SEQUENCE/TRANSPOSITION bucket
```
Additionally flag a **sequence run**: ≥2 consecutive (in time) transposed occurrences of the same pattern whose transpositions form a roughly constant step. Count their coverage under `sequence`.

**Revised phase/report structure:**
```
Phase A  (repeat, any transposition)  -> split coverage into:
   literalCover      = coverage by transposition-0 occurrences
   sequenceCover     = coverage by transposition≠0 occurrences (sequence runs flagged)
residual = notes covered by NEITHER above
Phase B  (invert, retrograde, augment, diminish) on residual:
   transformReclaim  = |coverB| / |residual|
```
Headline is now a **four-way split of the development**: `literal / sequence / transform / uncovered`. This makes "develops by sequence" directly readable instead of hidden inside `repeat`.

*Subtlety to note in code:* with local-key normalization ON, "transposition 0" means *same local scale-degree*, so across a modulation the literal/sequence split is relative to local function. For the development verdict the load-bearing distinction is **recurrence (literal+sequence) vs transformation**, with the literal/sequence sub-split reported as diagnostic. State this.

---

## C. Fix 3 — broaden the Phase-S/B pattern set (patches §5/§6)

v3 anchors all patterns to the opening motif. But development often works a **secondary or transition motif**, so a low reclaim might mean "the *opening* seed isn't what's developed," not "nothing is developed."

Add light, bounded motif discovery to the pattern set:
```
patterns = { seed, seed-fragments(len≥3) }                 // v3 set
         ∪ { topK most frequent diatonic-iv n-grams (len 4–6) within DEV_RANGE }, K = 3
```
Tag each discovered pattern `discovered#1..3`; keep seed-derived vs discovered **labeled separately** in all coverage/reclaim reporting, so the result can say *which* material carries the development. Only if **both** seed-derived and discovered patterns fail to beat the null is a negative verdict about the method rather than about the opening seed.

(This is not full COSIATEC — just the top-K repeated fragments. General motif discovery remains a §13 seam.)

---

## D. Fix 4 — pin the null × local-key interaction (patches §7)

The order-shuffle destroys note order, so running windowed key detection **on the shuffle** produces a meaningless key track, and the null's diatonic positions would be computed under a different, noise-driven representation than the real line — confounding the comparison.

Fix: **hold the real line's per-note local-key track fixed when constructing the null.** Shuffle only the `(midi, dur)` pairs; keep each *position's* detected local key from the real line, and compute the null's `dpos` under that same key track. (Equivalently: never re-run `localKeys` on shuffled input.) This isolates the variable under test — motivic order — and keeps the diatonic frame identical between source and null. Keep the ≥5-draw averaging already in §7.

---

## E. Fix 2 — revised verdict logic (REPLACES the §7 decision rule)

Decide on **two separate questions**, reported distinctly. Both compare against the averaged, key-track-fixed order-shuffle null (§D).

**Q1 — Is there developmental grammar beyond literal restatement?**
`developCover = sequenceCover + (transformReclaim · residualFraction)` — i.e., all non-literal motivic explanation.
- **REAL (developmental)** iff `literalCover` is low on the development AND `developCover_real ≥ developCover_shuffle + 0.15` and `developCover_real ≥ 0.25`.
- Report whether it is **sequence-driven**, **transform-driven**, or both, from the four-way split.

**Q2 — Are non-transpositional transforms (invert/retro/aug/dim) specifically real?**
- **TRANSFORMS REAL** iff `transformReclaim_real ≥ transformReclaim_shuffle + 0.15` and `≥ 0.25`, with per-operator attribution (§5/§8) naming which.

**Interpreting a low `transformReclaim` (the critical fix):**
- If `sequenceCover` is high but `transformReclaim` is low → **"this movement develops by sequence/fragmentation, not inversion/retrograde."** This is a *positive, true* result about Op. 18/1 and early-Classical practice — **NOT** "the transformational-grammar idea is decoration." The UI must say this, not retire the claim.
- Only if **both** `sequenceCover` and `transformReclaim` fail to beat the null **across seed-derived and discovered patterns** is the strong negative ("no recoverable developmental grammar here") warranted — and even then it is a statement about *this movement*, not the project.

In short: v3's original "DECORATION retires the transformational claim" is over-reach. The honest negative is narrow and movement-specific; the honest positive can be sequence-driven and still counts.

---

## F. Acceptance-criteria delta (patches §12)

- Development run reports the **four-way split** (literal / sequence / transform / uncovered), not a single `reclaim`.
- Verdict answers **Q1 and Q2 separately**, with the sequence-vs-transform interpretation stated per §E (no DECORATION conclusion when sequence is high).
- Null is built with the **fixed key track** (§D); shuffle never re-keyed.
- Coverage reported **seed-derived vs discovered** separately (§C).
- `DEV_RANGE = mm 115–161` pinned with reasoning (§A).

---

## G. One-paragraph summary of the patch

v3's residual cover is the right greedy-bias fix, but its Phase A absorbs transposition, sequence, and fragmentation into `repeat`, leaving Phase B to test only the rarest transforms — so a low reclaim is ambiguous. This patch: (A) pins the empirically-located development window (mm. 115–161, notes 506–718) which excludes the m162 tonic motif-return; (B) splits recurrence into **literal vs sequence/transposition** so the development's actual workhorse is visible; (C) broadens patterns with top-3 discovered motifs so a negative isn't just "the opening seed isn't the developed material"; (D) fixes the null so its diatonic frame matches the source; and (E) replaces the verdict so a sequence-driven development reads as a *positive* result and the strong-negative is correctly narrowed to "no recoverable grammar in this movement," never a project-level retirement. With the patch, both a REAL and a DECORATION verdict are trustworthy and correctly scoped.
