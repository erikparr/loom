# Melodic Grammar Engine — v0 Build Specification

**Working name:** LOOM (rename freely)
**Deliverable:** a single, self-contained `index.html` (vanilla JS + Tone.js via CDN, no build step).
**Audience:** the engineer/agent implementing this from scratch with no prior context. Read the whole spec before writing code.

---

## 1. Purpose & the idea (read this first — it informs implementation choices)

This tool generates melodic material that is **coherent and developmental** rather than aleatoric. The failure mode of random/Markov/surface-statistical melody generation is that output *wanders*: locally plausible, globally aimless, motivically incoherent. The thesis here is that an existing composed score already contains developmental intelligence, and we can extract a usable fraction of it.

The fraction we extract in v0 is deliberately small and precise:

> **A seed motif + a weighted distribution over a fixed vocabulary of transformation operators, where the weights are fitted to a source score.**

We are **not** trying to identify "the theme" correctly, and we are **not** modeling musical form, climax, or long-range trajectory (those are explicitly bracketed for later — see §12). We are proving one mechanism: that **recombining a seed under a composer-fitted operator distribution produces output that audibly reads as *development of an idea*, where an aleatoric baseline does not.**

Why this works: the operator vocabulary (transpose, invert, retrograde, augment, etc.) is the classical grammar of motivic development — the named operations composers have used for centuries. We don't *discover* the operators (closed, known set). We only *fit their weights* by measuring how often each one appears in the source. Coherence is then structural, not statistical: every generated note is derivable from the seed through a chain of named operations, so motivic relatedness is guaranteed by construction rather than hoped for.

**Build it so this difference is demonstrable.** The headline deliverable is an A/B: same seed, "fitted grammar" output vs. an aleatoric baseline, audible and visible side by side.

---

## 2. Scope

**In scope (v0):**
- Parse a monophonic line out of a MusicXML score (single voice — MusicXML gives voice/staff tags, so no voice-*separation* algorithm is needed).
- Represent motifs intervallically.
- A fixed operator vocabulary with detection + application.
- Fit operator weights to the source by detecting transformed occurrences.
- Generate new material by sampling operators from the fitted weights and applying them to the seed.
- Two baselines for contrast (aleatoric random-walk; uniform-weight grammar).
- Playback (Tone.js) and a minimal piano-roll + operator-weight visualization.
- One embedded, self-checking test melody so the app runs with zero external files.

**Out of scope (do NOT build — leave seams, see §12):**
- Trajectory / form / climax / tension modeling.
- Operator *syntax* (which operator follows which). v0 captures the operator *lexicon and frequencies* only.
- Multiple interacting themes. One seed.
- Inexact/ornamented match beyond a small interval tolerance.
- Polyphony, voice separation, harmony/chord modeling.
- Persistence/accounts/server. Everything is in-memory, client-side.

---

## 3. Tech constraints

- **Single `index.html`.** All HTML/CSS/JS inline. No bundler, no npm, no framework.
- **Tone.js** via CDN for audio: `<script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>` (or current stable).
- Vanilla JS. Canvas 2D for the piano roll. No other dependencies.
- **No browser storage APIs** (localStorage/sessionStorage). Keep all state in JS variables. (Not needed anyway.)
- Must run by opening the file in a browser. Audio starts on a user gesture (Tone.js requires `Tone.start()` inside a click handler).

---

## 4. Core data model

A **note event**:
```js
{ midi: 62, onset: 4.0, dur: 1.0 }   // onset & dur in quarter-note beats
```

A **motif** is an ordered list of note events. From it we derive the working representation:

```js
// motif of k notes -> intervals (length k-1) + durations (length k)
function toSignature(notes) {
  const iv  = notes.slice(1).map((n, i) => n.midi - notes[i].midi); // semitone steps
  const dur = notes.map(n => n.dur);
  return { iv, dur };
}
```

**Why intervallic:** matching on interval sequences is transposition-invariant for free (a motif and its transposition share the same `iv`), and every operator becomes a one-line array transform. This is the abstraction that makes the whole MVP small. Build everything on `{iv, dur}` and only convert to absolute MIDI at render time.

To render a signature back to notes you need an **anchor pitch** `a`:
```js
function toNotes(sig, anchorMidi, startBeat) {
  const pitches = [anchorMidi];
  for (const step of sig.iv) pitches.push(pitches[pitches.length - 1] + step);
  let t = startBeat;
  return pitches.map((m, i) => {
    const n = { midi: m, onset: t, dur: sig.dur[i] };
    t += sig.dur[i];
    return n;
  });
}
```

---

## 5. Operator vocabulary

