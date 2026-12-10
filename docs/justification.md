# Why this approach

The case for the method, as of week 10 (the evidence table keeps the weeks its sources were written in): what it rests on, which papers and libraries it uses, how the reasoning is recorded, and what to read next. `docs/strategy.md` (published with the final release) gives the per-function detail; [references.md](references.md) lists every paper cited here.

## 1. The main technical justification

**The approach:** Gaussian-process (GP) Bayesian optimisation, where how boldly each objective function is searched depends on how far its model can be trusted.

**Why it fits the problem.**
- **The data is tiny.** Each objective function starts with 10–40 observations and gets 13 queries. This is the regime Bayesian optimisation was built for. A GP is accurate with a handful of points and reports its own uncertainty, which every acquisition function needs. An SVM, a random forest without a calibrated variance, or a neural network trained on 15 points either gives no uncertainty or gives one that cannot be trusted.
- **Trust is measured, not assumed.** LOO Spearman (refit without each point, predict it, and check how well the predictions rank the real values) sets each function's stance:

  | Stance | Functions | Why |
  |---|---|---|
  | Exploit | F4, F8 (LOO 0.98, 0.99) | The model ranks unseen points almost perfectly |
  | Balance | F5, F6 | Moderately reliable models |
  | Search locally | F7 | A standout best point, but a weak global model |
  | Purpose-built model | F1 | Nearly every output is ~0, so a generic GP has no signal |
  | Confirm, then explore | F2 | Noise is comparable to the signal |

- **Outputs are transformed to suit each model.** log(y) for F5 and F7, whose outputs span orders of magnitude; winsorising for F3's outlier; a noise floor for F2. F1's source model is fitted to ln(y), so even a reading of 1e-186 says roughly how far away a source is.

**Evidence it is working.**

| Check | Finding | Source |
|---|---|---|
| Week 1 | All eight queries beat the previous best; F1's first query hit a source (1.997 against a best of 7.7e-16) | `docs/strategy.md` (published with the final release) |
| Calibration | Over 28 weekly surprise scores, z has an RMS of 1.04 (1 is ideal): the GP's uncertainty is honest | `reports/week_05_surprise_trigger_note.md` (published with the final release) |
| Learning | LOO Spearman rose for every GP function from week 1 to week 3 (F2 −0.12 → 0.60, F5 0.34 → 0.69, F6 0.71 → 0.92) | `docs/strategy.md` (published with the final release) |
| Alternative surrogates | Six surrogates for F4 (GP, Matérn GP, quadratic, quadratic + GP, NN, SVR): none predicts the held-out best | `reports/week_05_f4_options.md` (published with the final release) |
| Neural networks | On the 35 weekly readings for F2–F8 the GP's error is 0.41 output sds; every neural model's is 0.87 or more. The GP planner also wins every simulated campaign tied to the real data | `reports/week_06_cnn_surrogates.md` (published with the final release) |
| F1's source model | Finds 0.93 of the possible gain in simulation, against 0.67 for a CNN trained on simulated fields and 0.04 for blind search | `reports/week_06_cnn_surrogates.md` (published with the final release) |

