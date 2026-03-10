# KBC 2026 | Advanced Time Series Workshop – Complete Topic Map

**Audience:** Senior ML/AI engineers and researchers in banking and insurance
**Format:** 8.5-hour one-day workshop (7 sessions × 75–90 min + breaks)
**Governing principle:** Every session connects theory → hands-on → production judgment.

---

## Cross-Session Design Principles

| Principle | Description |
|-----------|-------------|
| Baseline-first | Every new technique is measured against the previous session's best model |
| Real-data style | All data generators mimic banking/insurance operational realities |
| Regulated-environment lens | Each section explicitly asks: *what would the model risk officer need?* |
| Incremental complexity | Sessions 1–3 build foundations; Sessions 4–7 push to SOTA and strategy |
| Three-task frame | Forecasting, Classification, Segmentation thread runs through all sessions |

---

## Session 01 | Problem Framing, Reality Check and Classical Foundations
**Time:** 09:00–10:00 | **Format:** Lecture + Lab

### Core Concepts
1. **Use-case taxonomy for banking and insurance**
   - Forecasting: demand, volumes, credit exposure, claims frequency
   - Classification: fraud flags, churn propensity, stress event labels
   - Segmentation: behavior regime detection, portfolio state transitions
   - Why the task definition precedes the model choice

2. **Temporal data characteristics**
   - Trend, seasonality, cyclicality, irregular components
   - Non-stationarity: unit roots, structural breaks, regime shifts
   - Autocorrelation, partial autocorrelation — diagnostic use
   - Missing data patterns: random, systematic, MCAR/MAR/MNAR

3. **Classical model family**
   - AR, MA, ARMA, ARIMA, SARIMA — specification and fitting
   - ETS and Holt-Winters — exponential smoothing intuition
   - SARIMAX — incorporating exogenous regressors
   - Information criteria (AIC, BIC) for order selection

4. **Regression with time features**
   - Calendar features (day-of-week, holiday, month-end effects)
   - Fourier-term seasonality encoding
   - Lagged features and look-ahead bias — the most common production failure

5. **Feature-based ML for time series**
   - XGBoost / LightGBM with lag features
   - Why tree models do not extrapolate in time
   - Direct vs recursive multi-step forecasting strategies

6. **Production failure modes**
   - Data leakage via future-aware features
   - Distribution shift: model trained on pre-COVID vs post-COVID
   - Over-fitting to seasonal artifacts
   - Evaluation on in-sample data

7. **Evaluation metrics foundation**
   - MAE, RMSE, MAPE, SMAPE, MASE — definitions and failure modes
   - When MAPE breaks (zeros, small values)
   - MASE as scale-free reference-model metric

### Hands-On Outcomes
- Fit ARIMA and ETS on a banking volume series
- Identify look-ahead bias in a prepared flawed pipeline
- Compute MASE against seasonal naïve baseline
- Stress-test stationarity assumption with ADF test

### Key Challenges
- ARIMA specification on long series with multiple seasonal cycles
- Communicating model limitations to non-technical stakeholders
- Distinguishing structural break from outlier

### Pitfalls to Highlight
- Auto-ARIMA over-fits on noisy financial data
- Differencing removes trend but can mask meaningful long-term effects
- MSE-based training does not optimize MAPE targets

---

## Session 02 | Modern Time Series Problem Formulations
**Time:** 10:00–11:00 | **Format:** Lecture + Lab

### Core Concepts
1. **Probabilistic forecasting**
   - Point forecasting vs distributional forecasting
   - Quantile regression (pinball loss)
   - Conformal prediction intervals — coverage guarantee without distributional assumptions
   - Winkler interval score

2. **Temporal cross-validation**
   - Walk-forward validation: expanding vs sliding window
   - Correct vs incorrect train/test splitting for time series
   - Multiple-origin evaluation for robust horizon assessment

3. **Global vs local models**
   - Local: one model per series (ARIMA, ETS)
   - Global: one model for all series (LightGBM panel)
   - Trade-off: data efficiency vs domain specificity

4. **Multivariate time series**
   - VAR models — when cross-series dependencies matter
   - Feature engineering from related series
   - Granger causality — caveats for financial data

5. **Hierarchical time series**
   - Summing constraints: product → category → total
   - Bottom-up vs top-down vs optimal combination
   - MinT reconciliation — overview

6. **Beyond forecasting: classification and segmentation framing**
   - Temporal binary and multiclass classification
   - Sequence labeling vs window classification
   - Change-point detection as unsupervised segmentation

7. **Business-relevant metric design**
   - How to translate a business objective into a loss function
   - Asymmetric loss (under-forecasting vs over-forecasting cost)
   - Service-level metrics: bias, coverage, sharpness

