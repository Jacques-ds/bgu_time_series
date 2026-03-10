# Presentation Design Guide — Session 04: SOTA and Foundation-Style Models

## 1. Design System (Applies Across All Sessions)

### Color Palette (session-consistent)
Use these colors in ALL session presentations so visual language is unified.

| Role | Hex | Usage |
|------|-----|-------|
| Primary Navy | `#1B2A4A` | Slide background, heading bars, data tables header rows |
| Accent Orange | `#E8712A` | Call-to-action boxes, key insight highlights, live demo labels |
| Mid Teal | `#1A8B96` | Secondary data, comparison bars, annotation arrows |
| Light Mint | `#D4EDE8` | Cell fills for "good" indicators, background panels |
| Warning Amber | `#F5C842` | Pitfall boxes, governance caution, "do not do" callouts |
| Error Red | `#D63B2F` | Hard failure indicators, regulatory risk flagging |
| Neutral Light | `#F2F4F7` | Slide body background, code block backgrounds |
| Neutral Mid | `#9BA3AF` | Subtext, footnotes, axis labels |

### Typography
- **Heading font:** Inter SemiBold (or Source Sans Pro 600)
- **Body font:** Inter Regular, 16–18pt
- **Code / data font:** JetBrains Mono, 13–14pt on `#1B2A4A` background with `#F2F4F7` text
- **Size hierarchy:** H1 = 36pt | H2 = 28pt | H3 = 22pt | Body = 17pt | Caption = 13pt

### Layout Principles
- **Header band:** 80px navy bar across top. Left: session number + title. Right: clock icon + time remaining.
- **Footer bar:** 24px navy bar. Left: "KBC 2026 | Advanced Time Series". Right: slide number / total.
- **Content area:** 1280×620px safe zone. Never place content closer than 40px to any edge.
- **Two-column split:** 48% / 48% with 4% gutter — use for theory vs code, pros vs cons comparisons.
- **Full-bleed code blocks:** Use `#1E2A3A` background, monospace font, syntax highlighting (`#7FD9A8` = keywords, `#F5C842` = strings, `#9BA3AF` = comments).

### Icon System
- Use **Phosphor Icons** (regular weight) throughout — consistent style
- Key icons for this session: `<Brain>` (foundation), `<ArrowsCounterClockwise>` (zero-shot), `<Sliders>` (fine-tuning), `<Warning>` (pitfall), `<CheckCircle>` (validated)

### Chart Style
- Background: `#F2F4F7`
- Grid lines: `#D1D5DB` dashed, 0.5pt
- Data series: always labeled in legend AND with direct annotation on final point
- Confidence intervals: 20% opacity fill of the corresponding line color
- All axes labeled with units; no axis label = chart is not finished

---

## 2. Session 04 — Slide-by-Slide Specification

**Session metadata bar on every slide:**
- Top-left: `S04 | SOTA and Foundation-Style Models`
- Top-right: `13:15 – 14:30`

---

### Slide 1 — Title Slide

**Visual layout:**
- Full-bleed navy background (`#1B2A4A`)
- Center: large session number `04` in giant ghost text (10% opacity white), behind title
- Title: "SOTA and Foundation-Style Models" — white, 44pt, Inter Bold, centered
- Subtitle: "Zero-shot inference · Transfer learning · Governing uncertainty" — teal, 20pt, italic
- Bottom-left: KBC logo (white version) + date
- Bottom-right: Phosphor `<Brain>` icon in orange, 80px

**Design note:** The ghost numeral "04" behind the title is a design motif that ALL session slides should use. Size = 300pt, color = `rgba(255,255,255,0.08)`. This creates visual continuity across the slide deck.

---

### Slide 2 — Where We Are in the Agenda

**Visual layout:**
- Title: "Our journey today" — left-aligned, H2 navy
- Horizontal progress bar across middle (full width):
  - 7 segments, evenly spaced
  - Segments 01–03 = filled navy (completed)
  - Segment 04 = filled orange (current session, slightly taller)
  - Segments 05–07 = unfilled gray outline
  - Label under each: abbreviated session name
- Body text (right column, 40% width): brief one-sentence description of session 04 goal
- Icon: orange `<MapPin>` above current segment

**Design note:** This "progress tracker" slide should appear as slide 2 in EVERY session, with the appropriate segment highlighted. It anchors the learner and reduces cognitive load about "where are we?"