Six operators in v0. All operate on a signature `{iv, dur}`. **Get the retrograde sign convention right — it is the most common bug.**

| Operator | Effect on `iv` | Effect on `dur` |
|---|---|---|
| `repeat` (transposed recurrence) | unchanged | unchanged |
| `invert` | negate each element: `iv.map(x => -x)` | unchanged |
| `retrograde` | **reverse AND negate**: `[...iv].reverse().map(x => -x)` | `[...dur].reverse()` |
| `augment` | unchanged | `dur.map(d => d * 2)` |
| `diminish` | unchanged | `dur.map(d => d * 0.5)` |
| `fragment(a,b)` | `iv.slice(a, b-1)` (intervals for notes a..b) | `dur.slice(a, b)` |

**Retrograde correctness check.** Notes C E D = MIDI `[60,64,62]`, `iv = [+4,-2]`. Reversed notes are D E C = `[62,64,60]`, whose intervals are `[+2,-4]`. The formula `reverse([+4,-2]) -> [-2,+4]`, then negate `-> [+2,-4]`. ✓ A naive "reverse the intervals" without negation gives `[-2,+4]`, which is wrong. Unit-test this.

`transpose` is **not** a separate operator — it is the default equivalence baked into interval matching, realized at render time by choosing an anchor pitch.

`sequence` is **not** a detected operator in v0 — it is a generation-time macro = `repeat` applied N times at a fixed transposition interval (see §8). Keeping it out of the fitter keeps fitting simple while still letting the generator produce the single most development-defining gesture.

---

## 6. The fitter (extract the grammar)

Goal: for each detectable operator, count how many times a transformed copy of the **seed** appears in the source stream. The normalized counts are the grammar.

```
Input:  streamSig (the whole monophonic line as one big signature {IV, DUR}),
        seedSig   ({iv, dur}),
        tol       (per-interval semitone tolerance, default 1)
For each operator O in {repeat, invert, retrograde, augment, diminish, fragment}:
    target = O(seedSig)                      // transform seed's signature
    count  = number of positions j where target.iv matches IV[j .. j+len-1]
             within tol on every element
             (for augment/diminish ALSO require the matched span's total
              duration ratio vs seed ≈ 2.0 or 0.5, tolerance ±15%)
    record count[O]
weights = normalize(counts)   // sum to 1; apply small epsilon floor so none are exactly 0
```

Matcher (interval subsequence within tolerance):
```js
function countMatches(IV, target, tol) {
  let c = 0;
  for (let j = 0; j + target.length <= IV.length; j++) {
    let ok = true;
    for (let t = 0; t < target.length; t++) {
      if (Math.abs(IV[j + t] - target[t]) > tol) { ok = false; break; }
    }
    if (ok) c++;
  }
  return c;
}
```

**Critical detail — tolerance ≈ diatonic-awareness on the cheap.** Real tonal music develops motifs *diatonically*, so a "sequence" or "inversion" rarely preserves exact semitone intervals (a third is sometimes 3 semitones, sometimes 4). Exact-interval matching will return mostly zeros on real melodies and the demo will look broken. The default `tol = 1` semitone absorbs major/minor interchange and most diatonic variants while staying key-agnostic. Make `tol` a UI slider (0–2). Document that `tol=0` is strict/chromatic and will under-count.

**For `repeat`:** the seed matches at its own location; report occurrences and note that the canonical statement is one of them (i.e., "developmental" recurrences = count − 1). Don't let the self-match dominate.

**Degenerate case:** if every count is near zero (a through-composed or very short source), the epsilon floor keeps weights usable so generation still runs. Surface a small warning in the UI ("low motivic recurrence detected in source").

Output the fitter result both ways: **raw counts** (the visible "fingerprint") and **normalized weights** (used by the generator).

---

## 7. MusicXML parsing → monophonic note list

Use `DOMParser`. You only need a small subset. Approximate timing handling is acceptable for v0; note the approximations in code comments.

Algorithm:
1. Read `<divisions>` (ticks per quarter note; may be redefined mid-part — track current value). `quarters = durationTicks / divisions`.
2. Walk each `<part>` → `<measure>` → children **in document order**, maintaining a time cursor (in quarters) per voice. Maintain a running cursor; `<backup duration>` moves it back, `<forward duration>` moves it forward (needed when voices share a measure).
3. For each `<note>`:
   - If it has a `<rest>` child: advance cursor by its duration; **emit a phrase boundary marker** (rests segment the line); do not emit a pitch.
   - If it has a `<chord>` child: it sounds with the *previous* note (do not advance cursor). For a monophonic line, keep the **highest** pitch among the chord stack at that onset (replace previous if higher) OR simply drop chord notes — pick one and comment it. (Highest = melodic top line, usually correct.)
   - Else read `<pitch>`: `step` (C,D,E,F,G,A,B), `octave`, optional `alter` (semitones, e.g. -1/+1).
   - `<tie type="start">` / tied pairs: extend the previous note of the same pitch by this note's duration instead of emitting a new note (approximate; fine for v0).
   - Record `voice` (default "1" if absent) and `staff`.
