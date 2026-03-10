# Presenter Notes — Session 05: Classification, Segmentation, and Reconciliation
**Time:** 14:30–15:30 | **Duration:** 60 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the slides during the session.

---

## Pre-Session Checklist

Run these steps at least 15 minutes before the session starts (ideally during the lunch break):

- [ ] Open `05_demo_instructor.ipynb` in Colab or Jupyter
- [ ] Run `cell-003` (pip install) — `sktime`, `ruptures`, and `hierarchicalforecast` install in ~60 seconds
- [ ] Run `cell-004` (imports) — verify no `ModuleNotFoundError` before the session
- [ ] Run `cell-005` (data generators) — confirm "Helper functions loaded." output
- [ ] **Pre-load Chronos** (cell-012): `ChronosPipeline.from_pretrained("amazon/chronos-t5-small")` — first download is ~400 MB and takes 1-3 minutes; subsequent runs use the local HuggingFace cache
- [ ] Run `cell-013` (hook verification) — confirm `type(chronos_pipeline.model.encoder.final_layer_norm)` returns a non-None module type; this is the forward hook target
- [ ] Run the Section 1 cells (Rocket) — verify the confusion matrix renders correctly
- [ ] Confirm `ruptures` is imported without error (`import ruptures as rpt`)
- [ ] Confirm `hierarchicalforecast` is importable (`from hierarchicalforecast.core import HierarchicalReconciliation`)
- [ ] Print the class distribution from `make_archetype_data`: should show `[80, 80, 80, 80]`
- [ ] Check available RAM — Chronos t5-small requires ~1.5 GB; if memory is tight, close other notebooks

---

## Section 0 — Setup
**Timing:** 2 min | **Slides:** 1-2

**Talking points:**
- Welcome participants back from the Session 04 break. "We just saw what pretrained models can do for forecasting. Now we ask: what else can they do?"
- Preview the three task types: "Classification answers 'what pattern is this?', Segmentation answers 'where did it change?', Reconciliation answers 'do our forecasts agree with each other?'"
- The four behavioral archetypes have direct banking names — say them aloud: stable growth, seasonal cyclic, stress decline, volatile spiky. "Think of 4 different client accounts in your credit portfolio. Each has a different pattern. Each needs a different response."

**Expected output:** All helper functions print "Helper functions loaded."

---

## Section 1 — Supervised Classification: Rocket
**Timing:** 12 min | **Slides:** 3-5

**Talking points:**
- Explain the Rocket mechanism in one sentence: "10,000 random convolutional kernels, each producing two features (max and PPV), then a ridge classifier on the 20,000 features. No gradient training, no architecture choices — just random projections that happen to work."
- Cell `s05-cell-007` (plot): Walk the four subplots slowly. Ask the audience: "If you had 100 of these series in each bucket, which two buckets would a simple human rule confuse?" Wait for answers before running the classifier.
- Cell `s05-cell-008` (train + classify): "Rocket fits in under 5 seconds on CPU. The whole pipeline is faster than ARIMA." Point out F1-macro vs accuracy — both should be high on this balanced dataset.
- Cell `s05-cell-009` (confusion matrix): The off-diagonal cells are the teaching moment. Highlight the most confusing class pair. "What characteristic makes these two classes look similar to a kernel-based classifier?"
- Cell `s05-cell-010` (imbalance): "This is the real production scenario. Class 2 — stress decline — is rare. Watch what happens to its F1."

**Interaction cue:** "If your bank has 1000 credit accounts and only 8% are in stress decline, what F1 for class 2 would you require before deploying this model for automated provisioning decisions? What happens if F1 is 0.4?"

**Expected output:** F1-macro above 0.75 on balanced data. On imbalanced data without weighting, class 2 F1 should drop noticeably.

**Watch for:** If `sktime` is not installed, `RocketClassifier` import fails. Fall back: describe the Rocket algorithm conceptually and run a simpler feature-based classifier using `sklearn` with manually computed catch22-style features (mean, std, autocorr at lag 1, 7).

---

## Section 2 — Embedding-Based Classification with Chronos
**Timing:** 12 min | **Slides:** 6-8

**Talking points:**
- "The Chronos model we loaded for forecasting in Session 04 is still loaded. We are going to reuse it for something it was never designed for: classification. No fine-tuning, no new model download."
- Explain the forward hook: "We intercept the encoder's output just before it reaches the forecasting head. We capture the hidden state tensor and mean-pool over the sequence dimension. That 512-dimensional vector is now our feature vector."
- Start the embedding extraction cell running, then continue narrating: "While this runs — 2 to 5 minutes on CPU — notice that we are running exactly one forward pass per sample. In production, you would batch this. But the key point is: the encoder sees a 64-step time series and produces a rich latent representation."
- Cell `s05-cell-014` (compare): Show the comparison table. "Rocket was trained end-to-end on time series features in seconds. Chronos was trained on a billion time series for forecasting and never saw a classification objective. Yet the logistic regression on top of Chronos embeddings is competitive. Why? Because useful time series features for forecasting are also useful for classification."
- Cell `s05-cell-015` (PCA): "Tight clusters that do not overlap in PCA space mean the encoder already separated these patterns in high-dimensional space. The logistic regression just draws hyperplanes between clusters it did not create."

