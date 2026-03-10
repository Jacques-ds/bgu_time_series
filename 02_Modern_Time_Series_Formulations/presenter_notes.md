# Presenter Notes — Session 02: Modern Time Series Problem Formulations
**Time:** 10:00–11:00 | **Duration:** 60 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the slides during the session.

---

## Pre-Session Checklist

Run these steps the night before or at least 30 minutes before the session starts:

- [ ] Open `02_demo_instructor.ipynb` in Colab or Jupyter
- [ ] Run cell `s02d-cell-003` (install) to confirm all packages install without error
- [ ] Run cells 0–4 (setup + helpers + make_claims_panel_data) to confirm imports and data generation succeed
- [ ] Pre-run the quantile regression section (Section 1) so LightGBM models are cached — first fit takes 20–40 seconds
- [ ] Pre-run the CV section (Section 2) — 5 folds x LightGBM = approximately 60 seconds
- [ ] Pre-run the global vs local comparison (Section 3) — AutoARIMA per entity takes 1–3 minutes
- [ ] Confirm the 2x4 panel plot in Section 0 renders correctly: all 8 entities should have visibly different scales and volatility
- [ ] Confirm the CV diagram (Section 2) renders two clearly distinct bar charts
- [ ] Have the topic map (`01_workshop_topic_map.md`) open for cross-session reference

---

## Section 0 — Title & Setup
**Timing:** 2–3 min | **Slides:** 1–2

**Talking points:**
- Bridge from Session 01: "In the last hour we established the vocabulary — ARIMA, ETS, feature engineering, and how not to evaluate time series models. This session asks a harder question: how do we make those models production-ready for a regulated banking or insurance environment?"
- Frame the three core shifts: point to interval, in-sample to out-of-time, one-per-series to one-for-all. Write these on the board or whiteboard if available.
- "Every topic we cover today is motivated by a real production failure that has happened at a bank or insurer."

**Interaction cue:** Ask "who has a forecasting model in production right now?" and "is it evaluated with walk-forward CV or some other method?" Use answers to calibrate how much depth to go into on the CV section.

---

## Section 1 — Probabilistic Forecasting
**Timing:** 12–15 min | **Slides:** 3–6

**Talking points:**
- Start with the motivation before showing any code. "If I told you that tomorrow's motor claims would be 137 — what would you do with that number? Would you set aside exactly 137 claims-worth of capital? Of course not. You want a range."
- Explain the pinball loss formula slowly: "At q=0.50, the loss is symmetric. Every unit of under-forecasting costs the same as every unit of over-forecasting. At q=0.90, under-forecasting is penalised 9x more. The model learns to push its prediction upward until under-forecasting is rare."
- Walk through the Winkler score formula: width + penalty for misses. "A wide interval that always includes the truth is better than a narrow interval that misses often. The Winkler score penalises the cost of being wrong when the interval misses, calibrated by alpha."
- After showing the interval plot: "The shaded region is the 80% prediction interval. Look at the test period — how many observations fall outside the shaded band? That should be around 20%."

**Interaction cue (after pinball cell):** "If your model risk team asked you to set claims reserves at the 75th percentile, how would you change the training code? One number changes. What is it?"

**Expected outputs:**
- Pinball losses at q=0.10 and q=0.90 will differ because claims are right-skewed (more mass above median)
- Winkler score printed below the interval plot
- Empirical 80% coverage should be between 0.65 and 0.90 on the 14-day test period

**Watch for:** If pinball at q=0.10 > pinball at q=0.50, this is unusual for right-skewed claims and worth investigating. It may mean the series has strong downward spikes on weekends that push the 10th percentile prediction below a lot of true values.

---

## Section 2 — Temporal Cross-Validation
**Timing:** 12–14 min | **Slides:** 7–9

**Talking points:**
- "Before I show you any code, I want to make one thing absolutely clear. If you evaluate a time series model with random K-fold cross-validation — where you randomly assign observations to train and test — you will get a number that is optimistic. You will go to production. The model will underperform. Your model risk officer will ask why."
- Show the CV diagram and walk it slowly. "Look at the top panel: expanding window. Each fold's training set grows. By fold 5, the model has seen almost all the history. Now the bottom panel: sliding window. Fixed window. Early data is thrown away. This is appropriate when you believe recent data is more informative than old data — for example, post-COVID consumer behaviour."
- "For SR 11-7 validation, expanding window is almost always the right choice. It replicates how the model will be used in production."
- After showing the fold-by-fold MASE table: "Does MASE improve fold over fold? If yes, more data is helping. If it plateaus or worsens, the model has stopped learning from additional history — that tells you where your effective memory horizon is."

