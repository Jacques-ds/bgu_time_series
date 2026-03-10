# Presenter Notes — Session 06: Strategy, Tradeoffs and Architecture
**Time:** 15:30–16:30 | **Duration:** 60 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the demo notebook and the slide deck during the session.

This session is more discussion-heavy than Sessions 3–5. Code cells anchor the conversation,
but the primary learning happens in the strategic discussions that follow each section.
Resist the urge to rush past discussion to complete more code. The SR 11-7 section in
particular reliably generates 10–15 minutes of substantive participant debate — this is
by design, and is the highest-value part of the session.

---

## Pre-Session Checklist

Run these steps the night before or at least 30 minutes before the session starts:

- [ ] Open `06_demo_instructor.ipynb` in Colab or Jupyter
- [ ] Run cell `s06-cell-003` (pip install) — all packages are CPU-only and install quickly
- [ ] Run cells `s06-cell-003` through `s06-cell-005` (imports + data generator) — confirm `df_full.shape` is `(5790, 11)`
- [ ] Run `s06-cell-005` — confirm entity_09 shows a visible drift after day 400 in a quick plot
- [ ] Run Section 1 SHAP cells (`s06-cell-007`, `s06-cell-008`) — confirm beeswarm renders correctly
- [ ] Run Section 2 ensemble cells (`s06-cell-010`, `s06-cell-011`) — note the optimized weights; they will vary slightly with statsforecast version
- [ ] Confirm Section 4 rolling MASE plot shows a clear MASE increase after day 400 for entity_09
- [ ] Have the SR 11-7 section cells rendered (Sections 5.1–5.3) for quick reference during discussion
- [ ] Have `01_workshop_topic_map.md` open to Session 06 for cross-reference during discussion questions

---

## Section 0 — Title and Setup
**Timing:** 2 min | **Slides:** title card

**Talking points:**
- Set expectations: "This session is different. Less code, more judgment."
- "The techniques from Sessions 1–5 are tools. This session is about knowing when to use which tool,
  why governance matters before you deploy any of them, and what happens when you put a model in production."
- Acknowledge the time of day: it is after the afternoon break. The session is designed to be
  interactive to keep energy up.

**Framing remark:**
"A technically perfect model that fails SR 11-7 does not get deployed at a regulated institution.
The governance framework is a deployment gate, not a checkbox."

---

## Section 1 — The Interpretability-Performance Spectrum
**Timing:** 8 min | **Slides:** spectrum table

**Talking points:**
- Walk the table row by row. Do NOT read every cell. Focus on the columns:
  `Regulatory Risk` and `Latency` — those two columns determine most deployment decisions in practice.
- The ARIMA row: "Every institution already has ARIMA deployed somewhere. This is the governance
  baseline. Any model that asks for more governance burden must earn it with demonstrated accuracy improvement."
- The Foundation (Chronos) row: "Note `Very High` regulatory risk. This is not because the model is
  bad. It is because your validators have no established toolbox for it yet. That will change in 3–5 years."

**SHAP discussion trigger (after cell `s06-cell-008`):**
"SHAP tells you which features the model relied on. Look at the top feature. Now: can you explain
*why* that feature drives the prediction in a way that a regulator would find satisfying?"

**Interaction cue:**
"Has anyone on your team had to explain a tree model to a model risk reviewer? What did they ask
that you were not prepared for? Take 2 answers."

**Expected output:** Beeswarm plot with `lag1` or `rolling_mean_14` as the dominant feature.

**Watch for:** If the beeswarm fails to render (happens occasionally in Colab), switch to
`shap.summary_plot(shap_values.values, X_test, feature_names=FEATURE_COLS)` as an alternative.

---

## Section 2 — Ensemble Construction
**Timing:** 8 min | **Slides:** ensemble bar chart

**Talking points:**
- The AutoARIMA fitting loop is the slowest cell in this section (~60–120 seconds for 8 entities).
  Start it running and narrate while it executes.
- "AutoARIMA is running one model selection problem per entity. The nested BIC optimization is
  what takes time. In production, you would pre-compute and cache the selected ARIMA orders."
- The optimization result: "The optimizer is finding the ARIMA weight that minimizes combined MASE.
  The result is rarely exactly 0.5 — it reflects which model is actually better on this data."

**Key teaching moment (after `s06-cell-011`):**
"If the optimized weight pushes heavily toward ARIMA, that is evidence that LightGBM is not
earning its governance cost on this specific dataset. That is a valid finding — do not hide it
to make the ensemble look better."

**Interaction cue:**
"If the ensemble MASE is 0.72 and ARIMA alone is 0.82, how would you justify the ensemble's
additional complexity to a model risk reviewer who prefers simpler models?"

---

## Section 3 — Champion-Challenger A/B Test Design
**Timing:** 10 min | **Slides:** spec table

