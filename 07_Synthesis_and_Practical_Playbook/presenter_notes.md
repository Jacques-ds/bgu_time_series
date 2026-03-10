# Presenter Notes — Session 07: Synthesis and Practical Playbook
**Time:** 16:30–17:30 | **Duration:** 60 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the slides during the session.

This is the closing session of the day. Participants are tired, their laptops are warm,
and their notebooks are full. Your job is not to teach another model. Your job is to
**energize them toward execution** — to leave them with a concrete plan they will actually act on.

---

## Pre-Session Checklist

Run these steps at the start of the lunch break (not the evening before — participants need
the Chronos model from Session 04 to still be cached):

- [ ] Confirm `autogluon/chronos-2-small` is cached from Session 04: run `python -c "from chronos import Chronos2Pipeline; Chronos2Pipeline.from_pretrained('autogluon/chronos-2-small')"` — should load in < 5 seconds
- [ ] Run `07_demo_instructor.ipynb` cells 0–5 (setup + data generators) to warm up the kernel
- [ ] Verify `make_banking_volume_data` and `make_claims_panel_data` produce DataFrames without errors
- [ ] Pre-run Section 1 (select_model) to confirm the decision tree logic produces the correct WARNING for the fraud use case
- [ ] Pre-run Section 2 Tier 1 cells (ARIMA per branch) — takes ~30 seconds for 10 branches
- [ ] Check LightGBM import: `import lightgbm as lgb; print(lgb.__version__)` — should not error
- [ ] Have the cross-session synthesis table (Section 6) open in a separate browser tab for quick reference
- [ ] **Energy check:** This session runs 16:30–17:30. After 7 hours of training, energy is low. Prepare 2 direct questions to open the session that make participants feel their day's work was worth it (see Section 0 notes below)

---

## Section 0 — Framing
**Timing:** 3 min | **Slides:** 1–2

**Talking points:**
- Open with a question that references the morning: "At 09:00 this morning, you fit your first ARIMA. What would you do differently now?" Take 2-3 answers. This immediately re-energizes the room by connecting back to where they started.
- Frame the session goal without over-promising: "We are not learning a new model. We are learning when to use the ones we already have. That question — not the algorithm — is what separates a practitioner from a researcher."
- The framing paragraph from the notebook captures this: "This session is your toolbox, not your verdict." Repeat it.

**Interaction cue:** Ask for a show of hands: "Who used ARIMA before today? Who would use it differently now?" The difference in hands should be stark — use it to demonstrate that evaluation discipline (Session 02) and decision frameworks (this session) changed how they think about a model they already knew.

**Watch for:** Participants checking email or mentally checking out. Use direct eye contact and personal anecdotes from real production deployments to pull them back. The action plan in Exercise 7 is the re-engagement mechanism — mention it early: "Before we leave, you will have a written plan you will actually execute. That is the output of this session."

---

## Section 1 — Model Selection Decision Tree
**Timing:** 8 min | **Slides:** 3–5

**Talking points:**
- Walk the decision tree branches slowly. Point at each gate and name the banking/insurance example: "<500 observations — new product launch. <20ms latency — fraud scoring. Full explainability — IFRS 9 provisioning."
- The fraud use case WARNING is the pedagogically important output: "Large data volume does not override a latency constraint. The model cannot be smarter than its deployment environment." This is a common source of project failure at banks.
- The tier map: "Tier 1 is not a consolation prize. A well-calibrated ARIMA with 5-fold walk-forward CV that beats naive by 30% is a production model. The bank does not care about your architecture — it cares about liquidity."

**Expected output:** The summary table should show Claims Monitoring at Tier 1, Credit Volume at Tier 2, Fraud Classification at Tier 2 with a WARNING. If a participant sees Tier 1 for Claims and pushes back ("but we have 12 product lines, that's more data"), clarify: the decision tree uses observations per series, not total observations.

**Interaction cue:** "If your model risk officer walked in right now and asked 'why did you choose LightGBM over N-HiTS for the credit use case?', what would you say?" The answer should reference the decision tree output — explainability requirement, not complexity preference.

---

## Section 2 — Baseline Stack in Practice
**Timing:** 10 min | **Slides:** 6–8

**Talking points:**
- The MASE comparison table is the deliverable. "This table is what you show your model risk reviewer. Not your training loss curves. Not the architecture diagram. This table, with baselines, with the improvement per tier."
- When running the Tier 2 LightGBM cell: "LightGBM may only marginally improve over ARIMA on this synthetic data. That is the point — on clean, well-structured series with strong seasonality, ARIMA is hard to beat. The gain from LightGBM shows up on series with more complex lag structures."
- The 4-tier plot: "This is the chart you produce at the end of a model evaluation. Every tier visible, every forecast labeled, the truth in black. No single model wins everywhere."

