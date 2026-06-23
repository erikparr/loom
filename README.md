# LOOM — Motivic Grammar: Extraction & Generation

A research line testing one idea, in four self-contained experiments:

> **A composed score encodes a *developmental grammar* — a small set of transformation operations (repeat, invert, retrograde, augment, diminish, fragment, sequence) applied to a seed motif. That grammar can be (1) extracted from the score, (2) validated as real rather than coincidental, and (3) replayed on new material to generate "this new idea, developed in the source's manner."**

Each experiment is a single, dependency-free `index.html`-style file (vanilla JS + [Tone.js](https://tonejs.github.io/) via CDN, Canvas 2D). Open one in a browser — no build step, no server required.

---

## The arc & findings

| # | Experiment | Question | Verdict |
|---|---|---|---|
| **v1** | Melodic grammar engine | Can we fit a weighted operator vocabulary to a score and generate from it? | Works, but **frequency-counting rewards coincidence** — only literal `repeat` was an honest signal. |
| **v2** | Derivation-as-explanation | Reframe: what's the smallest set of operator-applications that *reconstructs* the source? (compression cover, diatonic space) | **Structure is real.** Beethoven self-covers 59–78%; its own notes shuffled cover 5–13%. Decisive against the rigorous **order-shuffle null** (the random-walk null was too soft and masked it). |
| **v3** | Residual cover on the development | Is the *transformational* grammar real, or just `repeat`? Two-phase cover (literal → transforms-on-residual) with local-key normalization, run on the **development** (mm 115–161). | **Sequence-driven.** Q1 (developmental grammar beyond literal) REAL — developCover 32% vs null 4%. Q2 (inversion/retrograde specifically) ≈ chance → *this movement develops by sequence, not inversion* — a true musicological result, **not** "decoration." |
| **v4** | Replay on a new seed | Substitute a new seed into the extracted program and re-execute — coherent development or mush? | **Generation works.** Replay & shuffled both compress ≫ aleatoric (the grammar yields unified material). And the order question is now **objective**: a permutation test on two program order-metrics gives **p_tac = 0.032, p_trend = 0.029** → *order carries developmental structure* (STRONG). |

### Two methodological results that mattered more than any single number
- **The right null is structure-destroying, not distribution-different.** A smooth random walk shares trivial short-pattern self-similarity with real music and hides the signal. Shuffling the *source's own notes* (v2) or the *program's own order* (v4) holds the surface statistics fixed and varies only structure — that's what isolates it.
- **Compression measures self-similarity; it cannot decide order.** Ordered and shuffled programs compress equally (both are seed-derived). v4's order-metrics test *sequential* structure directly, which a shuffle destroys by construction.

---

## Layout

```
apps/    the four experiments, each a single self-contained HTML file
  loom-v1.html   melodic grammar engine (weighted operators, A/B vs aleatoric)
  loom-v2.html   compression cover + the order-shuffle falsifier
  loom-v3.html   two-phase residual cover, local-key norm, the development test
  loom-v4.html   cover → program → replay on a new seed + objective order-metrics
specs/   the build specs and revisions, in order (these drove each build)
data/    the Beethoven Op. 18 No. 1 mvt. 1 MusicXML (full quartet + Violin I line)
```

The Beethoven scores are **embedded inline** in the v2–v4 apps, so they run with zero external files. `data/` holds the originals for reference and for loading other scores via each app's file picker.

## Running

Just open a file:

```sh
open apps/loom-v4.html      # macOS; or drag it onto a browser tab
```

To load *external* MusicXML through an app's file picker (some browsers restrict `file://` reads), serve the folder over HTTP:

```sh
# any static server works; e.g. with Node:
node -e 'require("http").createServer((q,s)=>require("fs").readFile("."+ (q.url==="/"?"/apps/loom-v4.html":q.url),(e,d)=>{s.writeHead(e?404:200);s.end(d||"nf")})).listen(8731)'
# then visit http://localhost:8731/apps/loom-v4.html
```

Audio starts on a user gesture (click a ▶ button) — a Tone.js requirement.

## Key things to try

- **v2** — switch Source between *exposition* and *full movement*; watch the order-shuffle null collapse while Beethoven holds. The cover roll paints the piece decomposing into colored motif-spans (gray = uncovered).
- **v3** — the *development* source shows the four-way split (literal / sequence / transform / uncovered) and the Q1/Q2 verdicts; toggle `local-key` off to see modulation break single-key matching.
- **v4** — ▶ the three outputs (ordered replay vs shuffled vs aleatoric); read the objective **order-metrics** verdict; **Run batch** to test whether the order finding replicates across sources, and **Param-robustness sweep** to check it survives cover-parameter changes.

## Data provenance

Beethoven, String Quartet No. 1 in F major, Op. 18 No. 1, movement 1. Source: the [music21](https://web.mit.edu/music21/) corpus (composition public domain; encoding BSD-licensed). See `data/SOURCE-NOTES.md`. The whole movement is built obsessively from one turn-figure motif — an ideal test case. Development located empirically at **mm 115–161** (between the exposition's repeat barline at m114 and the tonic motif-return / recap onset at m162).

## Status & open questions

- The v4 order-finding is currently **n = 1 source** (Op.18/1 development). Per the v4 revision's own rule, that's a *lead*, not a conclusion — it firms up once the batch includes a second Classical development and a through-composed control. The apps support loading those.
- **Next bracketed component:** an explicit *trajectory / form layer*. v4 leaves the program-order step pluggable precisely so a tension/position model can replace the cover's incidental order — the natural Experiment 5.

---

*Built iteratively with specs in `specs/`; each app embeds in-page self-tests (open the console or the "Self-test" panel) that assert the load-bearing claims.*
