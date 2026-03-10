# Presenter Notes — Session 03: Deep Learning for Time Series
**Time:** 11:00–12:30 | **Duration:** 90 minutes

These notes are for the instructor only and are not included in the participant notebook.
Keep this document open alongside the demo notebook during the session.

**CRITICAL NOTE:** This session runs immediately before the lunch break (12:30–13:15).
Time management is the primary risk. If the multi-task model training (Section 6) is still
running at 12:15, move directly to the governance section and narrate Section 7 without
running it. Never skip Section 8 (governance) to buy time for code — regulatory framing is
one of the highest-value segments for this audience.

---

## Pre-Session Checklist

Run these steps the night before or at least 30 minutes before 11:00:

- [ ] Open `03_demo_instructor.ipynb` in Jupyter or Colab
- [ ] Run the pip install cell (neuralforecast, torch, statsforecast, scikit-learn)
- [ ] Run Section 0 cells (setup, data generator) — confirm `df.shape` is `(4800, 7)`
- [ ] Pre-run LSTM training cell — confirm training completes without error
- [ ] Pre-run N-HiTS training cell — confirm training completes without error
- [ ] Pre-run PatchTST training cell — confirm training completes without error
- [ ] Pre-run SharedLSTMModel training (Section 6) — 40 epochs must complete before class
- [ ] Verify that `torch.__version__` is >= 2.0 (needed for reliable LSTM behavior)
- [ ] Confirm `DEVICE` prints either `cuda` or `cpu` (not an error)
- [ ] Test that the comparison table (Section 5) renders with non-NaN values for all 3 architectures
- [ ] Increase `max_steps` to 500 for your pre-run cells to get final demo results with lower MASE;
      tell participants the classroom demo uses 200 for speed

---

## Section 0 — Title and Setup
**Timing:** 2 min | **Slides:** 1–2

**Talking points:**
- "This session sits between two poles: Session 02 (classical and probabilistic methods)
  and Session 04 (zero-shot foundation models). Today we build the layer in between —
  models you train from scratch on your own data."
- Frame the 3 architectural families clearly: recurrent (LSTM), convolutional/MLP-based
  (N-HiTS), patch-based transformer (PatchTST). All three are available in one library
  (`neuralforecast`) which avoids implementation differences confounding the comparison.
- Point out the `make_multivariate_series` generator. "This produces 6 entities with 4
  exogenous features, stress labels, and a structural break — it mimics what a credit
  risk team would actually work with."

**Expected output:** `df.shape: (4800, 7)`, stress label distribution shows ~10% positive.

---

## Section 1 — The Sequence Modelling Paradigm
**Timing:** 5 min | **Slides:** 3–4

**Talking points:**
- Walk through the encoder-decoder table. Point at "Output type" row: autoregressive vs
  direct. "Autoregressive is the right framing for language models — the next word depends
  on all previous words. For financial forecasting, direct output (MIMO) is usually better
  because it does not accumulate step-by-step errors."
- The three banking constraints (short history, non-stationarity, regulated outputs): spend
  30 seconds on each. These constraints explain why deep learning is harder to deploy in
  banking than in e-commerce forecasting.
- "LSTM in 1997 solved the vanishing gradient problem. GRU in 2014 simplified it. DeepAR
  in 2019 added the probabilistic head. That arc took 22 years. Transformers compressed a
  similar innovation arc into 2 years (2022-2024)."

**Interaction cue:** "How many of your current production models are classical vs deep
learning vs ensemble? Show of hands." Use this to calibrate the audience's baseline.

---

## Section 2 — LSTM Forecaster
**Timing:** 12 min | **Slides:** 5–6

**Talking points:**
- Walk the `LSTM(...)` instantiation slowly. Each parameter maps to a design decision:
  `input_size=56` is 8 weeks of daily data, `encoder_n_layers=2` is a 2-layer LSTM stack.
  "These are not magic numbers — they were chosen based on the seasonality structure of
  the financial panel."
- "Notice how `neuralforecast` accepts a long-format panel DataFrame with `unique_id`
  column. One `fit` call trains a global model across all 6 entities simultaneously.
  This is the key advantage over fitting one ARIMA per entity."
