# Presenter Notes — Session 04: SOTA and Foundation-Style Models
**Time:** 13:15–14:30 | **Duration:** 75 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the slides during the session.

---

## Pre-Session Checklist

Run these steps the night before or at least 30 minutes before the session starts:

- [ ] Open `04_demo_instructor.ipynb` in Colab or Jupyter
- [ ] Run cell `cell-01-install` to install all packages (chronos-forecasting, timesfm, ruptures)
- [ ] Run cells 0–3 (setup + helpers) to confirm imports succeed without errors
- [ ] Pre-load the Chronos model (cell `cell-10-chronos-load`) — first download is ~400MB and takes 1–3 minutes. After first run it is cached.
- [ ] Pre-load TimesFM (cell `cell-14c-timesfm-load`) — first download is ~800MB. After first run it is cached.
- [ ] Confirm device: `print(device)` should show "cuda" if a GPU runtime is available (preferred for TimesFM).
- [ ] Verify the three-entity panel plot (cell `cell-08-data-plot`) renders correctly: the middle subplot should show a clear step change at day 130.
- [ ] Have `presentation_guide.md` open for slide design reference.

---

## Section 0 — Title & Setup
**Timing:** 1–2 min | **Slides:** 1–2

**Talking points:**
- Welcome participants back from lunch with energy: "This session is where classical statistics ends and the new paradigm begins."
- Frame the session goal: "We are not here to declare a winner. We are here to see what changes when you have access to a pretrained model with no training effort."

**Interaction cue:** Ask for a show of hands — "Who has run Chronos on your own data? Who has heard of TimesFM?"

---

## Section 1 — The Paradigm Shift
**Timing:** 3–4 min | **Slides:** 3–4

**Talking points:**
- Walk the timeline slide slowly: NLP (2018) → Vision (2021) → Audio (2022) → Time Series (2023–2024). "We are the last major domain. That means the tooling is fresh and the governance frameworks are still catching up."
- The landscape table: do NOT read every cell. Point out the "Output type" column — probabilistic vs point is the single most important axis for banking and insurance use cases.

**Interaction cue:** "If you could only use one of these models in production tomorrow — no fine-tuning, no governance sign-off — which one would you choose and why?" Take 3 answers.

**Expected output:** The model registry code cell (cell-05) prints metadata; highlight that models load from HuggingFace with one line.

---

## Section 2 — Data Setup
**Timing:** 2 min | **Slides:** 8 (left column setup)

**Talking points:**
- Briefly explain the financial panel: 12 entities, 640 training days, 28-day forecast horizon.
- The three-panel plot uses purpose-built series — not the financial panel — to guarantee each subplot shows its labelled pattern cleanly. Mention this explicitly so participants do not wonder why entity names differ.

**Expected output:** Three subplots should be unmistakably distinct: (1) monotone upward line, (2) clear step change mid-series, (3) strong oscillating seasonal pattern.

**Watch for:** If the seasonal subplot looks flat, check that `make_demo_triad` ran with `seed=42`.

---

## Section 3 — Zero-Shot Forecasting with Chronos
**Timing:** 12–15 min | **Slides:** 8–9

**Talking points:**
- The model loading cell (cell-10): "Loading takes 20–60 seconds on the first run. On subsequent runs, it comes from the local HuggingFace cache. In production, model weights would be baked into a container image."
- `predict_df` takes a long-format DataFrame — no loops over entities, no manual alignment. This is the workflow contrast worth emphasising: one line replaces a for-loop over 12 ARIMA fits.
- The comparison table (cell-13): WAPE per entity, sorted. Point out any entity where Chronos is clearly worse than naive. "That entity is worth investigating — what is different about it?"

**Interaction cue (cell-14 plot):** "The left chart shows Chronos at its best. The right shows where the advantage shrinks. What characteristic would lead you to choose ARIMA over Chronos for that right-hand entity?"

**Expected output:** Mean WAPE ~2.5%, mean 80% coverage ~81%. If numbers are significantly off, check that the model loaded correctly and that `forecast_col` matches the actual column name in `pred_df`.

**Runtime warning:** The `predict_df` call for 12 entities may take 30–90 seconds on CPU. On GPU it is ~5 seconds. Keep the session moving by narrating what is happening while it runs.

---

## Section 3b — TimesFM Point Forecast Comparison
**Timing:** 5 min | **Slides:** 6 (comparison table)

**Talking points:**
- TimesFM loads separately and uses a different API from Chronos. This is the first opportunity to show that the foundation model ecosystem is not standardised yet — participants will need to learn multiple APIs.
- The critical contrast: TimesFM gives you one number per time step. Chronos gives you a distribution. "If your downstream use case is capital allocation, which do you need?"
- The bar chart: TimesFM WAPE may be lower or comparable to Chronos on some entities — acknowledge this honestly. "Lower WAPE does not mean better model if you lose interval calibration."

**Interaction cue:** "Would your model risk team approve a model that cannot produce prediction intervals for a capital buffer use case?"

**Runtime warning:** TimesFM first load is ~800MB. If download is slow, skip this section and refer participants to the model card in the landscape table.

---

## Section 4 — Calibration Reliability Diagram
**Timing:** 5 min | **Slides:** 10

**Talking points:**
- This is conceptually the hardest slide in the session. Slow down.
- The calibration step re-runs `predict_df` with 9 quantile level pairs (narrow to wide intervals). This takes 30–60 seconds — use the time to explain the concept verbally.
- Walk the diagonal slowly: "If the model says 80% interval, 80% of true values should be inside. If only 65% are inside, we are overconfident. For stress testing capital buffers, overconfidence kills."
- Point out the shape of the curve relative to the diagonal and name the direction.