4. MIDI conversion:
   ```js
   const STEP = { C:0, D:2, E:4, F:5, G:7, A:9, B:11 };
   const midi = 12 * (octave + 1) + STEP[step] + (alter || 0); // C4 -> 60
   ```
5. **Voice selection:** group emitted notes by voice; choose the voice with the most notes on the top staff (or expose a dropdown of available voices). Filter to that voice, sort by onset, and that is the monophonic line.
6. Output: `[{midi, onset, dur}, ...]` plus the list of phrase-boundary onsets.

Test the parser against a known file only **after** the core engine works on the embedded fixture (§10). Build order in §11 reflects this.

---

## 8. The generator

Produce a melodic line by sampling operators from the fitted weights and applying them to the seed.

Parameters (expose as UI controls):
- `mode`: `"theme-anchored"` (always transform the original seed → a string of variations) or `"evolutionary"` (transform the *previous* unit → cumulative development). Default `"evolutionary"`.
- `returnProb` (default 0.3): in evolutionary mode, with this probability snap back to the seed before transforming. This is a cheap, deliberate stand-in for the bracketed trajectory layer — it yields rondo-like thematic return without a real form model. Keep it as a single knob so the seam is obvious.
- `units` (default 8): number of motif-units to emit.
- `anchorMidi` (default 60) and `range` `[lo, hi]` (default `[55, 79]`).
- `key` (optional): if set, snap rendered pitches to the nearest scale tone (diatonic generation); if unset, chromatic.
- `restBetweenUnits` (default 0.5 beats).

Loop:
```
current = seedSig
out = []
anchor = anchorMidi
for i in 1..units:
    op = sampleOperator(weights)        // ∝ fitted weights
    if mode == "evolutionary" and rand() < returnProb: current = seedSig
    src = (mode == "theme-anchored") ? seedSig : current
    nextSig = op(src)
    // realize:
    anchor = chooseAnchor(out, anchor, range)   // e.g. last pitch of previous unit, clamped
    unit = toNotes(nextSig, anchor, currentBeat)
    unit = keepInRange(unit, range)             // octave-shift whole unit if mean exits range
    if key: unit = snapToScale(unit, key)
    out.push(...unit); currentBeat += unitDur + restBetweenUnits
    current = nextSig
return out
```

`sequence` macro (optional toggle): when chosen, emit `repeat` 2–3× at a fixed transposition step (e.g. +2 each time) before continuing — the canonical "driving" gesture. Give it a small fixed weight or a toggle, since it's not fitted.

Keep the operator selection policy **pluggable** (a function `selectOperator(context) -> op`). The bracketed trajectory layer will later inject position-dependent weights here. Comment this seam.

---

## 9. Baselines (for the A/B contrast)

Implement both; the random-walk is the primary contrast:

1. **Aleatoric random-walk:** ignore seed and grammar entirely. Emit the same number of notes as the fitted output; pitches via random ±1–2 step walk within `range` (snapped to `key` if set); durations sampled from the seed's duration pool. This is the "surface-level" strawman the whole tool argues against.
2. **Uniform-grammar:** the exact §8 generator but with operator weights set uniform instead of fitted. Isolates the value of *fitting to the composer* vs. merely using operators at all.

UI should let the user hear/see: seed, fitted-grammar output, random-walk baseline, (and optionally uniform-grammar). The intended takeaway: fitted output sounds like *the seed being developed*; random-walk sounds aimless.

---

## 10. Embedded fixture (self-checking smoke test)

Bundle this melody so the app runs with no file load. It is **Frère Jacques** (public domain), chosen because it is built almost entirely from exact repetition — so a working fitter MUST report a high `repeat` count. If it doesn't, the engine is broken. Durations in quarter beats.

