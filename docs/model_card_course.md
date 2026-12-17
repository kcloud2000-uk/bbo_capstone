# Model card: per-function Bayesian optimisation with frozen settings and pre-registered triggers

Status: Draft, as of week 11 of 13 (week 11 planned and its submission sheet final; readings up to week 10); course framework. The DeepMind-layout collection file is `docs/model_card_draft.md` (published with the final release); the user will choose which to keep.

The data is described in [datasheet.md](datasheet.md) and not repeated here. Figures are copied from the files linked beside them, except the marked differences in the performance table.

## 1. Overview

**Name.** Per-function Bayesian optimisation with frozen hand-set settings and pre-registered triggers. The repository's own name for the method is "Gaussian-process (GP) Bayesian optimisation, where how boldly each objective function is searched depends on how far its model can be trusted" ([justification.md](justification.md) §1). The other words come from [ADR 0002](adr/0002-freeze-hand-set-settings-with-pre-registered-triggers.md). No file gives it a short name; this title is descriptive.

**Type.** Sequential model-based optimisation of eight separate functions, one query per function per week. Each function has its own surrogate:
- Gaussian processes (F2 to F8) with the LogNEI acquisition ([Ament et al., 2023](references.md)), usually inside a trust region around the best reading (TuRBO-style, [Eriksson et al., 2019](references.md)).
- A sum-of-Gaussian-sources model fitted to ln(y), with BIC choosing the number of sources, for F1 (`bbo/models.py` (published with the final release)).
- Per-function rules: probes, replicates, overrides, and a week-13 rule (`bbo/strategies.py` (published with the final release), `docs/strategy.md` (published with the final release)).

A person reviews every weekly plan and submits from a generated sheet ([ADR 0001](adr/0001-submit-from-a-generated-submission-sheet.md)).

**Version.** The repository has no version numbers. Versions are tracked in three ways: git commits; the weekly model archive `models/week_NN/` (fitted models, settings, the fact sheet `facts.json`; never deleted); and the weekly reports and reflections. This card labels the state after week N's plan as **v0.N**, so the label is this card's own. v0.10 is the week-10 plan (`models/week_10/`), the current version; v0.9 is `models/week_09/`. v1.0 will be the state after the week-13 recommendation. A new version means new data and re-fitted learned hyperparameters. It does not mean new hand-set settings, which change only on a written trigger.

## 2. Intended use

**Suits.**
- Low-budget optimisation of expensive black-box functions, one query at a time, in [0, 1)^d with d at most 8 (here 13 queries after 10 to 40 initial points).
- Cases where a person reviews each query and the choice must be explained, on functions a GP or a few sharp sources can describe.

**Avoid.**
- Large batch budgets: nothing here is built for parallel queries.
- High dimensions: the largest function has 8 inputs.
- Safety-critical decisions with no human in the loop. The queries here are synthetic; no clinical, industrial or ML-system claim follows from them ([datasheet.md](datasheet.md) §5).
- Treating the best reading as an estimate of the global optimum. It is the best point found, not a bound.
- Moving the frozen settings to a new function without re-checking them. Each was checked against one function's readings (`reports/week_07_hpo/` (published with the final release)).

## 3. Details: the strategy across the eleven rounds

### 3.1 Phases