**Runtime warning:** The LightGBM direct multi-step loop (10 branches x 28 horizon steps x 1 model per step = 280 fits) takes 2–4 minutes. Narrate what is happening: "Each cell is fitting 28 separate models — one per horizon day. That is the cost of the direct multi-step strategy. On 200 branches in production, you would parallelize this." Use the time to preview Section 3.

**Expected output:** Mean LightGBM MASE should be close to or slightly below ARIMA MASE. If it is significantly higher, check that the `make_lag_features` function is sorting by timestamp before constructing the feature matrix.

**Watch for:** Participants who are already familiar with LightGBM may try to add more features (day-of-week, rolling mean). Acknowledge it as a good instinct and tell them to explore in Exercise 2 — do not derail the demo.

---

## Section 3 — When NOT to Use Deep Learning
**Timing:** 7 min | **Slides:** 9

**Talking points:**
- Read the four conditions from the table slowly. "These are not suggestions. They are deployment constraints. If any one of them applies, you need a documented justification to proceed to a higher tier — not a gut feeling."
- The N-HiTS vs ARIMA comparison on 300 observations is the most visceral demonstration of the day. "ARIMA wins on tiny data. Deep learning needs data to learn from. This is not surprising — but practitioners forget it every week when a new paper comes out."
- The inference time comparison: "If N-HiTS takes 30 seconds and ARIMA takes 0.1 seconds on 300 observations, the only reason to use N-HiTS is if it also wins on accuracy. It doesn't here."

**Expected output:** ARIMA MASE < N-HiTS MASE for this 300-observation series. If N-HiTS wins (which can happen depending on the random seed), acknowledge it: "This seed produced a dataset where N-HiTS had an advantage. In practice you would evaluate across multiple seeds and multiple datasets — one win on one series is not a selection criterion."

**Interaction cue:** "Which of these four conditions affects the most projects in your team right now?" Take 2-3 answers. This surfaces real constraints that the participants will carry back to their desks.

---

## Section 4 — The Upgrade Path Roadmap
**Timing:** 7 min | **Slides:** 10

**Talking points:**
- Print the roadmap and read the success criteria column aloud. "Every success criterion must be measurable. 'Model improves' is not a gate criterion. 'LightGBM MASE < ARIMA MASE on 70% of branches for 6 consecutive weeks' is."
- The governance gate column is where most practitioners are weakest. "You can build the best model in the world. If it does not have a signed governance gate, it does not go to production. The roadmap is your project plan for getting those gates."
- Phase 4 note: "The Chronos pilot at Phase 4 requires a model card covering data provenance of the pretraining corpus. That means legal review. Budget 4–6 weeks for this step, not 4–6 days."

**Interaction cue:** "Which phase gate do you think is most likely to fail in your organization — and why?" Take 2-3 answers. This often surfaces organizational dynamics (budget, staffing, model risk capacity) that are more important than technical constraints.

---

## Section 5 — Take-Home Templates
**Timing:** 10 min | **Slides:** 11–13

**Talking points:**
- Do not read every field. Scroll through the model card quickly and stop at: `known_limitations`, `monitoring_metrics`, `sign_off_roles`. These are the three sections that practitioners most often under-fill.
- On monitoring: "The monitoring plan in this model card specifies a metric, a threshold, and an action for each monitor. That 'action' column is what makes a monitoring plan operational. Without it, you have a dashboard. With it, you have a monitoring system."
- On the champion-challenger protocol: "Note the rollback trigger column. Many practitioners design champion-challenger protocols with a promotion criterion but no rollback trigger. In a regulated institution, the rollback trigger is equally important to the promotion criterion — it defines what happens when things go wrong."
- The evaluation report template: "This is the document you email to your model risk reviewer. It has one purpose: to demonstrate that you ran a rigorous evaluation, you know where the model fails, and you have a plan for monitoring after deployment."

**Watch for:** Participants who start filling in their actual model card during this section. Encourage it — tell them Exercise 4 is specifically designed for this.

---

## Section 6 — Synthesis: Connecting All Sessions
**Timing:** 3 min | **Slides:** 14

**Talking points:**
- Point at the cross-session table. "Every use case in this room touches at least Sessions 01, 02, 04, and 06. There is no use case where governance is optional. There is no use case where you skip the baseline evaluation."
- "Session 03 (deep learning) and Session 05 (classification, reconciliation) are task-specific — you invoke them when the decision tree says you are eligible and the evaluation evidence says you need them. They are not defaults."
- "The horizontal axis is the 7 sessions you completed today. The vertical axis is your actual portfolio. When you return on Monday, you have a map."

---

## Section 7 — Debrief and Close
**Timing:** 5 min | **Slides:** 15

