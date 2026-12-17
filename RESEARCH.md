# Glyph sonification: research notes

Working title: **"The Sound of Shape: a script-independent sonification of writing systems via Fourier descriptors."**

The aim is a system that gives any written symbol a sound derived only from its shape. The symbol can come from a living, historical or invented script. The prototype is [`letters.html`](letters.html).

## What this can and cannot claim

A shape-derived sound is **not** how a script was pronounced. Pronunciation is a property of a language, not of a glyph's outline. Linear B ᴅᴀ and Latin D share no sound because they share no shape history.

What the system *can* give, and what the paper should claim:

1. **A consistent sonic identity for every glyph.** It works even for undeciphered or invented scripts, with no linguistic knowledge needed.
2. **Measurable relations between scripts.** Examples: whether Phoenician and its descendants (Greek, Latin) form a cluster in "sound space", and which scripts are rounder or spikier.
3. **A test of sound symbolism at scale.** Where pronunciation *is* known (Latin, Greek, Devanagari, Bengali, deciphered Linear B), check whether shape-sound correlates with real phonetic classes. Examples: are letters for stops spikier than letters for vowels? This is the bouba/kiki question asked across about 15 scripts.

## Pipeline (implemented)

1. **Glyph → mask.** The glyph is rendered from a font (Noto covers 150+ scripts), drawn on a pad, or taken from a photo. Photos are binarised with an Otsu threshold and ink polarity is detected automatically. The mask is cropped and scaled into a 256×256 box.
2. **Mask → contours.** Marching squares at level 0.5 give every closed outline. Nesting depth classifies each loop as outer or hole. Outer loops are oriented counter-clockwise and holes clockwise.
3. **Contours → one closed path.** Loops are visited greedily by nearest point. The jumps between loops get weight 0.25, so the beam crosses them quickly.
4. **Resampling.** The path is resampled to N = 1024 points evenly spaced in weighted arc length. It is then centred and scaled to unit max radius:
   z_n = x_n + i·y_n
5. **Fourier series.**
   c_k = (1/N) Σ_n z_n e^(−2πikn/N),  k = −128 … 128
6. **Sound.** The series is truncated to |k| ≤ K and played periodically at f₀:
   L(τ) = Re Σ c_k e^(2πik f₀ τ),  R(τ) = Im Σ c_k e^(2πik f₀ τ)
   Harmonic k sounds at |k|·f₀. Left/right = x/y, so an XY oscilloscope redraws the glyph.
7. **Invariant descriptor.**
   E_k = (|c_k|² + |c_−k|²) / Σ_{j≠0} |c_j|²,  k = 1 … 32
   This is unchanged by scale, rotation, start point and mirror reflection. Summary measures:
   - **Roundness:** E₁
   - **Spectral centroid:** Σ k·E_k
   - **Bandwidth k₉₅:** the k where cumulative energy reaches 95%
   - **Topology:** number of outlines and holes

   The page exports all of these as CSV.

## Known limitations to study

- **Loop order and jumps** add energy that belongs to the path, not the shape. Compare greedy order with fixed reading order and with per-contour descriptors (elliptic Fourier descriptors, Kuhl & Giardina 1982).
- **Stroke weight.** Bold and light fonts give different outlines. Consider skeletonisation (a medial axis) to reduce each glyph to pen paths.
- **Mirror invariance** of E_k makes b/d and p/q identical. Keep the phase of c₁ or the sign of the area if they must differ.
- **Fixed f₀.** All identity is carried by timbre today. Later mappings can add pitch from shape, such as curvature: f = f₀·2^(ακ).

## Mappings to compare (Phase 2)

1. **Outline as waveform:** the mapping above. Done.
2. **Spectrogram writing:** the glyph image painted into time and frequency.
3. **Pen path:** skeleton plus stroke order. Curvature becomes pitch bend, speed becomes loudness, and pen lifts become silence.
4. **Structural features:** holes, endpoints, junctions and symmetry become discrete musical events.

## Evaluation

- **Consistency:** distance in E-space between the same letter in about 20 fonts, compared with the distance between different letters. Report the ratio and a silhouette score.
- **Phylogeny check:** cluster Phoenician → Greek → Latin/Glagolitic and Brahmi → Devanagari/Bengali, then test whether lineage predicts sound-space distance (a Mantel test).
- **Sound symbolism:** for scripts with known phonetics, test whether E₁ and the centroid differ between stops, fricatives, nasals and vowels (a permutation test).
- **Listening test:** 5–10 listeners, an ABX discrimination task, and learning to name 10 glyphs by ear. Report a confusion matrix.

## Data sources

- Fonts: Google Noto (OFL), one family per script; 20+ Latin families for the consistency test.
- Unicode code point blocks give the glyph inventories.
- Phonetic values: Unicode names and ScriptSource, plus standard grammars for the deciphered historical scripts.
