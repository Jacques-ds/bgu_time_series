# Presenter Notes — Session 01: Problem Framing & Classical Foundations
**Time:** 09:00–10:00 | **Duration:** 60 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the demo notebook during the session.

---

## Pre-Session Checklist

Run these steps the night before or at least 30 minutes before the session starts:

- [ ] Open `01_demo_instructor.ipynb` in Colab or Jupyter
- [ ] Run the pip install cell (statsmodels, statsforecast, lightgbm, scikit-learn) — first install may take 2–4 minutes
- [ ] Run cells 0–4 (setup + imports + `make_banking_volume_data`) to confirm imports succeed and data generates correctly
- [ ] Verify `df.shape == (730, 1)` and `df["volume"].min() >= 10`
- [ ] Run the ACF/PACF cell and confirm the lag-7 spike is clearly visible in the chart
- [ ] Run the ADF test cell and confirm it prints a p-value and conclusion
- [ ] Run the StatsForecast forecast cell — confirm it runs without errors (may take 15–30 seconds on first fit)
- [ ] Confirm the look-ahead bias cell prints two distinct MAE values: FLAWED << CORRECT
- [ ] Have `01_exercises_participant.ipynb` open in a second tab — participants will use it during the lab portion
- [ ] Have the topic map (`01_workshop_topic_map.md`) open for reference on session goals

---

## Section-by-Section Notes

### Section 0 — Title & Setup
**Timing:** 1–2 min | **Slides:** 1

**Talking points:**
- Open the session by anchoring expectations: "This session is the foundation. Everything in Sessions 02–07 is measured against what we build here. If you skip this, the rest of the workshop will not fully make sense."
- Frame the two principal failure modes we address today: data leakage and in-sample evaluation. "These are not theoretical risks. They are the two reasons most production time series models fail their first live test."

**Interaction cue:** Ask for a show of hands — "Who has been surprised by a model that performed well in development but failed in the first week of production?" Take 2 answers to set up the session theme.

---

### Section 1 — Use-Case Taxonomy
**Timing:** 4–5 min | **Slides:** 2–3

**Talking points:**
- Walk the taxonomy table slowly. The three columns (forecasting, classification, segmentation) appear in every session. "We will use this table as a navigation tool. When we introduce a new model, the first question is always: which task does it solve?"
- Emphasize that the task type determines the evaluation metric. "You cannot compare a forecasting model and a classification model on the same number. They optimize different objectives."
- Banking/insurance anchor: "In your organization right now, which of these three task types represents 80% of your time series work?" Take 2 quick answers.

**Interaction cue:** Ask participants to call out one use case from their team. Write 3–4 on the whiteboard and categorize them together.

**Expected output:** No code in this section — purely conceptual. Move on as soon as discussion completes.

---

### Section 2 — Temporal Data Characteristics
**Timing:** 10–12 min | **Slides:** 4–6

**Talking points:**
- Run the three-panel visualization cell first. "Look at the middle panel — eight weeks zoomed in. You can see the Monday spike, the Friday spike, the weekend drop. This is the pattern AutoARIMA needs to capture."
- On the ACF/PACF chart: "The spike at lag 7 is the weekly seasonality signature. The ACF at lag 1 tells us there is also AR persistence — today's volume is correlated with yesterday's. Both are relevant for ARIMA order selection."
- ADF test: slow down here. "The null hypothesis is that the series HAS a unit root — is non-stationary. A p-value below 0.05 means we reject the null, which means the series is stationary. This confuses practitioners constantly. Low p-value = stationary."

**Interaction cue (ADF result):** "If the test says the series is stationary, what does that mean for the `d` parameter in ARIMA?" Expected answer: `d=0` if stationary, `d=1` if we needed to difference.

**Expected output:** The ADF cell should print `p-value < 0.05` for the original series (the synthetic data has a mild trend but not a strong unit root). The differenced series should confirm stationarity.

**Runtime warning:** The ACF/PACF plots using `plt.stem` can be slow on very large lag counts. The cell uses 30 lags — this should complete in under 2 seconds.

---

### Section 3 — Classical Models: AutoARIMA and ETS
**Timing:** 12–15 min | **Slides:** 7–9