**Talking points:**
- Read the 6 takeaways one at a time, slowly, with a pause between each. "These are not summary bullet points. They are decisions."
- End with the upgrade path mindset: "The upgrade path is not a sprint from ARIMA to foundation models. It is a measured, evidence-driven, governance-gated progression. The bank cares about the evidence at each gate — not the model at the end of the pipeline."
- Personal closing: thank participants for the full day. "You started at 09:00 fitting ARIMA on banking data. You end at 17:30 with a decision framework, a governance toolkit, and a personal action plan. That is not a workshop output. That is a professional asset."

**Interaction cue (Exercise 7 debrief):** Ask 2-3 participants to share their `first_action_this_week`. Write the specific action on the whiteboard (if available) to make commitments visible and social. Participants who share publicly are significantly more likely to follow through.

---

## Exercise Timing Guide (60 minutes total)

| Exercise | Topic | Suggested time | Notes |
|----------|-------|---------------|-------|
| 1 | Decision tree | 10 min | Basic — most participants will finish quickly; fast debrief |
| 2 | Baseline stack | 15 min | Intermediate — LightGBM loop is slow; advise reducing to 3 branches if short on time |
| 3 | When NOT to use DL | 8 min | Basic — encourage specific justifications, not one-word answers |
| 4 | Model card | 10 min | Intermediate — hardest for participants with no governance experience; pair them |
| 5 | Upgrade roadmap | 10 min | Advanced — success criteria column requires real thought; give hints if stuck |
| 6 | Walk-forward CV | 10 min | Advanced — skip if running short; most important part is the fold structure |
| 7 | Personal action plan | 15 min | Advanced — no single correct answer; budget 5 min for group sharing at the end |

**Total guided exercise time: ~78 min.** Given the 60-minute session, advise participants to prioritize Exercises 1, 4, and 7. Exercises 2, 5, and 6 can be completed post-session. Exercise 3 is quick and should not be skipped — it is the most immediately applicable.

**Note on Exercise 7:** This exercise intentionally has no single correct answer. Do not try to debrief it with "the right answer was X." Instead, use the sharing round to surface diversity of context: one participant may work on fraud, another on claims, another on capital planning. Each action plan looks different — and that is the point.

---

## Common Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| Chronos not cached from Session 04 | `Downloading model...` takes > 2 minutes | Use `autogluon/chronos-2-small` — ~150MB; or skip Section 2 Tier 4 and narrate expected output |
| LightGBM import error | `ModuleNotFoundError: lightgbm` | Run `!pip install lightgbm` in a new cell; restart kernel |
| ARIMA convergence on claims data | `ConvergenceWarning` flood in CV loop | Expected; solution already wraps in try/except; assure participants the fallback (mean forecast) is safe |
| statsforecast not found (Section 3) | `ModuleNotFoundError: statsforecast` | Run `!pip install statsforecast`; or skip N-HiTS vs ARIMA demo and describe expected output verbally |
| DataFrame index mismatch in join | `KeyError` on MASE table merge | Ensure all per-branch results DataFrames use `set_index("id")` before joining |
| Kernel OOM during LightGBM loop | Jupyter kernel restarts | Reduce `n_branches` to 3 in `make_banking_volume_data`; the qualitative conclusion is the same |

---

## Fallback Plan If Chronos Download Fails

If Chronos is not cached and the download times out (network restriction, storage limit):

1. Skip Section 2 Tier 4 cells entirely — do not attempt to download
2. Narrate the expected output: "On this dataset, Chronos zero-shot typically achieves MASE around 0.85–1.05 — comparable to or slightly better than ARIMA, with the key advantage on cold-start branches not shown here"
3. Present the 3-tier table (Naive, ARIMA, LightGBM) as the demo output; explain Tier 4 verbally using the governance considerations from Section 5
4. Exercise 2 in the participant notebook can be completed with Tiers 1–2 only; the structure of the exercise remains valid

Do not substitute mock predictions or hardcoded MASE values as a fallback. If Chronos cannot run,
narrate the expected behavior from the Session 04 notes rather than fabricating numbers.

---

## Notes on Energy Management (End-of-Day Session)

Participants at 16:30 after a full day of technical content have limited cognitive bandwidth. Specific techniques that work:

- **Shorter code cells:** Do not run cells that take more than 90 seconds without narrating what is happening. Silence during long computations kills energy.
- **Pair work on Exercises 4 and 5:** Having participants discuss their model card and roadmap answers with a neighbor raises engagement significantly compared to individual silent work.
- **Standing up:** If the room allows, invite participants to stand and share their Exercise 7 action plan. Standing briefly increases alertness.
- **Concrete closure:** The day ends with written commitments (Exercise 7). Participants who leave with a piece of paper they wrote are more likely to act on it than those who leave with slides. Encourage them to photograph or email their action plan to themselves before logging off.
