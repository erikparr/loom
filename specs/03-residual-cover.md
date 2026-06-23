# LOOM — Experiment 3: Is the Transformational Grammar Real? (Residual Cover on the Development)

**Working name:** LOOM v3.
**Deliverable:** a single self-contained `index.html` (vanilla JS + Tone.js via CDN, no build step). Reuse the v2 diatonic core, operators, parser, and cover loop verbatim; this spec adds the residual-cover harness, local-key normalization, and the development-section test on top.
**Audience:** the engineer/agent building this from scratch. Read the whole spec first. This builds directly on Experiment 2; §1 explains what v2 proved and what it conspicuously did **not**.

---

## 1. Purpose & the reframe (read first)

Experiment 2 introduced the right object — a **derivation**: an ordered set of operator-applications that reconstructs a melodic line — and the right test — a **falsifier** that compares the source's self-compression against a structure-destroying null. With the rigorous null (an **order-shuffle**: the source's own notes in random order, holding the pitch/duration distribution fixed and varying only order), the result was decisive:

```
Beethoven Op.18/1 Vln I, exposition:   78% coverage / 1.21×
  order-shuffle null:                   ~12% / ~0.98×
  random-walk null (soft):              ~71% / ~1.09×
```

The shuffle collapsing to ~12% while the real line holds at 78% is clean proof that **the cover measures order, not distribution.** That much is settled.

**But read the derivation, not just the falsifier.** Nearly every rule v2 selects is `repeat`. The first ~12 rules all restate the seed or a seed-fragment; only one or two are actual transformations (`invert`, `augment`). So what v2 rigorously validated is that **literal restatement is real** — which is exactly what Experiment 1 already found by frequency count (`repeat` was the only honest signal there too). The compression is correspondingly modest (1.21×): the line is being explained as *"the motif, restated ~20 times,"* not as a web of transformations.

The actual thesis of the whole project — that an existing score encodes a **transformational** grammar (inversion, retrograde, fragmentation, augmentation) usable for coherent development — **remains untested.** Two structural reasons it stayed hidden, both addressed here:

1. **Greedy bias.** Max-coverage always grabs a literal `repeat` first: it covers more notes per rule than any inverted or fragmented occurrence can. Transformations are only ever selected for spans `repeat` cannot reach, so the algorithm **structurally under-counts** them. The fix is to cover repeats first, *remove them*, then ask what the transformational operators reclaim from the **residual**.
2. **Wrong section.** The exposition states and repeats; Beethoven *transforms* the motif in the **development** (inversion, fragmentation, stretto, sequence). v2 was validated on the part that is mostly repetition and excluded the part where the grammar — if it exists — actually lives. The development modulates heavily, which is why v2 (single-key matching) couldn't go there. Experiment 3 makes **modulation handling in-scope** so the test can run where it matters.

> **The Experiment 3 question:** *After literal repetition is removed, do the transformational operators (invert, retrograde, augment, diminish, fragment-of-transform) explain a large fraction of the residual on the development section — and does that reclaim beat the same operators run on an order-shuffle null?*
>
> If yes: the transformational grammar is real and worth generating from (Experiment 4). If the operators reclaim little above chance: the "grammar" is `repeat` with theoretical decoration, and the project should stop claiming more than literal recurrence. **Either outcome is decisive and cheap.**

---

## 2. Scope

**In scope (v3):**
- Reuse v2's diatonic representation, six operators, MusicXML parser, greedy cover, scoring, and order-shuffle null.
- **Local-key normalization** (windowed key detection) so motif matching survives modulation — required to run on the development.
- **Two-phase residual cover:** Phase A covers literal repeats of the seed; Phase B covers the *residual* with transformational operators only.
- **Residual-reclaim metric** + per-operator attribution (validated by coverage, not frequency).
- **Development-section input:** a range selector + a built-in development excerpt of the test file.
- **The residual falsifier:** transform-reclaim on the real development vs. on the order-shuffle null. State the decision rule in the UI.