**Interaction cue:** "If your model is systematically overconfident at the 90% level, what would you do before deploying it for VaR calculations?"

**Expected output:** The model curve should be close to the diagonal with slight deviations. If the curve is far off, confirm that `interval_lo/hi` are correctly paired (narrow intervals → low nominal).

---

## Section 5 — Cold-Start Benchmark
**Timing:** 5 min | **Slides:** (not on main slides — this is notebook-only content)

**Talking points:**
- This section quantifies the foundation model's biggest advantage: it does not need much history.
- Walk the chart: x-axis is history length, y-axis is WAPE. The gap between ARIMA and Chronos should be largest at 7–30 days.
- Real-world anchor: "New product launches in banking or new insurance lines: you have 2 weeks of history. ARIMA is unreliable. Chronos gives you a working forecast from day one."

**Runtime warning:** 6 history lengths × 2 models = 12 inference calls. Allow 2–3 minutes. Reduce `history_lengths` to [14, 30, 60, 120] if time is tight.

---

## Section 6 — Chronos Encoder Embeddings for Classification
**Timing:** 8 min | **Slides:** 11–12

**Talking points:**
- The key insight: the same Chronos model we used for forecasting can be repurposed for classification without any fine-tuning or new model downloads.
- Explain the forward hook mechanism briefly: "We intercept the encoder's output before it reaches the forecasting head. The encoder has never been trained for classification — but its representations are rich enough that a logistic regression can separate 4 classes with high accuracy."
- The PCA plot: "Tight, separated clusters mean the encoder already knows these patterns. The linear classifier just draws boundaries between clusters it did not create."

**Interaction cue:** "In your team, what would you label as the 4 most important behavioral archetypes in your time series portfolio?"

**Runtime warning:** Embedding extraction runs one Chronos forward pass per window. For 320 windows at batch_size=8, expect 2–5 minutes on CPU. Start this cell running and continue narrating.

---

## Section 7 — Chronos Encoder Embeddings for Segmentation
**Timing:** 5 min | **Slides:** 11

**Talking points:**
- Segmentation is the "where did it change?" question. Raw change-point detection is brittle to noise. Embedding-space detection is more robust because the encoder captures distributional shape, not raw amplitude.
- The PELT penalty (`pen=8`) is hand-tuned for this synthetic series. In production it must be validated against labelled examples. Mention this as a deployment consideration.
- Show the boundary error table: "We are within ±60 steps of the true boundary, which in this daily series means ±60 days. Whether that is acceptable depends on the use case."

**Interaction cue:** "What tolerance for boundary error would be acceptable in your regulatory reporting context?"

---

## Section 8 — Ensemble Construction
**Timing:** 5 min | **Slides:** 14

**Talking points:**
- The ARIMA+Chronos ensemble at 30/70 is illustrative. In production, weights are tuned on a validation holdout.
- The bar chart should show the ensemble mostly between ARIMA and Chronos, occasionally beating both. If it beats both, explain the bias-variance tradeoff: "Two models that make different types of errors can combine to cover each other's blind spots."
- The governance angle: "ARIMA here serves the role of the SR 11-7 challenger baseline. The ensemble is already the compliant deployment pattern."

**Interaction cue:** "If Chronos degrades for 3 consecutive weeks, what should happen automatically in your production system?"

---

## Section 9 — Governance Checklist
**Timing:** 4 min | **Slides:** 13

**Talking points:**
- Do not read the checklist aloud. Walk the table columns: requirement, classical model status, foundation model status, mitigation.
- Highlight the "Ongoing monitoring" row: "This is the one practitioners most often underestimate. The model will degrade. You need to know when and how fast."
- The 28-item checklist: "This is a starting point. Your model risk function will extend it. But having a checklist at all is the first step."

**Interaction cue:** "Which row in this table would your model risk officer flag as the hardest to satisfy for a Chronos deployment?"

---

## Section 10 — Debrief
**Timing:** 2 min

Read the 6 takeaways slowly, one at a time. Ask for any final questions before announcing the break.

---

## Common Colab Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| OOM during Chronos load | `RuntimeError: CUDA out of memory` | Switch to CPU: `device = "cpu"` |
| `predict_df` KeyError | `"mean" not in columns` | Print `pred_df.columns.tolist()` and update `FORECAST_COL` |
| TimesFM import error | `ModuleNotFoundError: timesfm` | Run `!pip install --no-deps timesfm` in a fresh cell |
| PELT too many breakpoints | Detected 10+ boundaries | Increase pen: `algo.predict(pen=20)` |
| Chronos embeddings shape error | `enc.mean(axis=1)` fails | Print `enc.shape`; if 2D, skip the mean: `outs.append(enc)` |
| Hook not capturing | `_hook_captures` is empty | Confirm `pipeline.model.encoder.final_layer_norm` exists by printing the module |

## Fallback Plan If Model Download Fails

If the Chronos download fails (network timeout, storage limit):
1. Use `autogluon/chronos-2-small` instead of `amazon/chronos-2` — it is ~20MB.
2. If all Chronos loads fail, fall back to the ARIMA-only sections (Sections 5 and 8) and narrate Sections 3–4 without running them.
3. TimesFM can be skipped entirely — describe it verbally using the landscape table in the slide deck.

Do not use mock data or stub predictions as a fallback. Narrate the expected output from the printed values in these notes instead.