---

### Slide 3 — The Foundation Model Revolution

**Visual layout:**
- Title: "Why now? The shift from bespoke to pretrained" — H1, orange
- Full-width timeline (horizontal):
  - 2018: "BERT — NLP gets pretrained models" — navy dot
  - 2021: "ViT — Vision follows" — navy dot
  - 2023: "Chronos, TimesFM — Time series joins" — ORANGE dot (larger), highlighted box
  - 2024-25: "MOMENT, Moirai, Lag-Llama — ecosystem expands" — teal dot
- Below timeline: 3-column row, each column = one paradigm shift:
  - Column 1: "Train from scratch" → icon of building blocks → "Millions of examples needed"
  - Column 2: "Transfer learning" → arrow icon → "Hundreds of examples fine-tune"
  - Column 3: "Zero-shot" → rocket icon → "Zero examples required"
- Highlight box (amber border, light fill): "Time series was the last major modality to get foundation models — that changes everything."

**Pitfall callout box (bottom-right, amber background):**
"Zero-shot ≠ deployment-ready. Calibration checks are still mandatory."

---

### Slide 4 — Model Landscape Overview

**Visual layout:**
- Title: "The SOTA landscape (March 2026)" — H1
- 2×3 card grid layout (each card 40% width, 28% height):
  - Card 1: **Chronos** (Amazon) — Logo area, "Decoder-only transformer, token-quantized values, probabilistic output" — badge: "Best for: zero-shot forecasting"
  - Card 2: **TimesFM** (Google) — "Patched transformer, point output, multi-resolution" — badge: "Best for: large-scale batch"
  - Card 3: **MOMENT** (CMU) — "Masked autoencoder encoder, multi-task" — badge: "Best for: embeddings & transfer"
  - Card 4: **Moirai** (Salesforce) — "Any-variate, universal patching" — badge: "Best for: multivariate zero-shot"
  - Card 5: **Lag-Llama** (Meta) — "LLM adapted, univariate, probabilistic" — badge: "Best for: in-context learning"
  - Card 6: **TinyTimeMixer** (IBM) — "Lightweight MLP-Mixer, edge deployment" — badge: "Best for: latency-constrained"
- Bottom note: "We will use Chronos (forecasting) and MOMENT (embeddings) in today's hands-on."

**Design note:** Cards use a thin left-border bar in the model's brand color (if known) or teal. Card header = model name in H3 bold. No logo images required — text-only is fine. Consistent card height is critical for visual balance.

---

### Slide 5 — Chronos Deep Dive

**Visual layout:**
- Title: "Chronos: How zero-shot forecasting works" — H1
- Left column (55%): Architecture diagram
  - Input box: "Raw numeric time series" → arrow → "Mean/scale normalization"
  - Arrow → "Value quantization (4096 bins)" — *key innovation box, orange border*
  - Arrow → "Decoder-only transformer (GPT-style)"
  - Arrow → "Quantile logits over bins"
  - Arrow → "Output: forecast distribution (sampled)"
  - Each box: light mint fill, navy text, rounded corners 8px
- Right column (40%): Bullet list
  - Training data: 1B+ time series, all frequencies, synthetic augmentation
  - Output: full predictive distribution via Monte Carlo sampling
  - No covariates required (pure univariate zero-shot)
  - Sizes: Tiny→Large (8M to 710M params)
  - Model card URL
- Insight callout box (teal): "The quantization trick converts continuous forecasting into next-token prediction — the same as language models."

---

### Slide 6 — TimesFM vs Chronos Contrast

**Visual layout:**
- Title: "Two approaches to the same goal" — H1
- Side-by-side comparison table (50/50 split):

| | Chronos | TimesFM |
|---|---|---|
| **Architecture** | Decoder-only (GPT) | Encoder-Decoder (patched) |
| **Output type** | Distribution (quantiles) | Point forecast |
| **Covariates** | None (zero-shot) | Supports covariates |
| **Pretraining** | ~1B diverse series | Google internal corpus |
| **Inference speed** | Medium | Faster (no sampling) |
| **Open source** | Apache 2.0 | Apache 2.0 |
| **Best when** | Intervals needed | Point accuracy + speed |

- Color coding: Chronos column = teal header, TimesFM = navy header
- Highlight row "Output type" in orange — this is the key differentiator
- Bottom: summary sentence in italic: "Neither dominates — the choice depends on whether you need calibrated uncertainty."

