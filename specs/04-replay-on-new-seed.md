# LOOM — Experiment 4: Replay the Derivation on a New Seed (first generation experiment)

**Working name:** LOOM v4.
**Deliverable:** a single self-contained `index.html` (vanilla JS + Tone.js via CDN, no build step).
**Audience:** the engineer/agent building this from scratch with no prior context. Read the whole spec before writing code. This is the first *generation* experiment in the LOOM line; §1 explains the pivot and what it tests.

---

## 1. Purpose & the pivot (read first)

Experiments 1–3 validated **extraction**: we can reverse-engineer a real *derivation* from a score — an ordered set of rules `{operator, transposition, fragment, location}` that reconstructs the piece as transformations of a seed motif, scored by how much it explains (compression/coverage) and validated against a structure-destroying null. On Beethoven Op. 18/1 this was proven real and sequence-driven.

Nothing so far has tested **generation** — which is the entire reason the project exists. The thesis is: *a derivation is an editable program, so you can keep the program and swap the material.* Experiment 4 tests exactly that, in the cleanest possible form:

> **Take the derivation extracted from a source piece, substitute a NEW seed motif, and re-execute the program. Does it produce coherent, developmental material — "this new idea, developed in the source's manner" — rather than aleatoric mush?**

Why this is the right first generation experiment:
- **It reuses the trajectory you already extracted.** The derivation is *already* an ordered program (which operators, what transpositions, in what order, where). We do not need to invent a trajectory/form layer for v1 — we replay the one the cover recovered. (Whether that recovered order is *enough* is itself one of the findings — see §10.)
- **It directly tests the transfer/morph claim** — one piece's developmental syntax carried onto new material (the Cope/Hamanaka idea, made explicit).
- **It is the riskiest, highest-information step.** If a *real* grammar replayed on a new seed still sounds aleatoric, the "derivation as generative substrate" thesis is wrong, and you learn that cheaply. If it sounds developed, you've built the thing.

This build **reuses the Experiment 2/3 engine** (diatonic representation, operators, the compression-cover) to produce the derivation, then adds a replay module and an evaluation harness.

---

## 2. What it builds on (reuse from Exp 2/3)

Reuse verbatim if available; re-specified below where load-bearing:
- **Diatonic representation** (`buildScale`, `dpos`, `diatonicIv`, `fromDpos`) — scale-degree space, key-aware.
- **Operators** in diatonic space: `repeat, invert, retrograde, augment, diminish`, with `fragment` expressed via sub-patterns.
- **The compression-cover** (greedy residual cover) — produces the **derivation** (ordered rule list) we will replay.
- **MusicXML parser** — to load a source and (optionally) to import a new seed from a score.

If the Exp 2/3 code is not provided, implement these per the Exp 2 spec; they are unchanged here.

---

## 3. Scope

**In scope (v4):**
- Compute (or import) a **source derivation** via the Exp 2/3 cover.
- Provide a **new seed** (k notes; see §5 constraint).
- **Substitute** the new seed into the program and **render** the result.
- Three outputs for comparison: **ordered replay**, **shuffled-program** control, **aleatoric** baseline.
- **Self-evaluation:** run the Exp 2 cover on each generated output and report coverage/compression (objective), plus side-by-side playback (subjective).
- Visualization + playback of all three.

**Out of scope (leave seams — §11):**
- Inventing a trajectory/form model (we replay the extracted order; building a new arc is later).
- Timeline-exact onset placement (v4 concatenates in program order; see §7).
- Multi-motif replay (substituting new motifs for *discovered* non-seed patterns; v4 replays seed-derived rules only).
- Gap interpolation, voice/harmony, key modulation in the output.

---

## 4. Inputs