**The established methods it rests on.**
- **Log Noisy Expected Improvement (LogNEI)** is the main acquisition: expected improvement that handles noise and stays numerically usable far from the best point.
- **TuRBO-style trust regions.** The search is confined to a box around the best observation. Its side doubles after a new best and halves after two misses, with TuRBO's cap of 1.6. Its sides scale with the GP lengthscales, so an input the model finds irrelevant is explored cheaply. F3's first input showed the limit: a large move of it in week 7 cost 0.0215 against an expected 0.003 (z −3.0), so that input is not shown to be irrelevant, and its lengthscale has since lengthened to 2.66 (`reports/week_09_results/F3.md`). F8's side is held fixed at 0.4 (`tr_fixed`) instead of halving. It is more aggressive than TuRBO's default, which waits for three successes before growing, because 13 queries leave no room to wait.
- **Separate roles for learning and recommending.** Weeks 1–12 choose queries to learn; the week-13 rule is set per function (`bbo/strategies.py`). F7 uses a lower confidence bound (mean − 1 sd), which prefers a point that is both good and well understood. F1 and F4 take the best observed point. F3 takes the highest-mean observed point. F2, F5 and F6 read a repeat check (the replicate in week 8 for F2 and F5, week 11 for F6): F5 takes the best reading if its replicate repeated, otherwise the highest-mean observed point; F2 takes the highest-mean observed point if its replicate differed; F6 takes the highest-mean observed point if its replicate differed, otherwise the best observed point. F8's week 13 is one more trust-region LogNEI refinement. This follows the simple-regret view: only the final pick is scored, so intermediate queries may be poor as long as they inform it.
- **Human review on fixed signals.** The planner proposes; a 2-sd surprise flag and the NN cross-check prompt a review; any override becomes a recorded decision and reaches the portal only through the generated submission sheet ([ADR-0001](adr/0001-submit-from-a-generated-submission-sheet.md)).

## 2. The papers behind the design