- Show the entity_05 forecast plot. "The LSTM captures the overall trend but may miss
  a local spike around a structural break. That's expected at 200 training steps."

**Interaction cue (during training):** While the LSTM trains, ask: "If you had 600
entities instead of 6, would you change the `input_size` or `encoder_hidden_size`? What
would guide that decision?" Take 2 answers.

**Expected output:** Mean MASE between 0.5 and 1.5 at max_steps=200.
If MASE > 2.0, the model may have failed to converge — check that `scaler_type='standard'` is set.

**Runtime warning:** LSTM training at max_steps=200 takes 30–90 seconds on CPU.
Narrate the architecture while waiting.

---

## Section 3 — Temporal Convolutional Network (N-HiTS)
**Timing:** 10 min | **Slides:** 7

**Talking points:**
- "We use N-HiTS as the CNN-family representative because `neuralforecast` does not have
  a standalone TCN module. N-HiTS achieves the same multi-scale decomposition through
  hierarchical pooling. The core idea is identical: process the signal at multiple temporal
  resolutions."
- Receptive field explanation: "Stack 1 with pooling 2 sees every other timestep.
  Stack 3 with pooling 8 sees every 8th timestep. Together, they reason about short-term
  fluctuations AND longer-term cycles in a single forward pass."
- Show the MASE comparison bar chart (Section 3 cell output). "On small datasets,
  N-HiTS frequently matches or beats LSTM. This is the key insight: depth and recurrence
  are not free — they require data. On 772 timesteps, a well-configured MLP-family model
  can be just as good."

**Interaction cue:** "For weekly credit volume data, what pool sizes would you choose?
What cycle lengths are you trying to capture?" (Expected: 7 for weekly, 28 for monthly,
90 for quarterly.)

**Runtime warning:** N-HiTS training at max_steps=200 is typically faster than LSTM
(10–40% less time on CPU). If NHITS trains noticeably slower, check that `n_blocks=[1,1,1]`
is set — the default may use larger block counts.

---

## Section 4 — PatchTST
**Timing:** 10 min | **Slides:** 8

**Talking points:**
- "PatchTST is the first architecture in this session where we can say: 'the model was
  published in 2023.' This matters because many practitioners assume transformers require
  millions of data points. PatchTST's patch tokenisation makes it viable on datasets with
  hundreds of timesteps."
- Walk the patch count calculation on a whiteboard or slide:
  `(112 - 16) / 8 + 1 = 13 patches`.
  "We reduced the attention complexity from O(112^2) = 12,544 to O(13^2) = 169.
  That is a 98.6% reduction. This is why PatchTST can match a vanilla transformer's
  quality on long series at a fraction of the compute."
- Channel-independent mode: "Each entity is processed independently. This is a feature
  for heterogeneous financial portfolios where entities have different scales and patterns.
  A channel-mixing model would try to share weights across entities — sometimes helpful,
  sometimes harmful."

**Expected output:** PatchTST MASE comparable to LSTM at max_steps=200.
At max_steps=500 it should match or beat LSTM on most entities.

**Runtime warning:** PatchTST with `input_size=112` and `d_model=64` is the slowest of
the three architectures at max_steps=200 (typically 1.5–3x LSTM training time on CPU).
Pre-run this cell before the session and display the stored output.

---

## Section 5 — Architecture Comparison
**Timing:** 8 min | **Slides:** 9

**Talking points:**
- Walk the comparison table. "The ideal model is bottom-left on the scatter chart: lowest
  MASE AND fastest inference. In practice, there is always a tradeoff."
- Point out the bar chart by entity. "Even if N-HiTS wins on average, there may be
  specific entities where LSTM performs better. A production system might use different
  architectures for different entity types — but that increases maintenance complexity."
- Banking deployment framing: "For a nightly batch scoring job over a 600-entity
  portfolio, all three architectures are fast enough. The choice becomes latency-sensitive
  only for real-time applications (intraday liquidity forecasting, fraud-adjacent applications)."

**Interaction cue:** "Given the numbers in this table, which architecture would you
champion for a credit volume forecasting deployment? Be prepared to justify your choice
to a model risk officer." Take 3 answers — highlight that the answer depends on the
latency and governance context, not just MASE.