**Interaction cue:** "In your team, what 4 behavioral archetypes matter most for your credit or insurance portfolio? Would you trust a frozen forecasting encoder to represent those archetypes without any domain-specific fine-tuning?"

**Runtime warning:** Embedding extraction for 320 samples takes 2-5 minutes on CPU. Start the cell running, narrate the concept, then return to the output. On GPU it takes ~15 seconds.

**Watch for:** If `_captures` is empty after the hook run, the model path changed in a newer checkpoint. Run `print(dict(list(chronos_pipeline.model.encoder.named_modules())[-5:]))` to identify the correct final layer norm.

---

## Section 3 — Change-Point Detection with PELT
**Timing:** 10 min | **Slides:** 9-10

**Talking points:**
- Frame the problem: "Segmentation is not about predicting what comes next. It is about finding where the series changed its behavior. Banks need this for credit cycle monitoring. Insurers need it for detecting when loss ratios shifted."
- Cell `s05-cell-017` (regime series): "Four distinct operating regimes: stable expansion, credit stress, policy intervention recovery, new normal. The true boundaries are at timesteps 150, 350, and 480. Your task is to find them algorithmically."
- Cell `s05-cell-018` (penalty sensitivity): **Run this live and walk through the table.** "Penalty 1: too many detections — the algorithm is fitting to noise. Penalty 50: only one detection, misses two real boundaries. The art is choosing a penalty that matches the expected number of regimes. In production, you validate against a labelled holdout."
- Cell `s05-cell-019` (visualization): "Orange lines are what PELT detected. Black dashed lines are truth. The Hausdorff distance tells you the worst-case miss. In a daily credit cycle series, a Hausdorff of 30 means worst-case 30 days late detecting a regime change. Is that acceptable for your provisioning trigger?"

**Interaction cue:** "In your regulatory reporting, you need to flag a structural break in a credit metric. What is the maximum acceptable delay between the true structural break and your detection? How would you validate that PELT meets that tolerance?"

**Expected output:** True breakpoints at [150, 350, 480]. PELT with pen=5 should detect 3 breakpoints close to the true ones. Hausdorff below 30 timesteps is a good result.

**Watch for:** If `ruptures` is not installed, `import ruptures as rpt` fails at the top of the notebook. Fallback: describe PELT conceptually and demonstrate with `statsmodels.tsa.stattools.breakvar_heteroskedasticity_test` as a simpler alternative.

---

## Section 4 — Hierarchical Reconciliation with MinT
**Timing:** 12 min | **Slides:** 11-13

**Talking points:**
- "Every insurer and bank has hierarchical data: total company, then divisions, then product lines, then individual policies. If your forecasting models work independently at each level, their outputs will not agree. Product line forecasts will not sum to the division forecast. This is a governance failure."
- Cell `s05-cell-021` (data): "11 series, 3 levels. The summing constraint is a business rule, not a statistical option. Before any discussion of accuracy, coherence is a hard requirement."
- Cell `s05-cell-022` (AutoARIMA): "One model per series, all fitted in parallel with statsforecast. This gives us independent base forecasts — the raw output before we enforce the summing constraint."
- Cell `s05-cell-023` (reconciliation): Explain the summing matrix S: "S has one row per series (11), one column per leaf series (8). Each row encodes which leaves contribute to that aggregate. Total is all 8; North is the first 4; each leaf is just itself. MinT uses S to find the minimum-trace adjustment that makes leaf forecasts coherent."
- Cell `s05-cell-024` (coherence): "Coherence ratio should be 1.0 or very close to 1.0. If it is not, check the S matrix construction. Any violation here is a model failure — not a metric shortfall, a hard constraint violation."
- Cell `s05-cell-025` (WAPE comparison): "MinT sometimes improves WAPE (it uses cross-series covariance information), sometimes hurts it (it adjusts a well-performing series to satisfy a constraint). The primary purpose of reconciliation is coherence, not accuracy improvement."

**Interaction cue:** "If MinT reconciliation worsens WAPE for your best-performing leaf-level model, would you still apply it? What business argument would you make to your product manager whose model gets degraded?"

**Runtime warning:** AutoARIMA on 11 series over 365 days takes 30-90 seconds. Start this cell and continue narrating.

**Watch for:** `HierarchicalReconciliation.reconcile` requires `unique_id`, `ds`, and `y` columns. If `train_hier` was modified by an earlier cell and column names changed, the call will fail with a `KeyError`. Always re-run the data generation cell before the reconciliation cell in a fresh session.

---

## Section 5 — Evaluation for Structured Outputs
**Timing:** 5 min | **Slides:** 14