| Weeks | What changed | Why | Source |
|---|---|---|---|
| 1–2 | RBF GPs with LogNEI in trust regions (side 0.4, doubling on a new best); F1 on a Gaussian-source model; F2 gets a noise floor of 0.05; reflections become checked amendments | F1's outputs are near zero, so a GP has no signal (LOO Spearman −0.93); F2's LOO Spearman was −0.12 | `reports/week_01_reflection.md` (published with the final release), `reports/week_02_reflection.md` (published with the final release) |
| 3–4 | Surprise z is computed at the submitted query; F7 gets a wide UCB probe; a boundary probe is queried for F5; NN cross-check judged useful for F5 and F7 only | The saved prediction was wrong whenever a different query was submitted | `reports/week_03_reflection.md` (published with the final release), `reports/week_04_reflection.md` (published with the final release) |
| 5–6 | A weekly review flag at \|z\| above 2 (the 3-sd trigger stays); replicates and probes become overrides; the first submission sheet (ADR 0001); F1's second source found | Week 5's F4 and F5 overrides were lost: they lived only in the reflection | `reports/week_05_reflection.md` (published with the final release), `reports/week_06_reflection.md` (published with the final release) |
| 7 | Matérn-5/2 kernels for F2, F6 and F8; a hyperparameter review of all eight functions; the optimiser fault found | Settings checked offline; BoTorch under scipy 1.18 missed the acquisition maximum | `reports/week_07_hpo/` (published with the final release), `docs/model_card_draft.md` (published with the final release) §1.2 |
| 7 (lost week) | All eight week-7 queries were proposals, not the agreed overrides, and are recorded `--not-as-agreed`. Tests were re-judged by simulation and re-timed | The sheet's "replaces" column was read as the query to submit; it was removed | `reports/week_07_results/README.md` (published with the final release) |
| 8–9 | Hand-set settings frozen with triggers (ADR 0002); optimiser run one restart at a time; F5 on Matérn-5/2 with a noise hold; F8 without a noise prior at side 0.4; F7's rival x3-log GP leads and plans; F3's week-13 rule changed; F4's four-view mixture | Weekly re-selection of settings by a fit score lost in simulation; each change was written before the reading it affects | `reports/week_08_results/README.md` (published with the final release), `reports/week_09_results/README.md` (published with the final release) |
| 10 | No change: pre-registered side halvings (F3, F7) and two scheduled overrides (F1, F4); see below | No reviewed plan change | `reports/week_10_reflection.md` (published with the final release) |
| 11 | Every GP fit now continues until its likelihood stops improving (W11-D9); pre-registered side halvings (F5, F6); two scheduled overrides (F1, F4); F6's replicate | F3's week-11 fit had stopped 5.74 log units short; 1 of 80 planner fits was affected, and no submitted query | `reports/week_10_results/README.md` (published with the final release), `reports/week_11_reflection.md` (published with the final release) |

**Round 10 (read).** The eight week-9 reviews found no plan change and no trigger fired (`reports/week_10_decisions/README.md` (published with the final release)). Six queries are planner proposals: F2 global LogNEI; F3, F5, F6, F7 and F8 trust-region LogNEI. Two are scheduled overrides: F1's first refinement R1 (W10-D1; no detection at P2) and F4's four-view mixture pick (W10-D4; planner weight 0.9999). Rules that moved, all pre-registered: F3's side halves 0.8 to 0.4 and F7's 0.6 to 0.3 after two counted misses; F6's side stays 0.2; F7's x3-log GP keeps the lead (1.61 nats) and plans. The only trigger on the fact sheet is `f5-noise-held`, which fired in week 8 and holds weeks 9 to 12 (`reports/week_10_reflection.md` (published with the final release)). The readings set no new best, and every planner prediction was within 0.8 sd (z from −0.67 to +0.74). F1's R1 read 1.577, 3.5% below the source model, and F4's mixture pick read 0.535, its second-highest reading. The eight week-10 reviews found no plan change and no setting to re-tune, and one code fault: F3's model fit had stopped early (`reports/week_10_results/README.md` (published with the final release)).

**Round 11 (planned; the queries are those on `reports/week_11_submission.md` (published with the final release); no readings yet).** Six queries are planner proposals: F2 global LogNEI (an exploratory pick); F3, F5, F7 and F8 trust-region LogNEI; F6 the scheduled replicate of its best reading, which decides its week-13 rule. Two are scheduled overrides: F1's second refinement R2 (W11-D1), which fixes the source centre for the week-12 hit, and F4's four-view mixture pick (W11-D4; planner weight 0.99995). Rules that moved, all pre-registered: F5's side halves 0.4 to 0.2 and F6's 0.2 to 0.1 after two consecutive misses; F3 and F7 carry one miss each; F7's x3-log GP keeps the lead (1.694 nats). The model-fit fix (W11-D9) moved only F3's query, and simulation shows no gain or loss from it worth tuning for (`reports/week_11_reflection.md` (published with the final release)).

