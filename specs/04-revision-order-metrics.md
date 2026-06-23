# LOOM v4 — Revision: objective C-verdict (order-metrics) + corrected validation

Apply to the existing v4 build. Two changes: (A) replace the "compression can't decide C → by ear" verdict with an objective permutation test on two order-metrics; (B) correct the validation design — and one correction to a thing I told you earlier that was wrong.

---

## 0. The correction (read first — it changes what to vary)

I previously said "run v4 across ~5 different new seeds to validate that order matters." **That is wrong, and would give you the same number five times.** The two order-metrics are computed on the **program** (operators, transpositions, fragment-ranges, and their onset-order), and the program is extracted from the **source**. The new seed is substituted only at render time — it changes the output's *pitches*, not the program's transposition or fragment-length structure.

So:
- **The order-metrics are properties of the SOURCE derivation, not the seed.** To test whether "order carries the developmental arc" replicates, **vary the source** (different pieces/sections, and cover params), never the seed.
- **Seed-variation tests a different question** — the *by-ear* quality of generation (does the program develop different ideas musically?). Keep it for that, not for the objective order test.

Both belong in the build; they answer different questions. §B fixes the validation harness accordingly.

---

## A. The two order-metrics + permutation verdict (replaces v4 §9/§10 "C by ear")

Compute on the **seed-derived program units in onset order** (the same ordered list v4 already displays as "Extracted program"). Let `n` = number of such units; require `n ≥ 8` or report "insufficient units for an order test."

```
transp[i]  = unit i's transposition (diatonic steps)
fraglen[i] = unit i's fragment length (b - a of its fragmentRange)
pos[i]     = i                                  // onset rank

// metric 1: transposition serial correlation (descent/ascent runs -> nonzero ac)
obs_tac   = lag1Autocorr(transp)

// metric 2: fragment-length trend (fragmentation -> reassembly -> positive slope)
obs_trend = pearson(pos, fraglen)

// helpers
lag1Autocorr(s): m=mean(s); sum((s[i]-m)(s[i+1]-m), i=0..len-2) / sum((s-m)^2)
pearson(x,y):    standard
```

**Permutation null** (`N = 5000`, seed the RNG for reproducibility): repeatedly shuffle the **unit order** and recompute each metric. One-tailed p = fraction of shuffles with metric ≥ observed (positive trend/ac is the directional hypothesis).

```
p_tac   = mean over shuffles [ lag1Autocorr(shuffle(transp))   >= obs_tac   ]
p_trend = mean over shuffles [ pearson(pos, shuffle(fraglen))  >= obs_trend ]
```

**New C verdict (replaces the "by ear" panel):**
```
ORDER CARRIES STRUCTURE (objective) if p_tac < 0.05 OR p_trend < 0.05.
  - report each: observed, null-mean, p.
  - "STRONG" if BOTH < 0.05; show joint ≈ p_tac * p_trend (independent approx) with the
    caveat that the two metrics are only approximately independent.
  - if neither < 0.05: "order not distinguishable from shuffle on these metrics" — and
    THEN fall back to the by-ear A/B (which v4 already has) as the soft check.
```
Keep the replay-vs-shuffled-program **playback** as corroboration, but it is no longer the primary C decision. (Reference values from the first dev-section run: `p_tac ≈ 0.042`, `p_trend ≈ 0.031`, joint ≈ 0.0013 — your build should reproduce these on Op.18 development / stepwise seed.)

**Why this is valid where compression wasn't:** compression measures self-similarity, which ordered and shuffled programs share (both are seed-derived). These metrics measure *sequential* structure in the program's own ordering, which the shuffle destroys by construction — the same order-shuffle logic used since Exp 2, now applied to the program itself.

---

## B. Corrected validation harness (vary SOURCE, not seed)

Add a **batch panel** that runs cover-extraction + the §A metrics across a set of **sources/sections** and tabulates the result, so replication is one click instead of one-at-a-time.

For each source in the batch:
```
load -> run cover (current params) -> extract seed-derived program ->
compute obs_tac, p_tac, obs_trend, p_trend, n_units -> append row
```
Display a table: `source | section | n | obs_tac | p_tac | obs_trend | p_trend | verdict`.

**Suggested batch (contrasting, to test whether the finding generalizes):**
- Op.18/1 — development (mm 115–161) [the original positive]
- Op.18/1 — exposition (mm 1–114) [expect weaker arc — exposition states, doesn't develop]
- A second Classical development (different Beethoven/Mozart/Haydn movement)
- A Bach fugue subject + episodes [hypothesis: more non-transpositional transforms, possibly different order signature]
- A through-composed / Romantic line [hypothesis: weak or no order signal — a useful negative]

(Any MusicXML loads; the batch just needs a key per source. The user supplies/loads these — see follow-on note about assembling a source set.)

**Cover-param robustness (secondary axis):** because the program is what the cover *chose* to explain, also expose a quick sweep of `MIN_GAIN_A/B` and `seed length` on a single source, reporting whether `p_tac`/`p_trend` stay significant. A finding that survives param changes is real; one that flips with MIN_GAIN is an artifact.

**Interpretation rule:** "order carries the developmental arc" is supported only if the metrics are significant on **multiple development sections** and **robust to cover params** — and ideally weak/absent on the expository and through-composed controls (showing the signal tracks actual development, not just any note sequence). A single significant source (current state, n=1) is a lead, not a conclusion.

---

## C. Reporting / acceptance delta

- C-verdict panel shows the two metrics (observed, null-mean, p) and the objective verdict; by-ear A/B demoted to corroboration / tiebreak.
- Batch panel tabulates the metrics across ≥4 sources with the per-source verdict.
- Param-robustness mini-sweep on one source.
- Reproduces reference values on Op.18 development + stepwise seed (`p_tac ≈ 0.042`, `p_trend ≈ 0.031`).
- `n < 8` units → "insufficient for order test," not a spurious p.

---

## D. One-paragraph summary

v4 currently punts question C ("does the derivation's order matter?") to the ear because compression can't separate ordered from shuffled — but compression measures self-similarity, which both share, whereas *sequential* structure in the program's ordering is exactly what a shuffle destroys. Add two permutation-tested order-metrics on the seed-derived program: transposition serial-correlation (harmonic descent) and fragment-length trend (fragmentation→reassembly), each vs a unit-order-shuffle null; "order carries structure" if either clears p < 0.05. Critically, these metrics are properties of the **source** derivation, not the new seed, so validation must **vary the source** (multiple development sections, plus expository/through-composed/fugue controls, plus a cover-param robustness sweep) — not vary the seed, which would return identical numbers. Seed-variation stays, but only for the separate by-ear question of generation quality. The current single positive (Op.18 development) is a lead; the batch turns it into a replication test.