**Interaction cue (after comparison cell):** "Looking at the two stability plots: which window type would you use for a model that has to remain accurate through a known structural break — like a COVID lockdown — and why?"

**Expected outputs:**
- CV diagram: two clearly distinct bar charts. Expanding window has growing blue bars; sliding window has constant-width blue bars.
- Fold MASE table: 5 rows, growing train_size, MASE values. Mean MASE should be printed below table.
- Stability comparison: both MASE curves plotted on same axes. Expanding window should be smoother.

**Runtime warning:** The AutoARIMA in Section 3 is the slowest cell (1–3 minutes on CPU). If you are running both sections sequentially in a live demo, start the AutoARIMA cell running before beginning your verbal walkthrough of Section 2.

---

## Section 3 — Global vs Local Models
**Timing:** 12–15 min | **Slides:** 10–11

**Talking points:**
- "Session 01 gave us ARIMA — one model per series. That works when you have 5 series. What about 500? An insurer might have 300 product-geography combinations. 300 ARIMA models, 300 monitoring pipelines, 300 retraining schedules. This is unsustainable."
- "The global model alternative: one LightGBM on all series. We tell the model which series it is by adding an entity ID feature. The model learns the shared weekly cycle from all 8 entities simultaneously, then uses the entity ID to learn the series-specific level."
- Walk through `build_panel_features`. "This is the most important function in the section. For each entity, for each timestep after the lag window, we build one row. The entity ID is encoded as an integer. All 8 entities end up in one DataFrame. The model sees pooled data."
- On the MASE comparison table: "Look at the low-volume entities — marine and cyber. They have the shortest time series per entity and the noisiest patterns. Do they benefit more from pooling? This is the data efficiency argument for global models."

**Interaction cue (after bar chart):** "There will be entities where AutoARIMA beats the global model. What would you do for those entities in production? Would you deploy a hybrid — global model for most, local for the rest? How would you make that decision automatically?"

**Expected outputs:**
- AutoARIMA per-entity forecast printed as a DataFrame (16 rows, one per entity-date)
- Global model: training set shape approximately (3800, 17)
- MASE comparison bar chart: 2 bars per entity (AutoARIMA vs global LGB), with mean MASE values printed above chart

**Watch for:** If AutoARIMA throws convergence warnings for certain entities, these are expected and handled silently by statsforecast. If an entity gets NaN MASE from ARIMA, it means statsforecast fell back to a degenerate forecast. Print `arima_fcst.isnull().sum()` to check.

---

## Section 4 — Asymmetric Loss Design
**Timing:** 8–10 min | **Slides:** 12–13

**Talking points:**
- "MSE and MAE assume symmetric costs. If you under-forecast by 100, you are penalised the same as if you over-forecast by 100. Is that true for insurance reserves? For liquidity buffers? For capital planning?"
- Walk the loss diagram slowly. "The slope on the right side — where true minus predicted is positive — is the under-forecast penalty. At q=0.50 it is 0.5. At q=0.80 it is 0.8. The slope on the left is the over-forecast penalty. At q=0.80 it is 0.2. So under-forecasting costs 4x more."
- "The implication: when you train with q=0.75, the model pushes its predictions upward until the frequency of under-forecasting is about 25%. That is exactly what an actuary needs when setting reserves at the 75th percentile."
- After the comparison plot: "The asymmetric model's distribution is shifted right. Every prediction is higher. The under-forecast rate dropped from ~50% to ~25%. This is the mechanism. It is not post-hoc adjustment. The loss function shaped the learning objective."

**Interaction cue:** "Your head of actuarial says: 'I want reserves at the 80th percentile.' You are the quant. What is the one number you change in your LightGBM training call? And what is the expected empirical under-forecast rate when you make that change?"

**Expected outputs:**
- Loss surface diagram: three curves on same axes, clearly diverging for positive errors
- Comparison metrics table printed cleanly
- Histogram: two overlapping distributions, asymmetric shifted clearly to the right

---