### Hands-On Outcomes
- Implement rolling cross-validation with expanding window
- Compute pinball loss and Winkler score
- Build a global LightGBM model on panel data
- Design a custom asymmetric loss for a claims volume use case

### Key Challenges
- Choosing the right evaluation horizon for operational decisions
- Avoiding information leakage in cross-validation with grouped series
- Communicating prediction intervals to business stakeholders

### Pitfalls to Highlight
- Sliding window cross-validation underestimates variance on trending series
- Averaging MAPE across series with different scales misleads
- Conformal prediction requires exchangeability — check this for financial data

---

## Session 03 | Deep Learning for Time Series
**Time:** 11:00–12:30 | **Format:** Lecture + Lab (90 min)

### Core Concepts
1. **Sequence-to-sequence framing**
   - Encoder–decoder architecture for forecasting
   - Teacher forcing vs free-running inference
   - Autoregressive vs direct output heads

2. **Recurrent architectures**
   - LSTM: gating mechanism, vanishing gradient solution
   - GRU: simplified gating, when to prefer over LSTM
   - Stacked and bidirectional variants
   - DeepAR: LSTM + probabilistic output layer

3. **Convolutional approaches**
   - 1D CNN for local pattern extraction
   - Temporal Convolutional Network (TCN): dilated causal convolutions
   - Receptive field calculation
   - WaveNet-style residual blocks

4. **Patch-based models**
   - Motivation: local temporal patches as tokens
   - PatchTST: vision-transformer applied to time patches
   - Look-back window and patch size interaction
   - Channel-independent vs channel-mixing strategies

5. **Transformer adaptations**
   - Vanilla transformer failure on long time series (quadratic attention)
   - Informer: ProbSparse attention
   - Autoformer: auto-correlation mechanism
   - iTransformer: inverted dimensions — channels as tokens

6. **MLP-based SOTA (often overlooked)**
   - N-BEATS: basis expansion, interpretable blocks
   - N-HiTS: hierarchical interpolation, multi-rate sampling
   - TimeMixer, TSMixer — token-mixing alternatives

7. **Shared representations across tasks**
   - Multi-task learning: shared encoder, task-specific heads
   - Transfer from forecasting to classification backbone
   - Self-supervised pretraining: masked autoencoding, contrastive

8. **Training discipline**
   - Dataset normalization strategies (instance, batch, reversible)
   - Gradient clipping for stability
   - Learning rate scheduling (cosine, warmup)
   - Early stopping without look-ahead

### Hands-On Outcomes
- Train LSTM and TCN on multivariate forecasting
- Implement PatchTST on same dataset, compare
- Build multi-task model: forecasting head + classification head
- Measure train-time, inference latency, accuracy tradeoffs