---

## Section 6 — Multi-Task Model
**Timing:** 15 min | **Slides:** 10–11

**TIMING ALERT:** This is the most time-consuming section. If you are running behind at
12:05, skip the single-task comparison (last 20 lines of the training cell) and move
directly to the evaluation output. The architecture walkthrough is more valuable than the
single-task F1 comparison in the limited time remaining.

**Talking points:**
- Draw the architecture diagram on a whiteboard: one LSTM encoder box, two arrows coming
  out labeled "Forecast head" and "Stress head." "This is the key idea: both tasks share
  the understanding of what is happening in the series. Only the final layer differs."
- "The combined loss `MSE + 0.3 * BCE` is a design choice. The 0.3 weight says: we care
  about forecasting 3x more than classification. If you reversed the ratio, the encoder
  would specialise toward classification and forecasting would degrade."
- Show the loss curve. "Notice that the validation loss is consistently lower than the
  training loss in the first 10 epochs — this is because dropout is active during training
  but disabled at validation. The gap shrinks as the model converges."
- Point to the F1 result: "Multi-task F1 vs single-task F1. If multi-task wins, it confirms
  that forecasting regularises the encoder. If single-task wins, it means the classification
  task is orthogonal to the shared temporal dynamics — which would be unusual for this data."

**Interaction cue:** "In your portfolio, name two tasks that share the same underlying
temporal dynamics. Would those tasks benefit from a shared encoder?" Take 2 answers.

**Expected output:** F1 for multi-task model 0.4–0.7 at 40 epochs (depends on stress
label prevalence and random seed). Classification F1 improvement over single-task should
be positive but small (0.02–0.08).

---

## Section 7 — Training Discipline
**Timing:** 8 min | **Slides:** 12

**TIMING ALERT:** If you are approaching 12:20, narrate this section from the notes without
running the code. The three techniques (gradient clipping, cosine LR, early stopping) can
be explained verbally in 4 minutes using the diagrams in the slides.

**Talking points:**
- Gradient clipping: "The quarter-end spike in your credit volume data is a real event that
  produces a real large gradient. Without clipping, that one mini-batch can undo 20 epochs
  of training. Clipping at max_norm=1.0 means no single update moves the weights by more
  than 1 unit in gradient norm — a hard safety constraint."
- Cosine LR: "The analogy is a car trip. High LR at the start covers ground quickly.
  Cosine decay slows you down as you approach the destination so you don't overshoot.
  Without the decay, you oscillate around the minimum rather than settling in."
- Early stopping: "This is the single most important regularisation technique for small
  banking datasets. A 700-timestep series is not enough for a deep model to generalise
  without explicit stopping. Always monitor val_loss and stop at the minimum — not at
  a fixed number of epochs."
- Show the early stopping plot. "The moment the orange line starts rising while the blue
  line continues falling, that is overfitting beginning. The best checkpoint is at the
  orange line's minimum."

---

## Section 8 — Governance and SR 11-7
**Timing:** 8 min | **Slides:** 13

**Do not skip this section regardless of time pressure.** For this audience (senior
practitioners in banking and insurance), governance framing is high-value. Compress
Sections 5–7 if needed, never Section 8.

**Talking points:**
- Walk the table row by row but focus on 3 rows:
  1. "Conceptual soundness" — "ARIMA: you write down an equation. LSTM: you write down an
     architecture diagram and an ablation study. Both are valid. Neither is easier to defend."
  2. "Ongoing monitoring" — "This is the one practitioners most often underestimate.
     MASE can look fine on quarterly reviews while the model silently degrades week by week
     between reviews. Daily MASE monitoring is the right answer."
  3. "Validation independence" — "Your model risk team needs a validator with DL expertise.
     If they don't have one, they need to hire a consultant or require an external review.
     This is not optional under SR 11-7."
- Explainability obligations: "SR 11-7 does not say 'the model must be interpretable.'
  It says 'the bank must understand and document the model's limitations.' SHAP attribution
  on input features is sufficient for Pillar 1 models. The governance question is not
  'can we explain every prediction?' but 'do we know when the model will fail?'"