| Paper | Idea | How it shapes the project |
|---|---|---|
| Jones, Schonlau & Welch (1998); Mockus (1978) | Expected improvement, efficient global optimisation | The basis of the main acquisition |
| **Ament et al. (2023)** | Plain EI's values and gradients vanish far from the best; a log form fixes it | Why LogNEI replaces EI: under a confident GP like F8's, plain EI is flat almost everywhere and the optimiser stalls |
| **Eriksson et al. (2019), TuRBO** | Local trust regions that grow on success and shrink on failure | The trust region used by F3, F5 and F7 throughout, and by F4, F6 and F8 from week 7 (F8's side held at 0.4). F2 plans globally in every week |
| **Srinivas et al. (2010), GP-UCB** | Optimism under uncertainty, tuned by β | F7's wide probe in week 4 (β = 9; the week-8 probe was dropped); F7's week-13 LCB is its cautious mirror |
| Frazier, Powell & Dayanik (2008, 2009), knowledge gradient | The point queried need not be the point recommended | Why week 13 is a recommendation rule per function (F7's LCB, the highest posterior mean for F2, F3 and in part F5 and F6, the best observed point for F1 and F4) rather than one more improvement step |
| **Hvarfner, Hellsten & Nardi (2024)** | Lengthscale priors scaled with dimension make a plain GP work in high dimensions | BoTorch's default priors, used for every GP; why F7 and F8 (6D, 8D) need no special high-dimensional method |
| Rasmussen & Williams (2006) | GP regression and marginal-likelihood fitting | Fitting the noise and the per-input lengthscales |
| Schwarz (1978) | The Bayesian information criterion | Choosing the number of sources in F1's model |
| Lakshminarayanan et al. (2017) | Deep ensembles for uncertainty | The 5-network NN cross-check |
| Wilson et al. (2016) | Deep kernel learning | The `dkl` surrogate in the week-6 CNN test |
| Hennig & Schuler (2012); Wang & Jegelka (2017); Hvarfner et al. (2022) | Entropy search, max-value and joint entropy search | Reviewed as alternatives in [the acquisition-function review](Bayesian_optimization_acquisition_function.md); not adopted, since they add cost and approximation for one query a week |

The literature most strengthens the project in three places: LogEI explains why the acquisition can be trusted to search the whole box; TuRBO gives a tested rule for when to narrow the search, instead of an ad hoc one; and the simple-regret framing justifies spending early queries on questions (F4's replicate, F5's region probe) rather than on small gains.

## 3. Libraries

| Library | Role | Why it, and not an alternative |
|---|---|---|
| **BoTorch**, on **GPyTorch** and **PyTorch** | GP fitting, LogNEI, UCB, LCB, acquisition optimisation (`bbo/models.py` (published with the final release), `bbo/acquisition.py` (published with the final release)) | It ships LogNEI, a fitted noise level with a settable floor, dimension-scaled default priors and gradient-based acquisition search with random restarts. scikit-learn's GP has none of these acquisitions. scikit-optimize is no longer maintained. Ax wraps BoTorch in a service layer this one-query-a-week workflow does not need. Optuna's TPE and SMAC are built for hundreds of evaluations, not 13. |
| **PyTorch** | NN cross-check ensemble (`bbo/crosscheck.py` (published with the final release)); the week-6 CNN tests in `analysis/` | Already installed under BoTorch, so the neural experiments add no second framework. TensorFlow would have meant a parallel stack for no gain. |
| **SciPy** | `least_squares` for F1's source model, `spearmanr` for LOO scores | F1's physical model is a few parameters fitted by least squares; forcing it into a GP framework would hide it |
| **scikit-learn** | `KFold` cross-validation for the NN cross-check | Deliberately minimal. SVMs were rejected as planners because they give no uncertainty estimate. |
| **NumPy, Matplotlib** | Arrays and plots | Standard |
| **uv, pytest** | Locked environment (`uv.lock`), tests | Anyone can recreate the environment and rerun a week exactly |

## 4. How the reasoning is recorded

| Where | What it holds |
|---|---|
| [README.md](../README.md) | The overview and a week-by-week summary |
| This page and [references.md](references.md) | Why the method, with its sources |
| `docs/strategy.md` (published with the final release) | The per-function strategy, automatic rules, review checks and each week's review; kept in step with `bbo/strategies.py` (published with the final release) |
| [adr/](adr/) | Decisions about how the project runs |
| `reports/week_NN.md` | The planner report: proposals, models and every acquisition's candidates. Generated and never edited. |
| `reports/week_NN_reflection.md` | The week's decisions and reasoning, checked figure by figure against the fact sheet by `bbo.check_reflection` |
| `reports/week_NN_submission.md` | The queries agreed for submission, each override marked with its decision (the replaced proposals are in the planner report) |
| Week notes in `reports/` | One-off analyses behind a decision, such as `reports/week_05_f4_options.md` (published with the final release) or `reports/week_06_cnn_surrogates.md` (published with the final release) |
| `models/week_NN/` | Every fitted model, its hyperparameters, its predictions and the fact sheet, so any week can be reloaded and inspected as it was |

Each decision therefore traces from the submission sheet to its decision id, to the reflection that argues it, to the fact sheet and saved model that supply its figures.

**Still to add:** ADRs for the biggest method choices (GP over neural networks, LogNEI over EI, F1's source model, the per-function week-13 rules), and a chart of the best observation per function by week.

## 5. What to consult next

| Source | Question it could answer | Function |
|---|---|---|
| SAASBO (Eriksson & Jankowiak, 2021) | Which few of the inputs matter? | F7, F8 |
| CoCaBO (Ru et al., 2020); BoTorch's mixed-input GP | Should F8's encoded categories (activation, optimiser) be treated as discrete? | F8 |
| Input warping (Snoek et al., 2014) | Does a warped input scale explain F5's peak or F7's hyperparameters, which may be on a log scale? | F5, F7 |
| Heteroscedastic GPs; replication strategies | How should F2's noise be modelled, now that its week-8 replicate differed from the earlier reading (0.626 against 0.597)? | F2 |
| Knowledge gradient and max-value entropy search in BoTorch | Does a more principled week-13 rule pick differently from LCB? | All |
| The NeurIPS 2020 BBO challenge and Bayesmark (Turner et al., 2021); HEBO (Cowen-Rivers et al., 2022) | What worked best on real hyperparameter-tuning problems with small budgets? | F7, F8 |
| COCO/BBOB | How does the planner behave on known function shapes? | All |
| Ax, Optuna, SMAC3, HEBO run on the archived observations | Would other tools have proposed different queries? | All |
| Garnett, *Bayesian Optimization* (2023); Frazier, *A Tutorial on Bayesian Optimization* (2018) | Background on everything above | All |