---

### Slide 7 — Zero-Shot vs Fine-Tuning vs In-Context

**Visual layout:**
- Title: "Three adaptation regimes" — H1
- Three-zone horizontal diagram (equal thirds):
  - Zone 1: "Zero-Shot" — gray background
    - Icon: `<Lightning>` (instant)
    - "Use pretrained model as-is. No gradient updates."
    - Pros: zero data, zero training time
    - Cons: misses domain-specific patterns
    - Latency to first forecast: **minutes**
  - Zone 2: "Fine-Tuning" — teal background (lighter)
    - Icon: `<Wrench>`
    - "Update weights on your data. Full or adapter-based."
    - Pros: domain adaptation, accuracy gain
    - Cons: needs labeled data, training budget
    - Latency to first forecast: **hours**
  - Zone 3: "In-Context Learning" — navy background (lighter)
    - Icon: `<TextAlignLeft>`
    - "Prepend examples as context. No weight updates."
    - Pros: few-shot, no compute
    - Cons: limited by context window, experimental for time series
    - Latency to first forecast: **minutes**
- Below: decision rule box (orange border): "Start zero-shot. Fine-tune only if WAPE gap > 10% on validation holdout."

---

### Slide 8 — Live Demo Slide (Forecasting)

**Visual layout:**
- Title: "Live Demo: Zero-Shot Chronos on Banking Panel" — H1, orange
- Banner across top (amber): "HANDS-ON | Colab Notebook: 04_demo_instructor.ipynb"
- Left column (40%): Step-by-step task list (checklist style)
  - [ ] Load 12-entity synthetic banking panel
  - [ ] Run Chronos-2 zero-shot forecast (28-day horizon)
  - [ ] Compute WAPE and interval coverage
  - [ ] Compare to seasonal-naïve baseline
  - [ ] Plot forecast with uncertainty band
- Right column (55%): Mock screenshot of the expected forecast chart
  - Gray shaded background (as a placeholder box labeled "Live forecast chart")
  - Annotation arrows: "80% interval", "Median forecast", "Historical tail"
- Bottom bar (teal): "Expected result: WAPE ~2.5%, 80% coverage ~81%"

**Design note:** All "live demo" slides should use the amber banner at the top as a consistent visual signal that the instructor is switching to code. This trains learner attention.

---

### Slide 9 — Latency & Model Size Tradeoff

**Visual layout:**
- Title: "Choosing model size: the Pareto frontier" — H1
- Full-width scatter plot (illustration, not real data):
  - X-axis: Inference latency (ms), log scale, 10ms to 1000ms
  - Y-axis: WAPE (lower = better), 1% to 15%
  - Plotted points (each labeled, navy circle with white text abbreviation):
    - Naïve: (15ms, 13%)
    - ARIMA: (50ms, 8%)
    - Chronos-Tiny: (80ms, 4.5%)
    - Chronos-Small: (180ms, 3.5%)
    - Chronos-Base: (400ms, 2.8%)
    - Chronos-Large: (900ms, 2.5%)
  - Pareto frontier drawn as a teal dashed curve from top-left to bottom-right
  - Orange star on Chronos-Small labeled "Sweet spot for batch scoring"
  - Red zone overlay for x > 500ms labeled "Too slow for real-time"
- Below chart: 3-column deployment guidance:
  - "Real-time alerts (<50ms): ARIMA or Naïve"
  - "Batch overnight (no constraint): Chronos-Large"
  - "Balanced batch (1–5 min window): Chronos-Small"

---

### Slide 10 — Calibration: What Intervals Actually Promise

**Visual layout:**
- Title: "Interval coverage ≠ calibration" — H1, orange (provocative framing)
- Left column (45%): Concept explanation
  - "A model is calibrated if its stated 80% interval contains the truth 80% of the time — across all series, all horizons, all time periods."
  - "Aggregate coverage can hide entity-level disasters."
  - Example: 81% coverage = entity_00 has 99% (too wide), entity_11 has 45% (too narrow)
- Right column (50%): Reliability diagram illustration
  - X-axis: Nominal coverage level (10%, 20%, ... 90%)
  - Y-axis: Empirical coverage
  - Perfect calibration line: diagonal navy dashed
  - Example model: plotted in teal (slightly below diagonal = slightly overconfident)
  - Shaded zone between model and diagonal
  - Annotation: "Below diagonal = overconfident (intervals too narrow)"