1. **Source** — a MusicXML score (default: Beethoven Op. 18/1 Violin I) or an embedded fixture. The Exp 2/3 cover runs on it to produce the derivation. Expose the section selector (exposition / development mm 115–161 / full) carried from Exp 3.
2. **New seed** `S'` — a short motif (default k = 6 to match the Op.18 seed; see §5). Provide a small built-in library (§9) and an optional "import first k notes of a loaded score" path.
3. **Output key** — default C major. Diatonic transpositions in the program are applied as scale-steps in this key.

---

## 5. New-seed substitution model (get this right)

The program references `seed` (the full k-note source motif) and `seed[a:b]` (fragments). To replay on a new seed:

**Constraint (v4):** the new seed `S'` must have the **same note count k** as the source seed. Substitution is then **positional**: source-seed note *i* ↔ new-seed note *i*, so `seed[a:b]` → `S'[a:b]` directly. (Unequal-length seeds via proportional index mapping is a §11 seam. Enforce equal k in the UI; default k = 6.)

`S'` is stored as `{ iv, dur }` in **diatonic** space of the **output key** (its own pitch content and rhythm). The program supplies *how it is transformed and deployed*; `S'` supplies *what is transformed*.

**Discovered-motif rules** (from Exp 3 Fix 3, patterns that are not the seed): in v4, **drop them** from the replay (they become gaps/rests), since they reference material the new seed doesn't provide. Report what fraction of the program was seed-derived vs dropped, so the user knows how much of the source's structure actually transferred. (Substituting a *second* new motif for discovered patterns is a §11 seam.)

---

## 6. Cover → replayable program (the non-obvious conversion)

The Exp 2/3 derivation is a **cover** — a set of explanatory spans that may **overlap** and leave **gaps** (it explains ~60–80% of the source, not a clean tiling). You cannot replay it linearly as-is. Convert it:

```
1. Keep only seed-derived rules (per §5). Record droppedFraction.
2. Sort rules by source onset (location).
3. Resolve overlaps — "first owner": walking left to right, a rule may only claim
   source-note positions not already claimed by an earlier-onset rule. If a rule's
   span is fully claimed, drop it. (This yields a non-overlapping ordered program.)
4. Gaps — source positions claimed by no rule become a REST of the source's
   duration at that position. The program is honest about what the grammar does
   not explain; it does not invent content there.
Result: program = ordered list of { operator, transposition, fragmentRange, sourceDur, isRest }.
```

`sourceDur` is the total duration the unit occupied in the source (used for gap rests and, optionally, timing — §7).

---

## 7. Replay / render

For each program step (in order), if `isRest`, emit a rest of `sourceDur`; else:

```
frag      = S'.slice(fragmentRange)                 // new-seed fragment (diatonic sig)
sig       = OPERATOR[step.operator](frag)           // apply the transform (same as Exp 2/3 ops)
anchorPos = baseDiatonicPos + step.transposition    // diatonic transposition carries directly
notes     = renderFromDpos(sig, anchorPos, outputKeyScale)   // -> MIDI via fromDpos
emit notes (durations come from sig.dur, i.e. S''s own rhythm under augment/diminish)
```

**Timing (v4):** concatenate units back-to-back in program order; rest steps insert a gap of `sourceDur`. This preserves **order, operator sequence, transpositions, and the new seed's rhythm** — the developmental essence — without the overlap/placement headaches of literal source onsets. (Onset-exact placement scaled by `|S'|/|seed|` is a §11 seam.)

**Range control:** keep `anchorPos` within a target register; octave-shift a whole unit if its mean exits `[lo, hi]`.

Output: a note list `[{midi, onset, dur}]` = the **ordered replay**.

---

## 8. Baselines (the controls — consistent with the Exp 2/3 order-shuffle logic)

Generate two more outputs from the **same new seed**:

1. **Shuffled-program** — the *same* set of program units (same operators, transpositions, durations) but in **randomized order** (and re-anchored). This is the critical control: it holds the operator vocabulary and transposition content fixed and varies **only the order**. If the ordered replay sounds more developmental than the shuffle, the derivation's *order* carries something. If they sound the same, the cover's order is not enough and an explicit trajectory layer is the next requirement (a real, informative result — see §10). Average/seed a few shuffles.
2. **Aleatoric** — the new seed developed by **random** operator choices at random transpositions (or a plain random walk over the output scale), same total length. The "surface-level" strawman.

---

## 9. Self-evaluation (close the loop — objective metric + listening)

**Objective:** run the **Exp 2 compression-cover on each generated output** (with `S'` as the seed) and report `coverage` + `compressionRatio` for: ordered replay, shuffled-program, aleatoric.