**Out of scope (leave seams — §13):**
- Generation (Experiment 4 — only meaningful if v3's verdict is positive).
- Full recursive derivation trees (still single-level: seed → occurrences).
- General (non-seed) motif discovery.
- Exact key-region segmentation from a theoretic analysis; v3 uses cheap windowed key detection and exposes its output for inspection.
- Polyphony / multiple simultaneous themes.

---

## 3. Tech constraints

Same as v2: single `index.html`, all inline, no bundler/framework, Tone.js via CDN for optional playback, Canvas 2D, no storage APIs, runs by opening the file. Carry the v2 engine over unchanged where possible and **diff against it in comments** so the new surface is auditable.

---

## 4. Local-key normalization (the enabler for the development)

The development modulates, so a fixed home-key scale assigns wrong diatonic positions in foreign-key regions, and a motif transposed/inverted into a new key stops matching. Fix: assign every note a **local key**, and compute its diatonic position relative to *that* key. Because diatonic intervals are key-relative, a motif restated or inverted in a foreign key then has the **same diatonic `iv`** as in the home key — and matching becomes modulation-invariant.

**Cheap, standard local-key detection (Krumhansl–Schmuckler):**
```js
// Major/minor key profiles (Krumhansl–Kessler), correlate a windowed pitch-class
// histogram against all 24 rotations; pick the best-correlating key.
const KK_MAJOR = [6.35,2.23,3.48,2.33,4.38,4.09,2.52,5.19,2.39,3.66,2.29,2.88];
const KK_MINOR = [6.33,2.68,3.52,5.38,2.60,3.53,2.54,4.75,3.98,2.69,3.34,3.17];

function localKeys(notes, win = 16) {
  // duration-weighted pc histogram in a sliding window centered on each note;
  // returns, per note, { rootPc, mode } of the best-correlated key.
  // win ≈ 16 notes balances responsiveness vs. stability; expose as a control.
}
```
Then `dpos` uses the note's **local** scale. Document the approximation: window key detection lags real modulations by ~half a window and can wobble on ambiguous passages; surface the detected key track in the UI so the user can see (and sanity-check) it. **v3 matches on major-mode diatonic position even in minor regions** (treat minor as its relative major's scale for position purposes) to keep the operator algebra single-mode; note this and leave full modal handling as a seam.

**Decision knob:** a toggle `localKey` (on/off). Off ⇒ v2 behavior (single home key). On ⇒ per-window key. The development test requires it **on**; keep off as the control to *show* that single-key matching is what crippled v2 on the development.

---

## 5. The residual-cover method (the core)

Two phases over the same line, using the same matcher and the v2 greedy loop, but with the operator set restricted per phase.

```
Phase A — literal repetition:
  coverA = greedyCover(line, patterns, operators = { repeat })
  residual = note indices NOT covered by Phase A

Phase B — transformation reclaim (on the residual only):
  Restrict matching to spans lying ENTIRELY within residual runs
  (a Phase-B occurrence may not reuse a note Phase A already explained).
  coverB = greedyCover(residual, patterns, operators = { invert, retrograde,
                                                          augment, diminish })
  (fragment is expressed by the pattern set, as in v2: seed + sub-fragments len≥3,
   so "inverted fragment", "retrograde fragment", etc. are all reachable.)
```

**Why two phases, not one weighted pass.** It removes the greedy bias by construction: `repeat` cannot shadow a transformation, because by Phase B every literal repeat is already spent. What Phase B covers is, by definition, material that is **not** literal recurrence but **is** a named transformation of the seed. That is precisely the quantity in dispute.