- Bottom callout (amber, pitfall): "Always check calibration per entity group — bank A and bank B may have very different coverage."

---

### Slide 11 — Embedding-Based Downstream Tasks

**Visual layout:**
- Title: "MOMENT: from forecasting to classification and segmentation" — H1
- Three-row pipeline diagram (full width):
  - Row 1: "Pretrained MOMENT encoder" — large dark blue box, center
    - Input: "Raw time window (512 steps)" (left arrow in)
    - Output: "Fixed-size embedding vector (1024-dim)" (right arrow out)
  - Row 2: "Freeze encoder, add task head" — three boxes branching from embedding:
    - Box A (teal): "Logistic regression" → "4-class archetype label"
    - Box B (navy): "Linear layer" → "Forecast output"
    - Box C (orange): "PELT on embedding sequence" → "Change-point timestamps"
  - Labels: "Classification task", "Forecasting task", "Segmentation task"
- Below diagram: insight box (teal background)
  - "One pretrained encoder unlocks three operational tasks without retraining. The embedding is the asset."

---

### Slide 12 — Live Demo Slide (Classification + Segmentation)

**Visual layout:**
- Same "HANDS-ON" amber banner as Slide 8
- Title: "Live Demo: MOMENT Embeddings → Classification + Segmentation"
- Left column: Classification checklist
  - [ ] Generate 4-class windows (normal, campaign, drift, shock)
  - [ ] Extract MOMENT embeddings
  - [ ] Train logistic regression
  - [ ] View confusion matrix
  - Expected: >90% accuracy with linear probe
- Right column: Segmentation checklist
  - [ ] Generate long series with 3 regime changes
  - [ ] Create rolling windows + embed
  - [ ] Run PELT in embedding space
  - [ ] Compare predicted vs true boundaries
  - Expected: boundaries within ±60 steps of ground truth

---

### Slide 13 — Governance and SR 11-7 for Foundation Models

**Visual layout:**
- Title: "Governing what you cannot fully explain" — H1
- Full-width governance requirements table:

| SR 11-7 Requirement | Classical Model | Foundation Model | Mitigation |
|---------------------|-----------------|------------------|------------|
| Conceptual soundness | Strong | Moderate | Architecture paper + pretraining docs |
| Data quality | Controlled | Partially unknown | Pretraining data card review |
| Ongoing monitoring | Standard | Required | Drift + coverage monitoring |
| Explainability | Full | Limited | SHAP on embeddings, LIME wrappers |
| Validation | Well-established | Emerging practice | Independent out-of-time backtest |
| Reproducibility | Deterministic | Seed-controlled | Pin model version + inference seed |
| Challenger model | Optional tier 1 | Required | ARIMA or LightGBM as permanent baseline |

- Color coding: red-amber-green per cell for compliance readiness
- Bottom recommendation box (navy): "Deploy foundation models as ensemble COMPONENTS. Never as the sole model in a material-risk decision system without a validated challenger baseline."

---

### Slide 14 — Ensemble Architecture Recommendation

**Visual layout:**
- Title: "Recommended ensemble for regulated environments" — H1
- Center: circular ensemble diagram
  - Center circle: "Ensemble output" (orange fill)
  - Three input circles connected to center:
    - Circle 1 (gray): "ARIMA" — "30% weight | Interpretable baseline"
    - Circle 2 (teal): "LightGBM" — "30% weight | Feature-aware, explainable"
    - Circle 3 (navy): "Chronos-Small" — "40% weight | SOTA accuracy, diversity"
  - Each connection arrow labeled with weight
- Right panel: weight selection guidance
  - "Weights chosen by: validation-set Stacking or equal-weighted start"
  - "Review weights every quarter or after any model retrain"
  - "If Chronos WAPE > ARIMA WAPE on validation: revert to 0% Chronos"
- Bottom: calibration note: "Ensemble intervals need post-hoc recalibration — conformal prediction recommended."

---

### Slide 15 — Decision Framework

**Visual layout:**
- Title: "When to use foundation models" — H1
- Full-width decision tree (flowchart):
  - Start: "New time series problem"
  - Branch 1: "History < 200 points?" → YES → "Foundation model first choice (zero-shot)"
  - Branch 2: "History >= 200 points?" → "Latency requirement?"
    - "<30ms" → "ARIMA / Naïve only"
    - "30–200ms" → "LightGBM or Chronos-Tiny"
    - ">200ms" → "Chronos-Small or -Base"
  - After foundation model: "Full explainability required?"
    - YES → "Add ARIMA challenger, document both"
    - NO → "Chronos + ARIMA ensemble recommended"
  - Final node: "Run calibration check → deploy with monitoring"