Interpretation:
- **Replay & shuffled-program should both compress markedly better than aleatoric.** Both are built from operators on `S'`, so both are motivically unified; aleatoric is not. This confirms the grammar produces unified material (the first thing to verify), but — note — compression **cannot** distinguish ordered from shuffled (both are equally derived). That distinction is §10.
- **Aleatoric compressionRatio ≈ 1.0**, coverage low. If it doesn't, your aleatoric baseline is accidentally too structured — fix it.

**Subjective (the part that tests order):** side-by-side playback of replay vs shuffled-program vs aleatoric vs the original source. The question for the listener: does the **ordered replay** read as *going somewhere* — a developed line — in a way the **shuffled-program** does not?

---

## 10. Decision rule / what each outcome means

Three layered findings, report all:

- **A — Grammar produces unified material?** Replay & shuffled-program compression ≫ aleatoric. If NO, even the operator vocabulary doesn't produce coherence — deep problem.
- **B — Replay reads as developmental (vs aleatoric)?** By ear: yes/no. If YES, the core thesis (derivation transfers to new material) holds.
- **C — Does ORDER matter (replay vs shuffled-program)?** By ear: does ordered beat shuffled? 
  - **If YES:** the extracted derivation order carries developmental direction — strong result; you can generate developmentally from a cover alone.
  - **If NO (likely):** the cover captures *what operations* but not a developmental *arc*; ordered ≈ shuffled means the next required piece is an explicit **trajectory layer** (the long-bracketed component). This is not a failure — it is the experiment telling you precisely what's still missing, having ruled out everything cheaper.

State the C outcome plainly. It is the single most informative thing this experiment produces.

---

## 11. Fixtures (self-checking, no file load)

**(a) Tiny source with a known program.** A seed stated, sequenced up a diatonic third, then inverted — so the cover yields a short, legible program; replaying it on a new seed must reproduce that structure (statement → sequence → inversion) with the new pitches.
```js
const FIXTURE_SOURCE_KEY = "C";
const FIXTURE_SOURCE = [
  {midi:60,dur:1},{midi:62,dur:1},{midi:64,dur:1},   // seed C D E
  {midi:62,dur:1},{midi:64,dur:1},{midi:65,dur:1},   // sequence +1 diatonic step
  {midi:64,dur:1},{midi:62,dur:1},{midi:60,dur:1},   // inversion of seed
];
```
**(b) Two contrasting new seeds (k = 6, C major).** Same Op.18 (or fixture) program, two different ideas → hear the program develop each.
```js
const NEW_SEED_STEPWISE = [{midi:60,dur:1},{midi:62,dur:0.5},{midi:64,dur:0.5},{midi:65,dur:1},{midi:64,dur:0.5},{midi:62,dur:0.5}]; // C D E F E D
const NEW_SEED_ANGULAR  = [{midi:60,dur:1},{midi:67,dur:0.5},{midi:64,dur:0.5},{midi:72,dur:1},{midi:67,dur:0.5},{midi:60,dur:0.5}]; // C G E C5 G C
```
Build-time assertions: on fixture (a), the program extracted is `[repeat, sequence(+1), invert]`; replaying it on `NEW_SEED_STEPWISE` yields 9 notes whose structure is statement / +1-step sequence / inversion of the new seed; aleatoric output's compression ≈ 1.0 while replay's is clearly higher.

---

## 12. Visualization & playback