**Talking points:**
- "This section has no complicated code. The complexity is in the judgment."
- Walk the `champion_challenger_spec` dict field by field. Pause at three specific fields:
  1. `traffic_split.rationale` — "Why 30% and not 50%? Because 50% means half your portfolio
     is on an unproven model. 30% is enough for statistical power while limiting operational risk."
  2. `promotion_criteria` — "Notice every criterion is specific: a percentage, a week count,
     an absolute MASE threshold. Generic criteria like 'challenger must be better' are not
     acceptable to a model risk function."
  3. `rollback_triggers` — "This is the most important part. The rollback trigger defines what
     happens automatically, without requiring a committee meeting. It must be pre-specified."

**Discussion cue (5–7 min discussion allowed here):**

Ask the group: "Your champion-challenger test has been running for 8 weeks. The challenger
is beating the champion on 8 out of 10 entities by 15% MASE improvement. But 2 entities show
the challenger is significantly worse. Under your promotion criteria, do you promote?
What do you do about those 2 entities?"

Expected answers vary — accept any answer that mentions entity-level treatment (promote fleet
but keep champion for failing entities), not just a fleet-average decision.

**Rollback discussion cue:**
"Who has authority to trigger the rollback? Why does it matter that this is pre-specified?"

---

## Section 4 — Drift Detection
**Timing:** 8 min | **Slides:** rolling MASE chart

**Talking points:**
- "entity_09 was designed to drift starting at day 400. The question is: how quickly does
  our monitoring system detect this? That lag is the monitoring latency — the time between
  when the model degrades and when the alert fires."
- Walk the two-panel plot: top shows raw series divergence, bottom shows rolling MASE breaching
  the threshold.
- "Notice that the KS test flags the distribution shift with statistical significance — but that
  test requires you to define a reference window and a comparison window. Rolling MASE fires
  automatically as the error accumulates."

**Key distinction to emphasize:**
"KS test on inputs: detects silent failures BEFORE they cause forecast errors. Rolling MASE:
detects failures AFTER they have caused errors. In a capital-sensitive application, you want
both — input monitoring is your early warning system."

**Interaction cue:**
"What would you have to change about the monitoring design to detect the drift faster?
What is the cost of detecting faster?"

---

## Section 5 — SR 11-7 Deep Dive
**Timing:** 18 min (allow up to 25 min — this section generates the most discussion)**

**THIS IS THE PRIMARY GOVERNANCE SECTION OF THE ENTIRE WORKSHOP.**

Do not rush this section. If the prior sections ran long, compress Section 4 rather than Section 5.

### 5.1 — Validation vs Testing (3 min)

**Talking points:**
- "Testing is what the developer does. Validation is what an independent function does.
  This is not a semantic distinction — it is a structural requirement."
- "In small quantitative teams, this is frequently violated. The developer submits the model
  and also writes the validation report. SR 11-7 is explicit: that is not compliant."

**Discussion cue:**
"In your institution, who validates your models? Is the validator independent of the
development team? If not, what would it take to create that independence?"

### 5.2 — Materiality Decision Tree (8 min)

**Talking points:**
- Walk the decision tree slowly. "The first question is always: does failure cause material
  financial loss or regulatory breach? If yes, you are heading toward Tier 1."
- "The hardest cases are the ones in the middle: a model that feeds human decisions where
  humans have override authority. SR 11-7 evaluates the *actual* use, not the theoretical
  use. If humans never override, the model is effectively autonomous."

**Discussion cue (allow 5 min):**
"I will give you a scenario and I want you to classify it using the decision tree.
Scenario: A machine learning model produces daily probability-of-default estimates for
200,000 retail customers. The output is displayed on a dashboard used by relationship managers
to triage their calls — not to make automatic decisions. Dollar impact: estimated $15M per year
if the model is systematically wrong. Tier 1 or Tier 2? Justify in 2 sentences."

Expected debate: some participants will say Tier 2 (human oversight); others will say Tier 1
($15M impact, 200,000 customers, de facto guidance). There is no single correct answer —
the teaching point is that the classification requires a documented judgment, not an automatic rule.

### 5.3 — Model Inventory and Ongoing Monitoring (7 min)

**Talking points:**
- Walk the `model_inventory_entry` dict. "Every field you see here is required by SR 11-7.
  Every field that is None today becomes a compliance gap tomorrow."
- "Highlight the `challenger_model` field: 'Active — champion-challenger protocol CC-2026-CreditVol-001.'
  The challenger is documented in the inventory as part of the model's record. This is how you
  demonstrate ongoing compliance, not just initial compliance."
- The ongoing monitoring table: "Notice the difference in frequency between Tier 1 and Tier 2.
  Monthly vs quarterly for accuracy review. That is a real operational cost difference."

**Discussion cue:**
"Which row in the ongoing monitoring table would your current team find hardest to satisfy
for a Chronos deployment? Why?"