**Interaction cue:** "Which row in this table would your model risk officer flag as the
hardest to satisfy for an LSTM deployment at your institution?" Take 2 answers.
Point out that the answer varies by institution maturity — newer ML teams struggle most
with monitoring; established teams struggle most with validation independence.

---

## Section 9 — Debrief
**Timing:** 2 min

Read the 6 takeaways one at a time. Pause after each for 5 seconds to let participants
write notes. Ask for any final questions before announcing the lunch break.

**Closing line:** "After lunch, Session 04 picks up where architecture ends — we move to
models that were trained on a billion time series and need zero training from you. The
question then becomes not 'how do I train?' but 'how do I validate and govern a model
I did not train?'"

---

## Timing Summary

| Section | Target time | Cumulative |
|---------|-------------|------------|
| 0 Setup | 2 min | 11:02 |
| 1 Paradigm | 5 min | 11:07 |
| 2 LSTM | 12 min | 11:19 |
| 3 N-HiTS | 10 min | 11:29 |
| 4 PatchTST | 10 min | 11:39 |
| 5 Comparison | 8 min | 11:47 |
| 6 Multi-task | 15 min | 12:02 |
| 7 Training discipline | 8 min | 12:10 |
| 8 Governance | 8 min | 12:18 |
| 9 Debrief | 2 min | 12:20 |
| Buffer / Q&A | 10 min | 12:30 |

---

## Common Runtime Issues

| Issue | Symptom | Fix |
|-------|---------|-----|
| `neuralforecast` not found | `ModuleNotFoundError: neuralforecast` | Re-run the pip install cell; restart kernel |
| LSTM column name mismatch | `KeyError: 'LSTM'` in MASE computation | Print `preds.columns.tolist()` and update the column name |
| `NaN` loss after first epoch | `nan` in loss print | Reduce `learning_rate` from `1e-3` to `5e-4`; verify `scaler_type='standard'` |
| PatchTST `input_size` error | `AssertionError: input_size < patch_len` | Increase `input_size` to >= `patch_len * 4` (e.g., 112 for patch_len=16) |
| LSTM BCE `.squeeze()` error | `RuntimeError: size mismatch` | Ensure `cls_head` ends with `nn.Sigmoid()` and `.squeeze(-1)` is in `forward` |
| `n_freq_downsample` length error | `ValueError: lists must be same length` | Ensure all three N-HiTS list params have exactly `n_stacks=3` elements |
| Training too slow | Each epoch > 30s on CPU | Reduce `max_steps` to 100; or reduce `encoder_hidden_size` to 32 |
| `DataLoader` device error | `RuntimeError: expected device cpu but got cuda` | Verify `.to(DEVICE)` is called on tensors in the DataLoader setup cells |

---

## Fallback Plan If Training Is Too Slow

If any model training cell runs longer than 4 minutes:

1. Stop the cell (`Interrupt kernel`).
2. Reduce `max_steps` to 100 and re-run. The MASE will be higher but the architecture
   comparison will still be valid qualitatively.
3. For the multi-task model (Section 6), reduce `EPOCHS` from 40 to 20.
4. If Section 6 still cannot complete before 12:15, display the pre-run output from your
   preparation session (screenshot or pre-executed cell output) and narrate the results.

Do not use mock data or dummy loss values as a fallback. Narrate the expected output
from the values in these notes and the demo notebook docstrings instead.

---

## Expected Output Reference Values

At `max_steps=200` on CPU with `seed=42`:

| Architecture | Expected mean MASE range |
|-------------|--------------------------|
| LSTM | 0.60 – 1.40 |
| N-HiTS (Config B) | 0.55 – 1.30 |
| PatchTST | 0.65 – 1.50 |

Multi-task model at 40 epochs:
- Forecast validation MSE: 50 – 300 (depends on entity scale)
- Classification F1: 0.35 – 0.65
- Multi-task F1 improvement over single-task: 0.01 – 0.10

If results fall significantly outside these ranges, check:
1. `torch.manual_seed(42)` is called before model instantiation
2. `scaler_type='standard'` is set on all three neuralforecast models
3. The correct `train_df` (not `df`) is passed to `nf.fit()`