### Key Challenges
- Choosing look-back window — long context vs compute cost
- Overfitting on small banking datasets
- Explaining why a deep model is better than XGBoost (sometimes it isn't)

### Pitfalls to Highlight
- Transformer benefits only emerge at large scale — on small datasets, MLP often wins
- Batch normalization leaks future statistics at inference if not done carefully
- MSE training under-predicts peak demands (mean-seeking behavior)

---

## Session 04 | SOTA and Foundation-Style Models
**Time:** 13:15–14:30 | **Format:** Lecture + Lab

### Core Concepts
1. **The foundation model paradigm shift**
   - Pre-training on large corpora → zero-shot generalization
   - From task-specific to task-agnostic time series models
   - Key models: Chronos, TimesFM, MOMENT, Moirai, Lag-Llama, TinyTimeMixer

2. **Chronos (Amazon)**
   - Architecture: decoder-only transformer, quantization of values to discrete tokens
   - Pretraining data: 1B+ time series from diverse domains + synthetic augmentation
   - Zero-shot probabilistic forecasting — how it works
   - Chronos-2: improvements in coverage and multi-step quality
   - Model sizes: Tiny (8M), Mini (20M), Small (46M), Base (200M), Large (710M)

3. **TimesFM (Google DeepMind)**
   - Architecture: patched transformer (input patching, output patching)
   - Pretraining: Google's internal large-scale time series corpus
   - Key innovation: multi-resolution patching for variable frequency
   - Comparison to Chronos: point forecast vs probabilistic, architectural differences

4. **MOMENT (CMU AutonLab)**
   - Architecture: masked autoencoder over time patches (T5-style encoder)
   - Multi-task capable: forecasting, imputation, classification, anomaly detection
   - Embedding extraction for downstream tasks
   - When to prefer MOMENT over Chronos

5. **Moirai (Salesforce)**
   - Any-variate architecture — handles multivariate natively
   - Universal patching with variable patch size
   - In-context learning for time series

6. **Zero-shot vs fine-tuning vs in-context learning**
   - Zero-shot: direct application without any adaptation
   - Fine-tuning: gradient updates on domain data
   - Prompt-tuning / adapter layers: parameter-efficient adaptation
   - In-context learning: prepend few examples, no gradient update
   - Decision framework: when each is appropriate

7. **Transfer learning across tasks and domains**
   - Cold-start problem — foundation models' key advantage
   - Domain gap: finance vs weather vs retail — what transfers and what doesn't
   - Embedding reuse for classification, segmentation downstream tasks

8. **Compute, latency, and size tradeoffs**
   - Inference latency by model size on CPU vs GPU
   - Batch vs real-time deployment implications
   - Memory footprint for serving
   - Quantization options (INT8, FP16)

9. **Calibration and interval quality**
   - Not all models that produce intervals are well-calibrated
   - Reliability diagrams for probabilistic forecasts
   - Coverage vs sharpness tradeoff
   - Post-hoc recalibration methods

10. **Governance, regulatory, and audit requirements**
    - SR 11-7 compliance considerations
    - Model validation for foundation model ensembles
    - Audit trail: model version, checkpoint hash, inference seed
    - Vendor dependency risk
    - Data provenance of pretraining corpus

### Hands-On Outcomes
- Run zero-shot Chronos forecast on synthetic banking panel
- Benchmark WAPE: Naïve → ARIMA → Chronos → fine-tuned Chronos
- Extract MOMENT embeddings for classification (4-class archetype task)
- Detect regime boundaries via rolling embeddings + PELT
- Build simple ARIMA + Chronos ensemble
- Plot reliability diagram for interval calibration

### Key Challenges
- Chronos requires no covariates — context matters for covariate-heavy domains
- MOMENT's 512-token window limits very long dependencies
- Foundation models can fail on highly idiosyncratic series with data drift

### Pitfalls to Highlight
- Zero-shot ≠ production-ready; calibration check always required
- Fine-tuning on too little data can harm pretrained representations
- Interval coverage reported as aggregate can hide entity-level miscalibration
- GPL-licensed models may have IP implications for commercial use

---

## Session 05 | Classification, Segmentation, and Reconciliation
**Time:** 14:30–15:30 | **Format:** Lecture + Lab

### Core Concepts
1. **Supervised temporal classification**
   - Window-based and sequence-level classification
   - Feature extraction approaches: statistical, catch22, tsfresh
   - End-to-end deep classifiers: InceptionTime, ResNet, Rocket
   - Class imbalance handling for rare-event detection

2. **Self-supervised pretraining for classification**
   - Contrastive learning on time series
   - Masked autoencoding → fine-tuned classifier
   - Data augmentation for time series (jittering, scaling, time warping)

3. **Change-point detection as segmentation**
   - Offline: PELT, binary segmentation, dynamic programming
   - Online: CUSUM, Bayesian online change-point detection
   - Structural break tests: Chow test, Quandt Likelihood Ratio
   - Embedding-space change-point detection with pretrained models

4. **Hierarchical time series reconciliation**
   - Summing matrix and hierarchy definition
   - Base forecast → reconciled forecast pipeline
   - Bottom-Up, Top-Down (average historical proportions), Middle-Out
   - MinT: minimum trace reconciliation (shrinkage vs OLS vs WLS)
   - PERMBU: probabilistic reconciliation

5. **Cross-entity consistency constraints**
   - Portfolio-level constraints on entity forecasts
   - Non-negativity and other domain constraints
   - Soft constraints via regularization vs hard projection

6. **Evaluation for structured outputs**
   - Classification: F1-macro, balanced accuracy, ROC-AUC, calibration
   - Segmentation: Hausdorff distance to true boundaries, F1 on segment labels
   - Reconciliation: improvement over base in CRPS, coherence ratio

### Hands-On Outcomes
- Build Rocket classifier on 4-class banking archetype dataset
- Compare self-supervised MOMENT embeddings vs supervised ROCKET
- Implement PELT-based change-point detection
- Run MinT reconciliation on 3-level hierarchy
- Evaluate boundary detection accuracy with tolerance margin

### Key Challenges
- Segment label scarcity for supervised change-point models
- Reconciliation wipes out signal from well-performing leaf-level models
- Rare-event classification with 1:100+ class imbalance

### Pitfalls to Highlight
- PELT penalty selection massively affects segmentation outcome
- MinT reconciliation requires full covariance matrix — expensive for large hierarchies
- Contrastive learning for time series requires careful augmentation design

---

## Session 06 | Strategy, Tradeoffs and Architecture
**Time:** 15:30–16:30 | **Format:** Lecture + Strategic Workshop

### Core Concepts
1. **Interpretability vs performance spectrum**
   - ARIMA fully interpretable → foundation model black-box
   - SHAP for tree models, LIME for neural models
   - Attention maps as explanation (caveats: attention ≠ importance)
   - Concept-based explanations for time series

2. **Stability vs reactivity**
   - Low-learning-rate models miss genuine regime changes
   - High-learning-rate models amplify noise
   - Adaptive update strategies: Bayesian updating, sliding window refit

3. **Multi-task vs single-task model design**
   - When shared representations improve all tasks vs hurt some
   - Task conflict and gradient interference
   - Auxiliary task design (self-supervised auxiliary helps supervised primary)

4. **Ensemble strategies**
   - Simple averaging vs stacking vs Bayesian model averaging
   - Diversity requirement: why two correlated models don't help
   - Champion-challenger framework: A/B testing in production

5. **Monitoring and drift detection**
   - Input drift (covariate shift): KS test, PSI
   - Output drift (concept drift): prediction error monitoring
   - Evidential triggers for model retrain
   - Canary deployment patterns

6. **Model risk management (SR 11-7 deep dive)**
   - Validation vs testing: distinction and documentation
   - Materiality classification: tier 1 vs tier 2 models
   - Challenger model requirements
   - Model inventory and change management
   - Ongoing monitoring obligations

7. **Production architecture patterns**
   - Batch vs real-time scoring trade-offs
   - Feature store integration for temporal features
   - Model versioning and rollback
   - Latency budgets by use case (alert vs batch vs interactive)

### Hands-On Outcomes
- Design a champion-challenger A/B test spec for a credit volume model
- Map a given use case through SR 11-7 materiality decision tree
- Identify drift indicators for a given banking series
- Propose ensemble weights using out-of-time validation results

### Key Challenges
- Governance frameworks lag capability advances (foundation models)
- Interpretability requirements often conflict with optimal accuracy
- Ensemble maintenance cost compounds with number of members

### Pitfalls to Highlight
- Monitoring only output drift misses silent input failures
- Governance documentation done post-hoc is not compliant governance
- Over-engineering the ensemble defeats the interpretability benefit

---

## Session 07 | Synthesis and Practical Playbook
**Time:** 16:30–17:30 | **Format:** Synthesis + Open Discussion

### Core Concepts
1. **Model selection decision tree**
   - Data volume branches: <500, 500–5000, >5000 observations
   - Latency branches: <20ms, 20–200ms, >200ms
   - Task branches: forecasting, classification, segmentation, reconciliation
   - Regulatory branch: full explainability required vs ensemble allowed

2. **Recommended baseline stack**
   - Tier 1 (always): seasonal naïve + ARIMA
   - Tier 2 (often): LightGBM with lag features
   - Tier 3 (when data permits): N-HiTS or PatchTST
   - Tier 4 (pilot with governance): Chronos ensemble component

3. **When NOT to use deep learning**
   - <500 observations per series
   - Latency < 50ms hard requirement
   - Full regulatory explainability required
   - Data pipeline too unstable for model drift monitoring

4. **Upgrade path design**
   - Phase 1: Classical baseline + evaluation framework
   - Phase 2: Global ML model + rolling cross-validation
   - Phase 3: Deep learning trial with champion-challenger
   - Phase 4: Foundation model pilot on cold-start use cases

5. **Take-home templates**
   - Evaluation report template
   - Model card template for SR 11-7 compliance
   - Champion-challenger protocol
   - Decision checklist for new time series problem

### Hands-On Outcomes
- Complete model-selection decision tree for 3 real KBC use cases
- Fill in model card template for the Chronos pilot built in Session 04
- Draft upgrade roadmap for a legacy ARIMA stack

---

## Topic Cross-Reference Matrix

| Topic | S01 | S02 | S03 | S04 | S05 | S06 | S07 |
|-------|-----|-----|-----|-----|-----|-----|-----|
| Classical models | ●● | ● | | ● | | | ● |
| Probabilistic forecasting | | ●● | ● | ●● | | | ● |
| Deep learning architectures | | | ●● | ● | ● | | |
| Foundation models | | | | ●● | ● | ● | ● |
| Evaluation metrics | ● | ●● | ● | ● | ● | | ● |
| Temporal cross-validation | | ●● | ● | ● | | | ● |
| Classification | ● | ● | ●● | ● | ●● | | ● |
| Segmentation/Change-point | | | | ● | ●● | | ● |
| Hierarchical reconciliation | | ● | | | ●● | ● | ● |
| Governance (SR 11-7) | | | | ● | | ●● | ● |
| Ensemble methods | | | | ● | | ●● | ● |
| Production architecture | | | | ● | | ●● | ● |

**●● = primary coverage, ● = supporting coverage**