Common answers: Challenger model requirement (foundation models are hard to replicate with a
simple challenger), model inventory update obligation (teams forget to update when they change
hyperparameters), or independent validation (lack of internal resource).

---

## Section 6 — Production Architecture Patterns
**Timing:** 8 min | **Slides:** latency table

**Talking points:**
- Walk the latency table row by row. "This is the decision tree you should run before
  any infrastructure conversation. Start with the SLA. The SLA constrains the model complexity.
  The model complexity constrains the infrastructure cost."
- "Real-time credit score: 100ms p99. LightGBM is the right answer. Chronos is not — it
  is 200–2000ms. That is a hard constraint, not a preference."
- The production pipeline spec: "This is pseudo-code, not runnable code. Its purpose is
  to show the structure of a production scoring pipeline. Walk each `Step` comment and
  discuss what failure looks like in each layer."

**Key points to land:**
1. Feature store is not optional for production ML — it ensures consistency between training and scoring.
2. Model versioning must be decoupled from code deployments — rollback in 15 minutes requires this.
3. Output validation (non-negative, non-NaN, plausible range) must run before writing to downstream systems.

**Interaction cue:**
"Which step in this pipeline would be hardest to implement at your current institution?
What does your current team do instead?"

---

## Section 7 — Debrief
**Timing:** 4 min

Read the 6 takeaways one at a time. Pause after each one and ask if there are questions.
The last takeaway — "latency budget dictates architecture" — often generates a final
question from practitioners who have already committed to a real-time scoring architecture.

Announce the end of the technical content for the day. Session 07 (16:30–17:30) is
synthesis and open discussion.

---

## Common Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| AutoARIMA fitting slow | Section 2 takes >3 minutes | Reduce to 4 entities for the demo (`TRAIN_ENTITIES[:4]`); explain that production would parallelize |
| `shap.plots.beeswarm` fails in Colab | `AttributeError: 'Explanation' object` | Use `shap.summary_plot(shap_values.values, X_test, feature_names=FEATURE_COLS)` instead |
| `scipy.optimize.minimize` returns weight outside [0,1] | Ensemble MASE negative or NaN | Confirm `bounds=[(0.0, 1.0)]` and `method='L-BFGS-B'` are both specified; the `np.clip` safety net will prevent NaN |
| `statsforecast` `predict()` fails with `KeyError: 'AutoARIMA'` | Version mismatch in column name | Print `sf.predict(h=1).columns.tolist()` and update the column reference accordingly |
| `fillna(method='ffill')` deprecation warning | FutureWarning in pandas 2.x | Replace with `df.ffill()` — identical behavior |
| `entity_09` drift not visible in rolling MASE plot | All MASE values below 1.0 | Confirm `make_portfolio_data` was called with `seed=42`; the drift magnitude is randomized and can vary slightly |

---

## Fallback Plan If Sections Run Long

If you are behind schedule entering Section 5, use this priority order:

1. **Section 5 must not be compressed.** Skip or compress Sections 1–2 (show the output without
   re-running), skip Section 6 (refer participants to the notebook), but never shorten the SR 11-7 discussion.
   Governance content is the primary differentiator of this session from freely available tutorials.

2. If you must skip Section 4 (drift detection), summarize it verbally:
   "entity_09 has a deliberate drift at day 400. The KS test detects it as a significant input shift.
   The rolling MASE detects it as a performance degradation about 30–45 days after onset.
   The key lesson: always monitor both inputs and outputs."

3. Section 6 (production architecture) can be assigned as self-study with no code execution.
   Participants can read the spec and discuss in Session 07.

Do not use mock data or stub predictions as a fallback at any point. If a model fails to fit,
narrate the expected output and move on.

---

## Discussion Questions Bank

Use these if discussions stall or if you need to re-engage a quiet group:

**For champion-challenger:**
- "In your institution, how long does a champion-challenger test typically run before someone
  gets impatient and asks for early promotion? What governance mechanism prevents that?"
- "If your champion model fails completely (hardware outage, data pipeline crash) during the
  test period, what happens to the challenger percentile? Does this count as a test termination?"

**For SR 11-7:**
- "SR 11-7 requires a challenger model for Tier 1 models. For a foundation model like Chronos,
  what would you accept as a valid challenger? Does ARIMA qualify?"
- "A developer leaves the team 3 months after a model is deployed. The model inventory says
  the developer is the model owner. Under SR 11-7, what happens next? Who is responsible?"
- "Your regulator conducts a model risk examination and asks for the validation report for your
  LightGBM credit model. The report was written by the same quant who built the model.
  How do you respond?"

**For production architecture:**
- "Your nightly batch job uses lag features that are computed from yesterday's data.
  What happens on the day after a bank holiday when yesterday's data is 2 days old?
  How does your architecture handle this?"
- "The feature store goes down. Your scoring pipeline falls back to seasonal naive.
  Downstream users (liquidity managers) do not know a fallback occurred. Is this acceptable?
  What should the system do instead?"