**Talking points:**
- Before running the model: "AutoARIMA is searching over a grid of (p, d, q, P, D, Q) combinations and picking the order that minimizes AIC. This is the same search a skilled statistician would do manually, automated."
- While the forecast cell runs (15–30 seconds): narrate the output. "It will produce a point forecast and 80% prediction intervals. The interval width tells you about the model's uncertainty — wider intervals mean harder-to-predict periods."
- After the forecast plot appears: "Look at the weekend dips in the forecast. AutoARIMA has learned the weekly pattern from the ACF at lag 7. If the weekly pattern is missing from the forecast, the seasonal period was not set correctly."
- ETS contrast: "ETS approaches the same problem differently — it applies exponential smoothing to the trend and seasonal components separately. Neither model is strictly better. ETS tends to be more stable; ARIMA tends to be more flexible. The metric table decides."

**Interaction cue (after metric table):** "If both models have MASE < 1.0 but AutoARIMA wins on MASE, is that enough to deploy AutoARIMA? What else would you check before signing off?" Expected answers: residual diagnostics, calibration of intervals, stability over time.

**Expected output:** MASE for both ARIMA and ETS should be below 1.0, meaning both beat the seasonal naive. Typical MASE values: AutoARIMA ~0.65–0.80, ETS ~0.60–0.75.

**Runtime warning:** The `StatsForecast.forecast` call runs on a single thread (`n_jobs=1`). For 730 training days, AutoARIMA + ETS should complete in 20–40 seconds. If the session has time pressure, pre-run this cell during setup.

---

### Section 4 — The Look-Ahead Bias Trap
**Timing:** 8–10 min | **Slides:** 10

**Talking points:**
- Before running the cell: "I am about to show you a pipeline that contains two bugs. Your job is to find them before I reveal the fix. Read the `build_features_FLAWED` function carefully."
- Give participants 60 seconds to read the code. Then ask: "What line is wrong and why?" The expected answers: `lag_0` is the current target; `rolling_mean_7` without `shift(1)` includes the current value.
- After running: point to the MAE comparison. "The FLAWED model has MAE that is a factor of 5–10 lower than the correct model. In a real project, this would appear as a dramatic win. The developer publishes it. It goes to production. On the first day, the MAE jumps to the correct value and the model owner has to explain why."
- Show the corrected version: "One rule fixes both bugs: `shift(1)` before any aggregation. If you cannot shift by at least 1, you are leaking the future."

**Interaction cue:** "Has anyone seen this failure in a real project? What happened when it hit production?" Take 1–2 stories.

**Expected output:** FLAWED MAE should be dramatically lower (close to 0) because the model has access to the target directly. CORRECT MAE should be in a realistic range (comparable to ARIMA).

---

### Section 5 — Feature-Based ML with LightGBM
**Timing:** 6–8 min | **Slides:** 11

**Talking points:**
- "LightGBM with lag features is the default production baseline in many banking organizations. It is not a deep learning model — it is gradient-boosted trees with carefully engineered temporal features."
- Point to the feature importance chart: "The lag-7 and lag-1 features dominate because the series has strong weekly and daily autocorrelation — exactly what the ACF plot told us in Section 2. The model learned the same structure that ARIMA captured parametrically."
- Key limitation: "LightGBM cannot extrapolate. If volumes in production exceed the maximum training value, the model will predict the training maximum — a constant. ARIMA can extrapolate along its fitted trend. For sessions with structural breaks or expanding volumes, this difference matters."

**Interaction cue:** "When would you choose LightGBM over ARIMA? Think about dataset size and the number of series." Expected answer: LightGBM for large datasets or global modeling across many series; ARIMA for single-series modeling or when interpretability is paramount.

**Expected output:** Feature importance chart shows lag_7 and lag_1 as top features. LightGBM MASE comparable to ARIMA on this dataset.

---

### Section 6 — Evaluation Metrics
**Timing:** 5–6 min | **Slides:** 12