- **Three stacked piano rolls:** ordered replay, shuffled-program, aleatoric — same horizontal scale, color units by the operator that produced them (so the replay shows a legible operator sequence; the shuffle shows it scrambled; aleatoric shows none).
- **Scoreboard:** coverage% + compressionRatio for each output, plus the source's own (from Exp 2) for reference; and `seed-derived vs dropped` fraction of the program (§5).
- **Playback:** Tone.js, a play button per output + "play source." `Tone.start()` on user gesture.

---

## 13. Build milestones

1. **M1 — Reuse engine.** Wire in Exp 2/3 diatonic rep, operators, cover. Verify the cover runs on fixture (a) and yields the expected `[repeat, sequence, invert]` program.
2. **M2 — Cover→program (§6).** Drop non-seed rules, sort, resolve overlaps (first-owner), mark gaps. Assert a non-overlapping ordered program.
3. **M3 — Substitute + render (§5, §7).** Replay the program on `NEW_SEED_STEPWISE`; assert structure matches statement/sequence/inversion.
4. **M4 — Baselines (§8).** Shuffled-program + aleatoric from the same seed.
5. **M5 — Self-eval (§9).** Run the cover on all three outputs; show the scoreboard; assert aleatoric ≈ 1.0 and replay clearly higher.
6. **M6 — Viz + playback (§12).**
7. **M7 — Real source.** Load Beethoven Op.18/1, section = development (mm 115–161); replay its program on both new seeds; render the §10 A/B/C findings.

Usable at M5 on fixtures; M7 is the real test.

---

## 14. Extension seams (do not implement)

- **Trajectory layer** — if §10 outcome C is "order doesn't matter," this becomes the next experiment: an explicit deployment arc (tension curve / position-dependent operator weighting) that *replaces* the cover's incidental order. The replay's program-ordering is the seam where it plugs in.
- **Unequal-length seeds** — proportional fragment-index mapping when `|S'| ≠ k`.
- **Multi-motif replay** — substitute new motifs for discovered (non-seed) patterns, not just the seed.
- **Onset-exact placement** — render at scaled source onsets instead of concatenation.
- **Cross-source grammar blend** — replay piece A's program with piece B's transposition profile, etc.

---

## 15. Acceptance criteria

- Opens from `index.html`; self-checks on fixtures (program from (a) = `[repeat, sequence, invert]`; replay reproduces that structure on the new seed; aleatoric compression ≈ 1.0, replay clearly higher).
- Produces three outputs (ordered replay, shuffled-program, aleatoric) from one new seed, with playback and three piano rolls.
- Loads Beethoven Op.18/1 development and replays its program on a new seed.
- Scoreboard reports compression/coverage for all three + source, and the seed-derived/dropped fraction.
- The UI states the §10 A/B/C findings, **especially C** (does order matter — replay vs shuffled-program), in plain language.

---

## 16. One-paragraph summary for the implementer

The derivation from Experiments 2/3 is an ordered program of operations on a seed. Convert that cover into a clean, non-overlapping, ordered program (drop non-seed rules, sort by onset, first-owner overlap resolution, gaps→rests). Substitute a **new** k-note seed positionally for the source seed, and re-execute the program: each step applies its operator and diatonic transposition to the corresponding fragment of the new seed, rendered through the diatonic scale of an output key, concatenated in program order. Generate two controls from the same seed — a **shuffled-program** (same operators/transpositions, order randomized) and an **aleatoric** baseline — then run the Experiment 2 compression-cover on all three. Replay and shuffled-program should compress far better than aleatoric (the grammar yields unified material); whether the **ordered** replay sounds more developmental than the **shuffled** one is the decisive finding — if yes, a cover alone can generate developmentally; if no, the next requirement is an explicit trajectory layer, and you'll have proven that by elimination. Visualize three stacked operator-colored piano rolls with playback; keep the program-order step pluggable, because that is exactly where a trajectory model will later live.