- Each decision node: rounded rectangle, navy border
- YES/NO labels on branches in colored circles (green/red)

---

### Slide 16 — Key Takeaways

**Visual layout:**
- Title: "What to take away from this session" — H1
- Six numbered takeaway cards (2×3 grid):
  1. (orange border) "Foundation models set a new SOTA baseline for zero-shot forecasting — always try Chronos before custom deep learning."
  2. (teal border) "Zero-shot is the starting point, not the endpoint. Check calibration before any business use."
  3. (navy border) "MOMENT embeddings unlock classification and segmentation without labeled retraining."
  4. (amber border) "Latency budget defines model size. Chronos-Small is the sweet spot for most batch workflows."
  5. (teal border) "Governance requires a validated challenger and ongoing monitoring — even for SOTA models."
  6. (navy border) "Ensemble strategy: ARIMA (30%) + LightGBM (30%) + Chronos (40%) balances accuracy, interpretability, and risk."
- Bottom transition note (italic, mid-gray): "Next: Classification, Segmentation, and Reconciliation — going beyond the forecast."

---

### Slide 17 — Session 04 Handoff Slide

**Visual layout:**
- Title: "Exercises and Reference"
- Two columns:
  - Left: "Participant Notebook" (orange header card)
    - Filename: `04_exercises_participant.ipynb`
    - "7 exercises — 45 minutes recommended"
    - "Covers all demo sections with scaffolded TODOs"
  - Right: "Solutions Notebook" (navy header card)
    - Filename: `04_solutions_reference.ipynb`
    - "Available after session for self-study"
    - "Includes pitfall notes and extension ideas"
- Bottom bar: "Session 05 begins at 14:30. Break at 14:20."

---

## 3. Instructor Notes by Slide

| Slide | Talking Time | Key Interaction | Watch For |
|-------|-------------|-----------------|-----------|
| 1 | 30s | None | Silence = signal to start |
| 2 | 1 min | "Where are you in your team's ML stack?" | Get a show of hands |
| 3 | 3 min | "Who has used Chronos in production?" | Expect few hands — it's new |
| 4 | 2 min | None | Do not read every card — just highlight differences |
| 5 | 4 min | Walk through quantization insight | This is the "aha" moment |
| 6 | 3 min | Point out Output Type row | "Point vs distribution is the key business question" |
| 7 | 3 min | Ask: "Which would your team choose first?" | Push toward zero-shot first |
| 8 | 15 min | LIVE DEMO | Have notebook open before slide appears |
| 9 | 3 min | Ask: "What's your latency SLA?" | Anchor to specific use cases |
| 10 | 4 min | Show reliability diagram slowly | This is conceptually hard |
| 11 | 3 min | Point to embedding as reusable asset | Repeat "one encoder, three tasks" |
| 12 | 12 min | LIVE DEMO | Classification demo fast, segmentation is the payoff |
| 13 | 5 min | "What would your model risk team say?" | Expect governance discussion |
| 14 | 3 min | "Would your team use this split?" | Open for 30s debate |
| 15 | 2 min | Walk through decision tree live | Have learners follow along |
| 16 | 2 min | Read each takeaway aloud | Pace is slow — let it land |
| 17 | 1 min | Announce break time | Notebooks already distributed |

---

## 4. Design Consistency Checklist (For Slide Reviewer)

Before finalizing any session slide deck, verify:

- [ ] Ghost session numeral on title slide
- [ ] Progress bar on slide 2 with correct segment highlighted
- [ ] Color palette exactly matches design system (no ad-hoc colors)
- [ ] Every chart has labeled axes with units
- [ ] All "HANDS-ON" slides have amber banner
- [ ] Pitfall/warning boxes use amber `#F5C842` fill consistently
- [ ] Code blocks use `#1E2A3A` background with JetBrains Mono
- [ ] Footer bar on every slide
- [ ] Header includes session ID and time range
- [ ] No orphaned bullet points (minimum 2 bullets per group)
- [ ] Transition animation: Fade (200ms) — no fly-in or other motion effects
