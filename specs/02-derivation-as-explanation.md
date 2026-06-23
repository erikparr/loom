# LOOM — Experiment 2: Derivation-as-Explanation (Compression Cover)

**Working name:** LOOM v2.
**Deliverable:** a single self-contained `index.html` (vanilla JS + Tone.js via CDN, no build step).
**Audience:** the engineer/agent building this from scratch with no prior context. Read the whole spec before writing code. This supersedes Experiment 1; §1 explains why.

---

## 1. Purpose & the reframe (read first — it determines the whole design)

We are analyzing a monophonic melodic line from a score and trying to extract the **developmental grammar** behind it: the small set of transformation operations (repeat, invert, retrograde, augment, diminish, fragment) that a composer used to build a piece from a tiny seed motif.

**Experiment 1 did this by frequency-counting** — for each operator, count how many times a transformed copy of the seed appears in the line, normalize to weights. It had a fatal conceptual flaw, confirmed empirically: *frequency-counting rewards coincidence.* Matching used semitone intervals with a tolerance; at the tolerance needed to detect diatonic inversions, random fragments satisfied the inverted/retrograde template by chance, and the "grammar" inflated with noise (on a real Beethoven movement, at tolerance ±2 the counts for repeat ≈ invert ≈ retrograde — almost all spurious). The exact-repeat count was real and strong (the opening motif recurred **17 times** exactly), but everything past literal repetition was numerology.

**Experiment 2 changes the question.** Instead of *"how often does each operator appear?"* we ask:

> **"What is the smallest set of operator-applications that *reconstructs* the most of the source?"**

This single reframe fixes the flaw:

- **Self-validating.** An operator-application only earns a place in the derivation if it *explains a real contiguous span of the actual piece.* A coincidental inverted fragment doesn't help reconstruction unless it's genuinely part of how the piece is built. Coverage punishes exactly the noise that frequency-counting rewarded.
- **It produces the real object — a derivation,** not a histogram: an ordered set of rules `{pattern, operator, location}` that regenerates the source. That is the editable/inspectable object the whole project is ultimately about.
- **Objective score.** Two numbers: % of notes reconstructed (coverage) and a compression ratio (notes ÷ description-length). No tolerance knob, no subjective fingerprint.

This is the Meredith/COSIATEC minimum-description-length lineage: discovering structure by compressing it. Compression *is* the measure of how motivically unified a piece is.

**Plus the representation fix that makes it work:** match in **diatonic scale-degree space**, not semitones. A diatonic third is "+2 scale steps" whether it's major or minor, so inversion (negate the steps) and retrograde become **exactly** detectable with *no tolerance and no spurious matches*. The diatonic representation is what lets us drop the tolerance knob entirely. This is load-bearing, not cosmetic.

---

## 2. Scope