**Metrics:**
```
N            = notes in the (development) line
repeatCover  = |coverA spans| / N                  // literal recurrence (the v1/v2 result)
residualN    = N - |coverA spans|
reclaim      = |coverB spans| / residualN          // fraction of the NON-repeat
                                                    //   material explained by transformations
modelCost / compressionRatio computed over BOTH phases (§8 of v2), reported too.
```
`reclaim` is the headline number. `repeatCover` near-100% with `reclaim` ≈ 0 would mean "all repetition, no grammar." High `repeatCover` is **not** required on the development (it should be low — that's the point); what matters is `reclaim` on the residual.

**Per-operator attribution.** Tag each Phase-B rule by operator; report the residual fraction each reclaims: `reclaim_invert`, `reclaim_retrograde`, `reclaim_augment`, `reclaim_diminish`, and (via pattern length) how much comes from **fragments** vs. full-length transforms. This is the *validated* transformational fingerprint — every percentage point is backed by a real covered span, not a coincidence count.

**Coincidence guard for Phase B.** Transformations (especially short inverted fragments) are more prone to chance matches than literal repeats. Apply both: (a) the residual falsifier (§7) is the principal guard; (b) a per-phase `MIN_GAIN_B` (default **4**, higher than Phase A's 3) so a transformation must explain ≥4 contiguous residual notes to count. Expose both gains.

---

## 6. The development-section input

The grammar lives in the development; the test must run there.

- **Range selector.** Expose start/end as **measure numbers** (preferred — stable across parsers) with a note-index fallback. The parser already walks measures; record each note's source measure so a range filter is exact.
- **Built-in development excerpt.** Ship the development section of the test file (Beethoven Op.18 No.1 mvt. 1, Violin I) as a built-in source, with its measure range documented in a code comment. *The exact sonata boundaries must be confirmed against the score on build* — do not hardcode a guess; locate the development empirically (it begins after the exposition's closing material; for this movement the exposition repeats, so take the second-ending continuation onward) and pin the range in a comment with how it was determined. Provide exposition, development, and full-movement as selectable sources so the contrast is visible.
- **Seed stays the canonical opening motif** (first k notes of the movement, default k=6), regardless of which section is loaded. The development is covered by transformations of *that* seed.

---

## 7. The residual falsifier (the decision)

Run the **full two-phase pipeline** on three inputs and compare `reclaim`:

1. **Real development** (local-key on). Expectation if the thesis holds: `reclaim` is a large fraction of the residual.
2. **Order-shuffle null** of the development (same notes/durations, order destroyed), run through the identical two phases, **averaged over ≥5 draws** (control coverage has high variance — v2 lesson; average it). This is the chance level for transform-reclaim.
3. **(Reference) random-walk null**, key-matched — the soft null, for continuity with v2.

**Decision rule, stated in the UI:**
- **Transformational grammar is REAL** iff `reclaim_real` exceeds `reclaim_shuffle` by a clear margin (default: `reclaim_real ≥ reclaim_shuffle + 0.15` **and** `reclaim_real ≥ 0.25`) — i.e., transformations explain a substantial, non-chance share of the non-repeat material.
- **Grammar is DECORATION** iff `reclaim_real` is at or near `reclaim_shuffle` — the operators reclaim little the shuffle doesn't also reclaim by coincidence. Say so plainly; this retires the transformational claim and leaves "validated literal recurrence" as the project's honest result.

Report the per-operator attribution **alongside** the verdict so a positive result names *which* transformations are real (e.g., "inversion + fragmentation reclaim 38% of the residual; retrograde negligible").

---

## 8. Greedy-bias mitigations (beyond the two phases)

The phase split is the main fix; add two cheap robustness checks:
- **Operator-leave-one-out.** Re-run Phase B with each transformational operator removed; the drop in `reclaim` attributes marginal value to that operator (guards against one operator's matches being absorbable by another). Cheap and clarifying.
- **Determinism.** Keep v2's tie-break (rhythmic fidelity → simpler op → longer span → earlier location) so attribution is reproducible across runs.

---

## 9. Visualization

Make the residual structure legible:
1. **Two-layer cover roll.** Phase-A (`repeat`) notes drawn **dimmed/grey** (literal recurrence, already known to be real); Phase-B (transformation) notes drawn in a **categorical color per operator** (invert/retrograde/augment/diminish each a hue); still-uncovered residual = faint outline. The eye should see the development as "a backbone of restatement plus colored transformations filling the gaps" — or, if the thesis fails, as "grey backbone and mostly-empty residual."
2. **Reclaim scoreboard.** `repeatCover`, `residualN`, `reclaim` for the source vs. the order-shuffle null (averaged) vs. random-walk, side by side, with the verdict banner.
3. **Per-operator reclaim bars.** The validated transformational fingerprint (each bar = % of residual that operator explains), with the leave-one-out marginal as a tick.
4. **Local-key track** (optional strip under the roll): detected key per note, so modulation handling is inspectable.

---

## 10. Build milestones (each independently testable)

1. **M1 — Carry-over + measure tagging.** Import v2 engine; add source-measure to each parsed note; add measure-range filtering. Assert v2 fixtures still pass.
2. **M2 — Local-key detection.** Implement `localKeys`; render the key track; unit-test on a synthetic modulating line (state a motif in C, restate it transposed into G; with `localKey` on, both yield identical diatonic `iv`; off, they differ).
3. **M3 — Two-phase residual cover.** Phase A (repeat-only) → residual → Phase B (transforms-only, residual-confined). Unit-test on a synthetic line built as *(seed ×3) + (inverted seed ×2) + (fragment of retrograde ×2)*: Phase A reclaims the repeats, Phase B reclaims the transforms; `reclaim` ≈ the designed fraction.
4. **M4 — Residual falsifier.** Add the averaged order-shuffle and random-walk residual baselines; verdict banner with the §7 decision rule.
5. **M5 — Development input.** Built-in exposition / development / full sources; range selector; run the falsifier on the development with `localKey` on.
6. **M6 — Visualization.** Two-layer roll, reclaim scoreboard, per-operator bars + leave-one-out, key track.
7. **M7 — Polish.** Controls for `win`, `MIN_GAIN_A/B`, `localKey` toggle, seed length; optional Tone.js playback with Phase-A vs Phase-B notes timbrally distinct.

Usable at M4 on synthetic fixtures; M5 answers the real question.

---

## 11. Smoke-test fixtures + expected behavior

**(a) Synthetic two-phase, known split** (single key, no modulation):
```
seed = C D E (dpos iv [+1,+1]); line =
  [seed]·3   (repeats)         -> Phase A should cover all of these
  [invert]·2 (C B A, iv[-1,-1])-> Phase B reclaims
  [retrograde of seed]·2       -> Phase B reclaims
Expected: repeatCover ≈ 9/ (line length), reclaim ≈ 1.0 on the residual, 3 distinct
Phase-B operators attributed; order-shuffle reclaim ≈ 0.
```
**(b) Synthetic modulating** (M2 target): seed in C, exact transposed restatement in G. `localKey` on ⇒ Phase A covers both (same diatonic iv); off ⇒ only the C statement covered. This is the build-time proof that local-key normalization is doing its job.

Build-time assertions: (a) `reclaim_real > 0.8` and `reclaim_shuffle < 0.2`; (b) with `localKey` on, the transposed restatement is covered by Phase A.

---

## 12. Acceptance criteria

- Opens from `index.html`; v2 fixtures and self-tests still pass; M2/M3 synthetic assertions pass.
- Loads the real Beethoven Violin I file, selects the **development** section, runs the two-phase residual cover with local-key normalization, and reports `repeatCover`, `reclaim`, per-operator attribution, and the falsifier verdict.
- **The residual falsifier is decisive:** `reclaim` on the real development is shown against the averaged order-shuffle reclaim, and the UI states REAL vs DECORATION per §7. (Either verdict is a valid, informative outcome — the experiment's value is that it answers the question.)
- The two-layer cover roll visibly separates literal restatement (grey) from transformation (colored) on the residual.
- Turning `localKey` off visibly degrades development coverage — demonstrating that modulation, not absence of structure, was v2's limit there.

---

## 13. Extension seams (do not implement)

- **Generation (Experiment 4).** Only if v3 says the grammar is real: generate by recombining the *validated* operator set along a trajectory.
- **Recursive derivation.** A reclaimed sub-span becomes a named pattern covered by a smaller motif → derivation tree.
- **Modal/chromatic fidelity.** v3 normalizes minor→relative-major positions and ignores `alter`; a stricter mode honors mode and accidentals.
- **Learned key segmentation.** Replace windowed KK with HMM/Viterbi key tracking for cleaner modulation boundaries.
- **Cross-voice grammar.** Stretto/imitation across instruments (needs the polyphonic parse v1/v2 already produce).

---

## 14. One-paragraph summary for the implementer

Experiment 2 proved literal recurrence is real but left the transformational grammar untested, because greedy max-coverage front-loads `repeat` and because the test ran on the repetitive exposition, not the modulating development. Experiment 3 answers the real question. Add **local-key normalization** (windowed Krumhansl–Schmuckler key detection → diatonic positions relative to the local key) so motif matching survives modulation and the **development** section becomes testable. Then run a **two-phase residual cover**: Phase A explains literal repeats of the seed and removes them; Phase B covers only the **residual** using the transformational operators (invert, retrograde, augment, diminish, and their fragments). The headline metric is **reclaim** — the fraction of non-repeat material the transformations explain — with per-operator attribution backed by real covered spans. Decide with the **residual falsifier**: if reclaim on the real development clearly beats reclaim on an averaged order-shuffle null, the transformational grammar is real and Experiment 4 (generation) is warranted; if it doesn't beat chance, the grammar is decoration and the project's honest result is "validated literal recurrence." Visualize the development decomposing into a grey backbone of restatement plus colored transformations on the residual. Cheap to build, decisive either way.