**Talking points:**
- "Each task type has its own evaluation protocol. Using RMSE for classification or accuracy for segmentation is a category error."
- Walk the evaluation table: "F1-macro for classification because classes are equally important. Hausdorff for segmentation because the worst-case miss is the risk measure. Coherence ratio for reconciliation because it is a binary requirement: either coherent or not."
- Point out ROC-AUC for classification: "ROC-AUC is threshold-independent. It tells you how well the model separates classes regardless of where you draw the decision boundary — useful when the operating threshold will be tuned in production."

**Expected output:** F1-macro above 0.75 for both classifiers, Hausdorff below 30 timesteps, coherence ratio 1.0.

---

## Section 6 — Governance and SR 11-7
**Timing:** 4 min | **Slides:** 15

**Talking points:**
- Do not read every row of the governance table aloud. Walk the columns: Requirement, What is needed, SR 11-7 relevance.
- Highlight the "Embedding model provenance" row: "When you deploy a classifier that uses Chronos as its backbone, you now have a vendor dependency. The model risk team needs to know the exact checkpoint hash. If Amazon releases a new checkpoint that changes the embedding space, your classifier's performance will change silently."
- Highlight the "Ongoing monitoring plan" row: "A model card without a monitoring section is incomplete under SR 11-7. The monitoring plan specifies what metric, what threshold, what frequency, and who owns the escalation."

**Interaction cue:** "Which row in this table would your model risk officer flag as the hardest to satisfy? What would make it easier?"

---

## Section 7 — Debrief
**Timing:** 2 min

Read the 6 takeaways on the last markdown cell slowly, one at a time. Ask: "Which of the three tasks — classification, segmentation, or reconciliation — is most relevant for your current work? What is one thing from today you would bring back to your team?"

Announce that the break is 5 minutes and Session 06 starts at 15:30.

---

## Common Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| `RocketClassifier` import error | `ModuleNotFoundError: sktime` | Run `!pip install sktime` in a new cell; restart kernel |
| Rocket 2D input error | `ValueError: Expected 3D array` | Add `X_3d = X[:, np.newaxis, :]` before `rocket.fit()` |
| Chronos download slow | Cell running >5 min | Use `amazon/chronos-t5-tiny` (~50 MB) as fallback; embeddings will have smaller hidden_dim |
| `_captures` empty after hook | `KeyError: 'enc'` | Run `dict(list(pipeline.model.encoder.named_modules()))` and locate the actual final layer norm name |
| `ruptures` 1D input error | `ValueError: Input must be 2D` | Use `signal.reshape(-1, 1)` before `algo.fit()` |
| PELT too many breakpoints | 10+ boundaries detected | Increase `pen` to 20 or 50; sweep and show elbow |
| `hierarchicalforecast` reconcile fails | `KeyError: unique_id` | Verify `base_forecasts` has columns `[unique_id, ds, y_hat]` before calling `reconcile` |
| MinTrace OOM | `MemoryError` during covariance estimation | Switch to `MinTrace(method='wls_struct')` which does not require full covariance matrix |
| `AutoARIMA` convergence warning | `ConvergenceWarning` on some series | Suppress with `warnings.filterwarnings("ignore")`; the fallback model in statsforecast handles convergence failures automatically |
| Stratified split failure (imbalanced exercise) | `ValueError: The least populated class has only N members` | Reduce `test_size` to 0.20 or use manual splitting |

---

## Fallback Plan If Model Download Fails

If the Chronos download fails (network timeout, storage limit):

1. **Sections 1 and 3 are fully independent of Chronos.** Run Rocket (Section 1) and PELT (Section 3) without Chronos. These cover 22 of the 60 session minutes.
2. For Section 2 (embedding classification), narrate the forward hook mechanism and show the code without executing. Reference the PCA output from the Session 04 demo as a visual stand-in.
3. For Section 4 (MinT reconciliation), the `statsforecast` and `hierarchicalforecast` libraries are independent of Chronos. This section runs fully without any model download.
4. If `sktime` fails to install, fall back to a manual feature extraction classifier: compute [mean, std, autocorr_lag1, autocorr_lag7, slope, max_abs_diff] per sample and train `sklearn.LogisticRegression`. The pedagogical point about feature-based classification still holds.

Do not use mock data or stub predictions as a fallback. Narrate the expected output from the printed values in these notes instead.

---

## Timing Reference

| Cell block | Expected runtime (CPU) | Notes |
|------------|------------------------|-------|
| All data generators | < 1 second | Pure Python/numpy |
| Rocket fit (320 samples) | 5-15 seconds | Depends on number of kernels (10,000) |
| Rocket predict | < 1 second | |
| Chronos load (first run) | 60-180 seconds | 400 MB download |
| Chronos load (cached) | 5-15 seconds | |
| Chronos embedding extraction (320 samples) | 120-300 seconds (CPU) / 10-20 seconds (GPU) | One forward pass for all 320 |
| PELT fit + predict | < 2 seconds | |
| AutoARIMA (11 series, 365 days) | 30-90 seconds | |
| MinT reconciliation | < 5 seconds | |