Why the freeze. In a paired simulation of weeks 8 to 13, re-selecting settings by leave-one-out each week lost about 1,056 yield on F5 and lost on F8, and re-selecting by forward replay changed a setting about twice per run and later undid 9 to 42 percent of its changes. The cost: settings worth a little more, such as F6's shorter lengthscales, are given up ([ADR 0002](adr/0002-freeze-hand-set-settings-with-pre-registered-triggers.md); `reports/week_07_hpo/policy.md` (published with the final release)). The submission-sheet process (ADR 0001): `bbo.submission` generates `reports/week_NN_submission.md` from the proposals plus agreed overrides; `bbo.record` refuses a query that differs from the sheet unless given `--not-as-agreed`.

### 3.2 Each function's path

- **F1 (2D).** Source model, not a GP. Week 1's fitted centre read 1.997, five times the prediction. Week 6's second source read 0.998. Weeks 8 and 9 probed ground that could hide a narrower source; both readings were negative (−1.35e-29, −9.35e-22), so there is no detection at 100 times the known field (`reports/week_09_results/F1.md` (published with the final release)). The first refinement next to the known source read 1.577 in week 10; the second follows in week 11 and the solved centre in week 12 (`reports/week_10_results/F1.md` (published with the final release)).
- **F2 (2D).** Noisy ridge. RBF over-predicted in 5 of 6 weeks, so Matérn-5/2 with a 0.05 noise floor. The week-8 replicate differed (0.626055 against 0.597095), so noise is fresh and week 13 takes the highest-mean observed point.
- **F3 (3D).** Winsorised outputs, RBF, trust region. Week 8 missed by z −2.55; the ridge is lopsided. Week 13 changed from LCB to the highest-mean observed point (W09-D3), its one setting change. Its week-11 fit had stopped early and was the reason for the model-fit fix (W11-D9).
- **F4 (4D).** A sharp peak (0.6924) with no neighbours within 0.23. The planner GP is overridden each week by a four-view mixture (the week-6 replicate repeated to every digit); readings 0.023 apart differ by 0.25. Week 10's mixture pick read 0.535, the second-highest reading; the mixture now gives the planner GP nearly all the weight.
- **F5 (4D).** Log yield. Matérn-5/2 from week 8, RBF as a shadow fit. The week-8 replicate repeated 8662.405 bit for bit, so noise is held at sd 0.05 in weeks 9 to 12. The steps away from the best in weeks 9 and 10 read lower (7362 and 7695).
- **F6 (5D).** Matérn-5/2, trust region. The planner is over-optimistic at its boldest picks (z −2.92 and −2.19 in weeks 7 and 8; mean z −0.65 over nine weeks). A week-11 replicate decides the week-13 rule.
- **F7 (6D).** Log outputs. A rival GP with a log warp on x3 (ε 0.1) planned from week 9 by a pre-registered running score; it leads by 1.694 nats after week 10. The data support a concave warp, not log in particular (`reports/week_08_results/F7_x3_log.md` (published with the final release)). Four local queries have not beaten the best.
- **F8 (8D).** Matérn-5/2, noise prior dropped and side 0.4 from week 8 (exit if two readings fall more than 2 sd below prediction; earliest week 13, since week 10's was not low). Best 9.972 in week 8. Week 13 is a refinement, not a final recommendation.

Each function's hand-set settings and safe ranges are in `docs/model_card_draft.md` (published with the final release) §2 to §9, written at week 7 and partly out of date.

## 4. Performance

**Metrics, and why.**
- **Best observed value per function.** The aim is the best peak, so this is the headline. It is a floor on the peak.
- **True peak found and the week-13 value, in simulation.** Remaining-weeks simulations judge options against the aim, because a fit score cannot rank settings queried at the same points. Worlds are GP draws fitted to the same readings, so they are only as good as those kernels.
- **Out-of-sample z of each weekly reading,** against the prediction made before it. This is the calibration check and the only held-out test, since queries are chosen one at a time.
- **F7's running score** (nats) of the two GPs, which decides which one plans.
- **Leave-one-out** (Spearman, log density) only as a diagnostic. It cannot rank settings, and it disagrees with simulated outcomes for F5 and F8.

| Fn | Initial best | Current best (week) | Improvement* | z of the week-10 reading |
|---|---|---|---|---|
| F1 | 7.7e-16 | 1.997 (1) | a source found | none (no sd): 1.577 read against 1.633 predicted |
| F2 | 0.611 | 0.6288 (1) | +0.018 | +0.32 |
| F3 | −0.035 | −0.00129 (5) | +0.034 | −0.40 |
| F4 | −4.03 | 0.6924 (1; repeated week 6) | +4.72 | +0.60 |
| F5 | 1089 | 8662.4 (4; repeated week 8) | +7,573 | +0.17 (log scale) |
| F6 | −0.714 | −0.1492 (4) | +0.565 | +0.74 |
| F7 | 1.365 | 3.133 (5) | +1.768 | −0.11 (x3-log GP) |
| F8 | 9.60 | 9.972 (8) | +0.372 | −0.67 |

*Difference of the rounded figures in [datasheet.md](datasheet.md) §2; z from `reports/week_10_results/README.md` (published with the final release) and the week-11 fact sheet. F3 and F6 are negated costs.

**What the table says.** No function set a new best in weeks 9 or 10, and no planner prediction missed by 2 sd in either week. F1, F2 and F4 have not improved since week 1. Earlier weeks were less calibrated: F3 missed at z −2.55 in week 8, and F6 missed two weeks in a row. Over the first 28 weekly scores z had an RMS of 1.04 ([justification.md](justification.md) §1).

**What cannot be measured.** The true optimum of each function is unknown, so no regret, and no "percent of optimum", can be stated. Any headroom, such as F8's 0.011 to 0.11, is a model estimate. Week 13's value is not yet read.

## 5. Assumptions and limitations

**Assumptions.**
- Smoothness and stationarity, as GP kernels describe them. F7's x3 warp is a stated departure from stationarity.
- Noise models are set per function: fresh noise for F2, repeating readings for F4 and F5, unchecked for F3, F6, F7 and F8.
- The peak lies near the observed bests. Searches stay within the basin around each best.
- The hidden functions do not change between weeks.
- Output transforms (log for F5 and F7, winsorising for F3) are appropriate.

**Constraints and failure modes.**
- **Few points.** 19 to 49 readings per function ([datasheet.md](datasheet.md) §2); leave-one-out cannot rank settings at this size.
- **Sampling bias.** Weekly queries cluster near the best. F4's span about 1e-5 of the box; F8's about 1e-6.
- **Over-optimistic planner (F6).** It over-predicts at its boldest picks and its noise estimate rose from 0.064 to 0.076.
- **F5's peak at the edge of the domain.** The best point the mean sees is the maximum in only 14 to 21 percent of nearby posterior draws. A model misfit shows in week 9: one input's fit falls steeply toward the boundary.
- **F1.** Narrow sources are checked only in part (5.68 percent of the square open at width 0.012 and 30.03 percent at 0.008 after week 9, `reports/week_09_results/F1.md` (published with the final release)). The source model is positive-only, but 5 of 19 readings are negative, the negative part being about the size of the positive field.
- **Acquisition optimiser not exactly repeatable.** The Monte-Carlo objective varies by seed, so picks on flat optima move by up to 0.0013 per input for F8 (and up to 0.006 for F2); a re-run can differ without real loss.
- **Frozen settings stay wrong if wrong.** The freeze removes re-tuning by fit score; it also removes a correction that was right. Only the written triggers can move a setting.
- **Simulation worlds** are GP draws from the same readings. F1's use Gaussian sources only. They cannot price ground the readings never covered.

## 6. Ethical considerations

**Transparency and reproducibility.** Each query is entered from a generated submission sheet, and `bbo.record` refuses a mismatch. Each decision is written with its evidence (`reports/week_NN_decisions/`). Triggers are written before the reading that fires them. Models are archived weekly. Corrections are dated notes, not rewrites: ADR 0002's F5 note is dated, the week-8 and week-9 reviews list their own record gaps as text, and the planner reports are never edited. Data rows are append-only and the initial `.npy` files are never changed. The project was built with AI coding assistants, as the datasheet states; every query came from code run by the participant, not from the assistant (`reports/week_08_qa_section.md` (published with the final release), cited in [datasheet.md](datasheet.md)).

**Risks.**
- **Over-trust.** A method that worked on these eight functions may be taken to work elsewhere. The settings are tuned to these readings and not tested on others.
- **Adaptive data as a benchmark.** The weekly rows follow the planner, so they are a poor test set for another optimiser ([datasheet.md](datasheet.md) §5).
- **Stories as claims.** The drug, warehouse, yield, recipe and ML framings are cover stories; no claim about such systems follows.

**Personal data.** None: the functions are synthetic and no individual can be identified ([datasheet.md](datasheet.md) §2). No ethics review was sought.

## 7. Reflection on the card

**How does the approach make decisions?** A planner proposes the next query for each function from a model fitted to every reading. A person reviews it and may override it; the override and its evidence are written first. How bold the plan is depends on how far each function's model can be trusted, and a remaining-weeks simulation judges options against the aim, not a fit score. Hand-set settings change only on written triggers. Week 13 takes a point the model trusts, by a per-function rule.

**Strengths.** Every query traces to a model, a setting and a reading. Calibration is checked every week out of sample. The freeze stops the project fitting its own settings to the readings it is judged on. The record shows its own errors, such as the lost week and the optimiser fault.

**Limitations.** Eight functions, small samples, no known optimum. Gains are mostly small after week 6. Simulation depends on the model class. Several settings rest on one replicate or probe.

**Would more detail help, or is the structure enough?** The structure is enough. The seven headings cover what a reader needs, and per-function detail is better kept in the linked reviews than copied into the card, where it would go stale: the DeepMind-layout file shows this, since its week-7 entries are already partly superseded. One addition would help most: a table of the pre-registered triggers with their state (not fired, fired in week N, built or not), because a reader judging whether the process was honest needs to see which settings could change and which did. That table is now spread over ADR 0002, `strategy.md` and the weekly reviews.

## Appendix: Course framework and the DeepMind layout

The course headings and the DeepMind headings used in `docs/model_card_draft.md` (published with the final release) both descend from Mitchell et al. (2019), "Model Cards for Model Reporting". That paper is not in [references.md](references.md); it is cited here from the task brief and was not checked against the paper.

| Course heading | DeepMind heading(s) in `model_card_draft.md` |
|---|---|
| 1. Overview (name, type, version) | Model Information |
| 2. Intended use (suits, avoid) | Intended Usage and Limitations: Benefit and Intended Usage, Acceptable Usage |
| 3. Details: the strategy across the eleven rounds | Model Information (techniques); Implementation and Sustainability (libraries, scripts, run times); Model Data (by link to the datasheet) |
| 4. Performance | Evaluation |
| 5. Assumptions and limitations | Intended Usage and Limitations: Known Limitations |
| 6. Ethical considerations | Ethics and Content Safety: Risks and Mitigations |
| 7. Reflection on the card | none |

**DeepMind headings with no course counterpart:** Distribution (every function's entry is "not applicable" or "to be confirmed"); Frontier Safety ("not applicable" for F2 to F8); and, as a heading, Model Data, which the course version covers by linking to the datasheet. **Course heading with no DeepMind counterpart:** Reflection on the card. The course card also folds per-function settings and safe ranges into prose, where the draft keeps them in a table under Known Limitations.