**In scope (v2):**
- Parse a monophonic line from a MusicXML score (reuse Experiment 1's parser if available; it is re-specified in §7 for self-containment).
- Diatonic (scale-degree) representation of the line and of motifs.
- Six operators redefined in diatonic space.
- A greedy **compression-cover** algorithm that explains the line as transformations of a seed (and its fragments).
- Scoring: coverage % and compression ratio.
- A **falsifier**: real Beethoven vs. a key-matched random-walk control. Beethoven must compress meaningfully better, or the approach is dead.
- Visualization of the cover (each source note colored by the rule that explains it) + the rule list + the two scores.

**Out of scope (leave seams — see §12):**
- Generation/trajectory (that is Experiment 3, and only meaningful once the derivation is proven real here).
- Full recursive tree derivation (v2 is single-level: seed → occurrences; recursion is the primary seam).
- Discovering arbitrary motifs (v2's pattern set = the seed and its fragments; general motif discovery is a seam).
- Polyphony, harmony, multiple keys/modulation (assume one key for the line; modulation handling is a seam).

---

## 3. Tech constraints

- **Single `index.html`.** All HTML/CSS/JS inline. No bundler, no framework.
- **Tone.js** via CDN for optional playback: `https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js`.
- Vanilla JS, Canvas 2D for visualization. No other dependencies. No browser storage APIs.
- Must run by opening the file in a browser; audio (if used) starts on a user gesture (`Tone.start()` in a click handler).

---

## 4. Diatonic representation (the load-bearing fix)

Build a full-range array of the key's scale tones, then represent every pitch by its **index into that array** (its diatonic position). Diatonic intervals are differences of indices. This is exact and key-aware.

```js
const MAJOR = [0, 2, 4, 5, 7, 9, 11];
const KEY_PC = { C:0,"C#":1,D:2,Eb:3,E:4,F:5,"F#":6,G:7,Ab:8,A:9,Bb:10,B:11 };

// Ascending MIDI scale tones across the full range for the given key.
function buildScale(keyRootPc) {
  const pcs = new Set(MAJOR.map(s => (keyRootPc + s) % 12));
  const notes = [];
  for (let m = 0; m <= 127; m++) if (pcs.has(m % 12)) notes.push(m);
  return notes;
}

// Diatonic position of a MIDI note = index of the largest scale tone <= midi,
// plus a chromatic `alter` (0 for in-key notes, >0 for accidentals above).
function dpos(midi, scale) {
  let idx = 0;
  while (idx + 1 < scale.length && scale[idx + 1] <= midi) idx++;
  return { pos: idx, alter: midi - scale[idx] };
}

// Diatonic interval sequence of a note list (length k -> k-1 diatonic steps).
function diatonicIv(notes, scale) {
  const p = notes.map(n => dpos(n.midi, scale).pos);
  return p.slice(1).map((x, i) => x - p[i]);
}

// Render a diatonic-position sequence back to MIDI.
function fromDpos(positions, scale) {
  return positions.map(p => scale[clamp(p, 0, scale.length - 1)]);
}
```

**Why this is the whole game:** matching on `diatonicIv` is **exact** (equality, no tolerance). A diatonic inversion is a clean negation of diatonic steps; a coincidental semitone match can no longer sneak in. Experiment 1's spurious grammar problem disappears because the slack that caused it is gone.

**Chromatic notes (accidentals).** v2 matches on diatonic position only (the `pos` field), treating an accidental as its nearest diatonic degree. Record `alter` but do **not** require it to match for a cover in v2 (note this approximation in code; exact-chromatic covers are a seam). This means a passage with a raised leading tone still matches its diatonic skeleton — usually what you want for motivic identity.

**Key.** Take the key as a UI input (default from the file's `<key><fifths>` if present, else `F` for the Beethoven test file). Single key for the whole line in v2.

---

## 5. Operators in diatonic space

Operators act on a **signature** `{ iv, dur }` where `iv` is now a **diatonic** interval sequence (from §4) and `dur` is the duration list. Forms are identical to Experiment 1 but the intervals are diatonic, so they are now musically correct.

| Operator | `iv` transform | `dur` transform |
|---|---|---|
| `repeat` | unchanged | unchanged |
| `invert` | `iv.map(x => -x)` (diatonic inversion) | unchanged |
| `retrograde` | `[...iv].reverse().map(x => -x)` (reverse **and** negate) | `[...dur].reverse()` |
| `augment` | unchanged | `dur.map(d => d * 2)` |
| `diminish` | unchanged | `dur.map(d => d * 0.5)` |
| `fragment(a,b)` | `iv.slice(a, b-1)` | `dur.slice(a, b)` |

`retrograde` correctness check: notes diatonic-positions `[0, 2, 1]` → `iv [+2, -1]`. Retrograde notes `[1, 2, 0]` → `iv [+1, -2]`. `reverse([+2,-1]) = [-1,+2]`, negate → `[+1,-2]`. ✓ Unit-test this.

Matching is **exact** on diatonic `iv` (no tolerance). For `augment`/`diminish`, additionally require the matched span's total duration ÷ seed's total duration ≈ 2.0 / 0.5 within ±15%.

---

## 6. The compression-cover algorithm (the core)

Find a small derivation `D` = ordered list of rules that reconstructs as many notes as possible. A **rule** = `{ pattern, operator, location, span }`: applying `operator` to `pattern` and anchoring it at `location` reproduces the notes at `span` (a contiguous index range of the line).

**Candidate pattern set (v2):** the seed plus its contiguous sub-fragments of length ≥ 3.
```
patterns = [ seed ] ∪ { seed.slice(a, b) : 0 ≤ a, a+3 ≤ b ≤ seed.length }
```
(General motif discovery — patterns not derived from the seed — is a seam, §12.)

**Match finding.** For a pattern `P` and operator `O`, compute `targetIv = O(diatonicSig(P)).iv`. Slide over the line's diatonic interval sequence; a match at offset `j` requires exact equality `lineIv[j+t] === targetIv[t]` for all `t`, never crossing a phrase boundary (rest). The matched span covers notes `[j .. j + targetIv.length]` (that many + 1 notes). For `augment`/`diminish`, also apply the duration-ratio gate.

**Greedy cover loop:**
```
uncovered = Set(all note indices 0..N-1)
derivation = []
loop:
  best = null; bestGain = 0
  for P in patterns:
    for O in [repeat, invert, retrograde, augment, diminish]:
      for each match location j of (P,O):
        span = indices [j .. j + len]
        gain = | span ∩ uncovered |          // NEW notes this occurrence explains
        if gain > bestGain: best = {P,O,j,span}; bestGain = gain
  if bestGain < MIN_GAIN (default 3): break   // nothing explanatory left
  derivation.push(best)
  for i in best.span: uncovered.delete(i)
coverage = (N - uncovered.size) / N
```

Notes:
- Greedy max-coverage is the right v2 heuristic (true MDL-optimal cover is NP-hard; greedy is the standard COSIATEC-style approximation). Comment this.
- The **first** rule chosen is typically `repeat` of the full seed (it explains the most), then progressively smaller/transformed units fill in. That ordering is itself informative — it is the derivation.
- `MIN_GAIN` prevents 1–2 note "explanations" that are just coincidence. Expose it as a slider (2–5); default 3.
- Tie-break equal gains by: prefer simpler operator (`repeat` < `invert`/`retrograde` < `augment`/`diminish`), then longer span, then earlier location. Determinism matters for reproducibility.

---

## 7. MusicXML parser (reuse from Experiment 1; re-specified for self-containment)

`DOMParser` on the XML string. Read `<divisions>` (ticks/quarter; may redefine mid-part). Walk `<part>`→`<measure>`→children in order with a time cursor; `<backup>`/`<forward>` move the cursor. For each `<note>`: `<rest>` advances cursor and marks the next pitched note as a **phrase start** (covers must not cross these); `<chord>` sounds with the previous note (keep the highest pitch, don't advance cursor); tied notes extend the previous same-pitch note's duration. Pitch→MIDI: `12*(octave+1) + {C:0,D:2,E:4,F:5,G:7,A:9,B:11}[step] + (alter||0)`. Group by `<voice>`; default-select the voice with the most notes. Output `[{midi, dur}]` (compute running onsets) plus a `Set` of phrase-start indices.

Test file: the Violin I line of Beethoven String Quartet Op. 18 No. 1, mvt. 1 (user will provide `beethoven_violin1_only.musicxml`; ~1,362 notes, key **F major**, `<divisions>` = 4). This movement is built obsessively from one turn-figure motif — ideal: it *should* compress hard.

---

## 8. Scoring

```
N            = total notes in the line
seedCost     = seed.length                       // store the base motif once
ruleCost     = derivation.length * C             // C ≈ 3 symbols per rule (pattern-ref, op, loc)
literalCost  = uncovered.size                    // each unexplained note stored raw
modelCost    = seedCost + ruleCost + literalCost
compressionRatio = N / modelCost                 // > 1 means real compression
coverage         = (N - uncovered.size) / N
```
Report both. A motivically unified piece yields high coverage **and** compressionRatio > 1.5–2. A piece with no motivic structure yields low coverage and compressionRatio ≈ 1 (you stored almost everything literally).

---

## 9. Derivation output structure (+ recursion seam)

```js
// A rule. `pattern` is a ref ("seed" or "seed[a:b]") in v2; in the recursive
// extension it may itself be a derivation (a discovered sub-motif). Keep the
// field shape so nesting is possible without a rewrite.
{ pattern: "seed", operator: "invert", location: 137, span: [137,138,139,140,141],
  diatonicIv: [...], dur: [...] }
```
The derivation is an ordered `rule[]`. v2 is single-level (all patterns reference the seed). The **recursion seam**: a discovered repeated sub-span can become a new named pattern that is *itself* covered by transformations of a smaller motif → the derivation becomes a tree. Do not build this in v2; just don't preclude it.

---

## 10. The falsifier (this is the point of the experiment)

Run the cover on three inputs and compare coverage + compressionRatio:

1. **Beethoven Op. 18/1 Violin I** (real, obsessively motivic). Expectation: high coverage, compressionRatio clearly > 1.
2. **Random-walk control** (key-matched, same length, same duration pool, ±1–2 step random walk — reuse Experiment 1's `generateRandomWalk`). Expectation: low coverage, compressionRatio ≈ 1. This control needs **no external file**.
3. *(Optional, ecological)* a genuinely through-composed real piece (e.g., a recitative or a chromatic Romantic line). Not required to run the falsifier.

**Decision rule, state it in the UI:** if Beethoven's compressionRatio is not clearly higher than the random-walk control's, the method has no discriminative signal — the approach is measuring note distribution, not structure, and should be abandoned or rethought. Experiment 1 could not produce this test; Experiment 2's entire value is that it can.

---

## 11. Smoke-test fixtures + expected behavior

Embed these so the app self-checks with no file load.

**(a) Synthetic, known structure** — a seed stated, inverted, then augmented. The cover must explain ~all of it with ~3 rules and compressionRatio > 1.
```js
// C major. Seed = C D E (dpos iv [+1,+1]). Then its diatonic inversion C B A,
// then the seed augmented (durations x2).
const FIXTURE_SYNTH_KEY = "C";
const FIXTURE_SYNTH = [
  {midi:60,dur:1},{midi:62,dur:1},{midi:64,dur:1},   // seed:    C D E
  {midi:60,dur:1},{midi:59,dur:1},{midi:57,dur:1},   // invert:  C B A   (iv [-1,-1])
  {midi:60,dur:2},{midi:62,dur:2},{midi:64,dur:2},   // augment: C D E (x2 dur)
];
// Expected: coverage 100%, derivation = [repeat@0, invert@3, augment@6], ratio > 1.
```

**(b) Real fragment** — opening of the Beethoven Violin I line (key F). Seed = first 6 notes. At diatonic exact-match the seed should cover its transposed restatements (the motif recurs at the original level and an octave up in this slice).
```js
const FIXTURE_BEET_KEY = "F";
const FIXTURE_BEET = [
  {midi:65,dur:1.0},{midi:65,dur:0.5},{midi:67,dur:0.25},{midi:65,dur:0.25},{midi:64,dur:0.5},{midi:65,dur:0.5},{midi:60,dur:1.0},
  {midi:65,dur:1.0},{midi:65,dur:0.5},{midi:67,dur:0.25},{midi:65,dur:0.25},{midi:64,dur:0.5},{midi:65,dur:0.5},{midi:62,dur:1.0},
  {midi:77,dur:1.0},{midi:77,dur:0.5},{midi:79,dur:0.25},{midi:77,dur:0.25},{midi:76,dur:0.5},{midi:77,dur:0.5},{midi:79,dur:2.0},
  {midi:70,dur:1.0},{midi:69,dur:2.0},{midi:74,dur:0.75},{midi:70,dur:0.25},{midi:69,dur:2.0},{midi:67,dur:1.0},
  {midi:65,dur:1.0},{midi:65,dur:0.5},{midi:67,dur:0.25},{midi:65,dur:0.25},{midi:64,dur:0.5},{midi:65,dur:0.5},{midi:60,dur:1.0},
];
// Seed = first 6 notes. Sanity: the seed's diatonic iv recurs >= 3x in this slice
// (original x2 with varied tail, +octave x1, return x1) -> cover explains most of it.
```
Build-time assertions: fixture (a) reaches 100% coverage with 3 rules; fixture (b) seed `repeat` covers ≥ 3 occurrences.

---

## 12. Visualization (the payoff)

The whole experiment becomes legible here. Render:

1. **Cover roll.** The source line as a piano roll (x = onset, y = pitch, w = duration). Color each note by the index of the rule that covers it (a categorical palette); **uncovered notes = gray**. The viewer literally sees the piece decompose into a few colored motif-transformations — or, for the random-walk control, sees a sea of gray. That contrast *is* the result.
2. **Rule list.** Ordered derivation: each rule as `#k  invert  @bar 34  covers 6 notes`, swatch-colored to match the roll.
3. **Scores, large:** coverage % and compressionRatio, shown side by side for the loaded source and the random-walk control.

---

## 13. Build milestones (sequence; each independently testable)

1. **M1 — Diatonic core.** `buildScale`, `dpos`, `diatonicIv`, `fromDpos`, operators in diatonic space. Unit-test retrograde (§5) and round-trip `fromDpos(diatonicPositions(x))`.
2. **M2 — Synthetic fixture + matcher.** Load fixture (a); exact diatonic match; assert seed/invert/augment occurrences are found at the right spots.
3. **M3 — Cover loop + scoring.** Greedy cover; assert fixture (a) → 100% coverage, 3 rules, ratio > 1.
4. **M4 — Visualization.** Cover roll + rule list + scores.
5. **M5 — Random-walk control + falsifier panel.** Run cover on a key-matched random walk; show the side-by-side decision (§10).
6. **M6 — MusicXML parser (§7).** Load the real Beethoven Violin I file; run the cover; read coverage/ratio; confirm it beats the control.
7. **M7 — Controls/polish.** Key selector, seed length, `MIN_GAIN`, optional Tone.js playback of the source with covered/uncovered audible (e.g., uncovered notes quieter).

Usable at M5 on fixtures; M6 proves it on real music.

---

## 14. Extension seams (do not implement — leave room)

- **Recursive derivation (the real sophistication).** Promote a discovered repeated span to a named pattern covered by transformations of a smaller motif → the derivation becomes a tree with depth. Keep the rule `pattern` field able to reference a sub-derivation (§9).
- **General motif discovery.** v2's patterns are seed-derived; a future version discovers arbitrary maximal repeated patterns (full COSIATEC) as additional candidates.
- **Exact-chromatic covers.** v2 matches diatonic skeletons and ignores `alter`; a stricter mode requires chromatic alterations to match too.
- **Generation (Experiment 3).** Once a derivation is trusted, generate by recombining/perturbing it along a trajectory. Not here.
- **Modulation.** Single key in v2; a future version segments key regions.

---

## 15. Acceptance criteria

- Opens from `index.html`, self-checks on the embedded fixtures (synthetic → 100% coverage/3 rules; Beethoven slice → seed covers ≥ 3 occurrences).
- Retrograde and diatonic round-trip unit tests pass.
- Loads the real Beethoven Violin I MusicXML and reports coverage % + compressionRatio.
- **The falsifier runs and is decisive:** Beethoven's compressionRatio is clearly higher than the random-walk control's, shown side by side. (If it is not, the UI says so plainly — that is a valid, informative outcome.)
- Cover visualization shows the source decomposing into colored rule-spans with gray uncovered notes.

---

## 16. One-paragraph summary for the implementer

Take a monophonic line from a score (or the embedded fixtures). Represent it in **diatonic scale-degree space** so motif matching is exact and free of the tolerance noise that broke the previous experiment. Define six operators (repeat, invert, retrograde, augment, diminish, fragment) over diatonic intervals. Then **cover** the line greedily: repeatedly choose the operator-application (of the seed or its fragments) that explains the most currently-unexplained notes, until nothing explanatory remains. The result is a **derivation** — an ordered list of rules that reconstructs the piece — scored by coverage % and a compression ratio. Prove it works by the falsifier: real Beethoven (obsessively motivic) must compress markedly better than a key-matched random walk; if it doesn't, the method has no signal. Visualize the source decomposing into colored motif-transformations. Keep the rule structure able to nest, because the next step is a recursive derivation *tree*.