```js
const FIXTURE_FRERE = [
  // "Frère Jacques" x2
  {midi:60,dur:1},{midi:62,dur:1},{midi:64,dur:1},{midi:60,dur:1},
  {midi:60,dur:1},{midi:62,dur:1},{midi:64,dur:1},{midi:60,dur:1},
  // "Dormez-vous" x2
  {midi:64,dur:1},{midi:65,dur:1},{midi:67,dur:2},
  {midi:64,dur:1},{midi:65,dur:1},{midi:67,dur:2},
  // "Sonnez les matines" x2
  {midi:67,dur:0.5},{midi:69,dur:0.5},{midi:67,dur:0.5},{midi:65,dur:0.5},{midi:64,dur:1},{midi:60,dur:1},
  {midi:67,dur:0.5},{midi:69,dur:0.5},{midi:67,dur:0.5},{midi:65,dur:0.5},{midi:64,dur:1},{midi:60,dur:1},
  // "Din dan don" x2
  {midi:60,dur:1},{midi:55,dur:1},{midi:60,dur:2},
  {midi:60,dur:1},{midi:55,dur:1},{midi:60,dur:2},
];
// onsets are the running cumulative sum of dur; compute on load.
// default seed = first 4 notes (the "Frère Jacques" cell).
```

Default seed = first 4 notes `[60,62,64,60]` → `iv=[+2,+2,-4]`. The fitter should find this cell recurring (it appears literally twice, plus partial echoes). Use this as the build-time assertion: `repeat` count ≥ 2.

Also provide a small dropdown to paste/load a MusicXML file once §7 is built.

---

## 11. Build order (sequence — each step independently testable)

1. **M1 — Data model + operators.** Implement `toSignature`, `toNotes`, the six operators. Unit-test the retrograde sign convention (§5) and round-trip `toNotes(toSignature(x))`.
2. **M2 — Fixture + fitter.** Load `FIXTURE_FRERE`, compute stream signature, implement `countMatches` and the fitter. Assert `repeat` count ≥ 2 on the fixture with `tol=1`.
3. **M3 — Generator + baselines.** Implement §8 generator and §9 baselines. Verify fitted output is all derivable from the seed (sanity: every unit equals some operator applied to seed/current).
4. **M4 — Playback.** Tone.js: `Tone.start()` on a user gesture; schedule note events (convert beats→seconds via tempo). Play seed / fitted / baseline.
5. **M5 — Visualization.** Canvas piano roll (x=onset, y=midi, w=dur) for seed/fitted/baseline; a bar chart of fitted operator weights (the "grammar fingerprint").
6. **M6 — MusicXML parser (§7).** Add file load + voice dropdown. Re-run fitter/generator on real scores.
7. **M7 — UI polish.** Sliders (`tol`, `returnProb`, `units`, tempo, mode, optional key), A/B toggle, regenerate button.

Ship is usable at M5 (on the fixture). M6+ extends to arbitrary scores.

---

## 12. Designed extension points (leave these seams — do not implement)

Structure the code so the bracketed layers slot in without rewrites:
- **Trajectory layer:** the generator's operator selection is a pluggable `selectOperator(context)`. A future form/tension model injects position-dependent weights here (e.g., favor fragmentation + sequence approaching a climax, return-to-seed at the recap). `returnProb` is the current placeholder.
- **Operator syntax/grammar:** the fitter currently returns a bag of weights. Leave room for a transition model (operator n-grams) later.
- **Diatonic representation:** matching/representation is semitone-based with tolerance. A future mode swaps in scale-degree representation given a detected/declared key for higher-fidelity diatonic detection. Keep `tol` and `key` as the hooks.
- **Multi-seed:** seed is a single signature; keep the type a list-friendly shape so multiple themes can be fitted/generated later.

---

## 13. Acceptance criteria

- App opens from `index.html` with no external files and plays the embedded fixture.
- Fitter reports a clearly dominant `repeat` weight on Frère Jacques (sanity of the mechanism).
- Fitted-grammar output is audibly and visibly a *development of the seed* (recognizable motivic cells, transformed).
- Random-walk baseline is audibly aimless by comparison — the A/B makes the tool's thesis self-evident.
- Loading a real MusicXML score (M6) produces a non-degenerate operator fingerprint and generates coherent material from its opening motif.
- `tol`, `returnProb`, `units`, `mode`, tempo, and (optional) `key` controls all affect output live.

---

## 14. One-paragraph summary for the implementer

Parse one monophonic voice from a MusicXML score (or use the embedded Frère Jacques fixture). Represent motifs as interval + duration signatures. Take the opening cell as the seed. For each of six fixed operators (repeat, invert, retrograde, augment, diminish, fragment), count how often a transformed copy of the seed appears in the source, within a small interval tolerance — those normalized counts are the extracted "grammar." Generate new material by repeatedly sampling an operator from that distribution and applying it to the seed (or to the evolving line), realized to absolute pitch within a register. Contrast it against an aleatoric random-walk baseline, in audio (Tone.js) and a canvas piano roll. The point being proven: composer-fitted operator recombination yields coherent, developmental melody where randomness yields wandering. Keep the operator-selection step pluggable; a trajectory/form layer will be added later.