**Talking points:**
- Walk the comparison table column by column, not row by row. "MASE is the only metric that simultaneously adjusts for scale and references a meaningful baseline. If a model has MASE > 1, it is performing worse than simply repeating last week's value — that model should not be deployed."
- MAPE failure demo: "Look at the MAPE value when the series passes near zero. It is computing `error / 0.1 = 10x` — one small true value dominates the average. This is why banking overnight volumes, insurance claim counts for rare event categories, and any other sparse series should never be evaluated with MAPE."

**Interaction cue:** "Which metric would your model risk officer accept for the governance report, and which would they most likely question?" Discussion point: MASE is rigorous but less familiar; MAPE is familiar but fragile.

**Expected output:** Full 4-model comparison table. MAPE failure: MAPE(eps=0) should be much higher than SMAPE for the near-zero series.

---

### Section 7 — Governance and SR 11-7
**Timing:** 4–5 min | **Slides:** 13

**Talking points:**
- Do not read the table aloud. Point to the column structure: requirement, implication, evidence. "This is the minimum documentation you need before submitting a classical model for validation."
- Emphasize the ongoing monitoring row: "The most common governance failure is a model that was validated at time zero and never monitored again. SR 11-7 requires ongoing monitoring. The MASE threshold and action plan in the table are not suggestions — they are contractual obligations."
- Connect to Session 06: "We will go much deeper on SR 11-7 in Session 06, covering the full materiality decision tree and champion-challenger protocols. Today we are establishing the vocabulary."

**Interaction cue:** "Which row of this SR 11-7 table would be hardest to satisfy in your current organization? Which is already in place?" Take 2 answers.

---

### Section 8 — Debrief
**Timing:** 2 min

Read the 6 takeaways at a measured pace, one at a time.
After the last takeaway, announce: "The exercises notebook is `01_exercises_participant.ipynb`. You have 8 exercises.
Exercises 1 and 2 are Basic — start there. Exercises 3–7 are Intermediate. Exercise 8 is the governance model card — that one is best done in writing, not code."

---

## Common Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| `statsforecast` import error | `ModuleNotFoundError: statsforecast` | Run `!pip install statsforecast` in a new cell; restart kernel if needed |
| AutoARIMA takes > 2 minutes | Cell still running after 2 minutes | Reduce search space: `max_p=2, max_q=2, max_P=1, max_Q=1` |
| `ETS` column not found after forecast | `KeyError: "ETS"` in `.join()` | Print `fc2.columns.tolist()` and update the rename/join logic accordingly |
| `adfuller` raises `ValueError` on differenced series | `NaN values in series` | Add `.dropna()` after `.diff()` before calling `adfuller` |
| LightGBM CORRECT MAE close to FLAWED MAE | Look-ahead bias not demonstrating clearly | Verify `shift(1)` is applied to `lag_0` in the flawed version; `lag_0 = df["volume"]` (no shift) is the bug |
| `df.index.is_month_end` attribute error | AttributeError on DatetimeIndex | Use `pd.DatetimeIndex(df.index).is_month_end` if the index was not created with `pd.date_range` |
| `plt.stem` slow or crashes | Kernel times out during ACF plot | Reduce to 20 lags: `acf_vals = acf(df["volume"], nlags=20, fft=True)` |

---

## Fallback Plan

If `statsforecast` fails to install (network outage, environment conflict):

1. Run AutoARIMA from `statsmodels.tsa.arima.model` manually: fit `ARIMA(vals, order=(1,1,1), seasonal_order=(1,0,1,7)).fit()` and use `.forecast(steps=28)`. This bypasses the auto-search but produces valid output for the session.
2. For ETS, use `statsmodels.tsa.holtwinters.ExponentialSmoothing(vals, trend="add", seasonal="add", seasonal_periods=7).fit().forecast(28)`.
3. Skip the StatsForecast-specific prediction interval columns; compute manual 80% intervals as `forecast ± 1.28 * residual_std`.

If LightGBM fails to install:

1. Replace with `sklearn.ensemble.GradientBoostingRegressor` or `sklearn.ensemble.RandomForestRegressor`. The exercise logic (feature engineering, temporal split, feature importance) transfers directly.

Do not substitute mock data or random predictions as a fallback. Narrate the expected output from the values printed in these notes instead.