## Section 5 — Hierarchical Overview
**Timing:** 6–8 min | **Slides:** 14

**Talking points:**
- "This is the conceptual section. The maths are in Session 05. I want you to understand why hierarchy matters before we see the full reconciliation toolkit."
- "An insurer has 8 product lines. Finance tracks total claims and category-level (personal vs commercial) claims. If you forecast each level independently, they will not add up. Someone will notice."
- Walk the bottom-up diagram in the code. "Bottom-up: forecast the leaves (8 product lines), sum to get the categories and the total. Simplest approach. Respects the detailed forecasts. Works well when the leaf-level models are accurate."
- "Top-down goes the other direction: forecast the total, then disaggregate by historical proportions. Loses entity-level detail. MinT — Session 05 — finds the joint reconciliation that minimises total variance."

**Interaction cue:** "In your organisation: if the product team's forecast and the finance team's forecast disagree by 15%, what happens? Who wins? And what are the governance implications of having two inconsistent forecasts in the same report?"

**Expected outputs:**
- Bottom-up total forecast plotted against true total
- MAE printed: should be moderate (not zero, since leaf-level seasonal naive is imperfect)

---

## Section 6 — Governance and SR 11-7
**Timing:** 4–5 min | **Slides:** 15

**Talking points:**
- "SR 11-7 is not an optional read for practitioners in this room. It defines the minimum standard for model validation in US banks and is referenced by BNB, PRA, and ECB as a benchmark. If you are building forecasting models for a financial institution, your evaluation protocol must be defensible under SR 11-7."
- Walk the table row by row: "Conceptual soundness means the evaluator must be able to justify the methodology. Walk-forward CV is justifiable. Random split is not. Ongoing monitoring means the model must be compared against a benchmark in production every week. Benchmarking means you need a documented challenger. Out-of-sample testing means the validation data cannot have been seen during development."
- "The protocol summary at the end is the actual artefact. It must exist before results are known. The audit trail of when it was created matters."

**Interaction cue:** "If your model risk officer added one row to this table — a row you hadn't thought of — what would it be? Take 30 seconds and think. Then tell the person next to you."

---

## Session Debrief
**Timing:** 2–3 min

Read the 6 takeaways slowly and ask for questions. Then preview Session 03:
"In Session 03 we extend the global model concept to deep learning architectures — LSTM, TCN, and PatchTST. The feature engineering patterns you built today are the foundation. The difference is that deep models can learn the lag structure automatically rather than requiring you to hand-engineer it."

---

## Common Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| `statsforecast` install error | `ModuleNotFoundError: statsforecast` | Run `!pip install statsforecast` in a fresh cell; restart kernel |
| `StatsForecast.forecast()` column name changes | `KeyError: 'AutoARIMA'` | Print `arima_fcst.columns.tolist()` and update `FORECAST_COL` to match |
| LightGBM quantile crossing | q=0.10 prediction > q=0.90 prediction for some timesteps | Add `assert (preds_q[0.10] <= preds_q[0.90]).all()` to catch this; apply isotonic regression if it fires |
| AutoARIMA slow on CPU | Section 3 cell runs more than 5 minutes | Reduce to 4 entities by filtering panel before passing to StatsForecast |
| `make_claims_panel_data` returns fewer rows than expected | Panel shape is not (4000, 3) | Verify `n_entities=8` and `n_days=500`; the generator creates exactly `n_entities * n_days` rows |
| Walk-forward splits assertion error | `AssertionError: train size X < min_train Y` | Verify `n_splits * horizon < len(series) - min_train`; reduce `n_splits` or `horizon` |
| MASE returns NaN | `RuntimeWarning: invalid value in divide` | The training series is constant (zero variance). Check that seasonal naive denominator is non-zero before division |

---

## Fallback Plan If Packages Fail

If `statsforecast` fails to install (package conflict in Colab environment):
1. Replace the local AutoARIMA section (Section 3) with a manual ARIMA(1,1,1) loop using `statsmodels.tsa.arima.model.ARIMA`. The comparison will still be valid — AutoARIMA just selects the best order automatically.
2. If `lightgbm` fails, fall back to `sklearn.ensemble.GradientBoostingRegressor` with the same lag features. Accuracy will differ slightly but the methodology demonstration is intact.

Do not use mock data or stub predictions as a fallback. Narrate the expected outputs from this document instead.
