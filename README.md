# BBO capstone project

BBO stands for black-box optimisation. This project maximises eight hidden functions with one query per function per week for 13 weeks. Its method draws on team write-ups from the [NeurIPS 2020 Black-Box Optimisation challenge](docs/references.md#neurips-2020-black-box-optimisation-challenge-write-ups); the eight functions themselves do not come from that challenge.

**Status:** week 11 of 13 is planned, and readings up to week 10 are recorded. The documents are updated here every week (tags `release-N-week-W`, such as `release-2-week-11`). Code, data and weekly reports are in the final release; the re-run is checked at v1.0.

The file `.publish-record.json` is bookkeeping from publishing, not part of the project: it lists the files copied from the working repository and the commit they came from.

## Deliverables

- **Model card:** [docs/model_card_course.md](docs/model_card_course.md), what the approach is for, how it performed and where it falls short.
- **Data sheet:** [docs/datasheet.md](docs/datasheet.md), where the data came from, what it holds and how it was prepared.
- **Hand-written notes:** the reflections written in my own words, listed in the reading guide below and on their own here: [justification](reports/justification_me.md) (with its [references](reports/justification_me_references.md)), [week 3 Q&A](reports/week_03_qa_me.md), [week 4 Q&A](reports/week_04_qa_me.md), `reports/week_04_hyperparameters_me.md` (published with the final release), [week 5 project reflection](reports/week_05_project_reflection_me.md), `reports/week_05_qa_me.md` (published with the final release), [week 6 Q&A](reports/week_06_qa_me.md), [week 7 hyperparameters](reports/week_07_hyperparameters_me.md), [week 8 hyperparameters](reports/week_08_hyperparameters_me.md), [week 8 Q&A](reports/week_08_qa_me.md), `reports/week_09_qa_me.md` (published with the final release), [week 10 Q&A](reports/week_10_qa_me.md), `reports/week_11_qa_me.md` (published with the final release).

## Reading guide

Start with the model card and the data sheet. [The eight functions](docs/functions.md) describes the problems, [why this approach](docs/justification.md) gives the case for the method, and [the glossary](GLOSSARY.md) defines the terms. Then read the weeks in order. Each week has a reflection, which records the results and the decisions, and a planner report or submission sheet; the reflection amends the planner report.

| Week | Read | Hand-written notes |
|---|---|---|
| 1 | `reports/week_01_reflection.md` (published with the final release), `reports/week_01.md` (published with the final release) | none |
| 2 | `reports/week_02_reflection.md` (published with the final release), `reports/week_02.md` (published with the final release) | none |
| 3 | `reports/week_03_reflection.md` (published with the final release), `reports/week_03.md` (published with the final release) | [Q&A](reports/week_03_qa_me.md) |
| 4 | `reports/week_04_reflection.md` (published with the final release), `reports/week_04.md` (published with the final release) | [Q&A](reports/week_04_qa_me.md), `reports/week_04_hyperparameters_me.md` (published with the final release) |
| 5 | `reports/week_05_reflection.md` (published with the final release), `reports/week_05.md` (published with the final release) | [project reflection](reports/week_05_project_reflection_me.md), `reports/week_05_qa_me.md` (published with the final release) |
| 6 | `reports/week_06_reflection.md` (published with the final release), `reports/week_06_submission.md` (published with the final release) | [Q&A](reports/week_06_qa_me.md) |
| 7 | `reports/week_07_reflection.md` (published with the final release), `reports/week_07_submission.md` (published with the final release) | [hyperparameters](reports/week_07_hyperparameters_me.md) |
| 8 | `reports/week_08_reflection.md` (published with the final release), `reports/week_08_submission.md` (published with the final release) | [hyperparameters](reports/week_08_hyperparameters_me.md), [Q&A](reports/week_08_qa_me.md) |
| 9 | `reports/week_09_reflection.md` (published with the final release), `reports/week_09_submission.md` (published with the final release) | `reports/week_09_qa_me.md` (published with the final release) |
| 10 | `reports/week_10_reflection.md` (published with the final release), `reports/week_10_submission.md` (published with the final release) | [Q&A](reports/week_10_qa_me.md) |
| 11 | `reports/week_11_reflection.md` (published with the final release), `reports/week_11_submission.md` (published with the final release) | `reports/week_11_qa_me.md` (published with the final release) |
| 12 | to come | to come |
| 13 | to come | to come |

The reports for each week, the code and the data are published with the final release, so some links above point to files that appear only then.

## Project overview

Eight unknown functions, with two to eight inputs each, must be maximised. Their formulas are hidden: the only way to learn about one is to submit an input and wait for the output. Each function allows one query a week for 13 weeks, starting from 10 to 40 initial samples.

This mirrors applied ML, where tuning or experimenting costs hours, money or materials per evaluation. The high-level idea is **sample-efficient optimisation**. Fit a cheap surrogate to the data, query the most promising point, then update.

For my career, it is practice at deciding under a tight budget with incomplete information: how far to trust a model, when to explore, and how to justify each choice. These skills transfer to hyperparameter search, A/B testing and any costly experiment.

## Inputs and outputs

**Input:** one query per function per week, a point in the unit hypercube. Each coordinate lies in [0, 0.999999], written to six decimals and joined by hyphens. Illustrative format only (not real queries):

```
2D: 0.123456-0.654321
4D: 0.111111-0.222222-0.333333-0.444444
```

**Output:** one real number per query, returned days later. Scales and signs differ by orders of magnitude between functions.

**Dimensions:** F1 and F2 have 2 inputs, F3 has 3, F4 and F5 have 4, F6 5, F7 6 and F8 8.

## Challenge objectives

**Maximise** every function (F3 and F6 are negated costs, so closer to zero is better), under these constraints:

- **Budget:** 13 queries per function. Weeks 1–12 are for learning; week 13 is the final recommendation.
- **Delay:** results arrive days later.
- **Unknown structure:** no gradients or formulas, only short descriptions. F2 is noisy, F1 has needle-thin peaks and F4 may have many local optima.
- **Unclear scoring:** the leaderboard may count the best output from any week, so the plan hedges: explore early, focus in weeks 7–12, and make week 13 the most confident point.

## Technical approach

*A living record; detail in `docs/strategy.md` (published with the final release). Why this method, the papers and libraries behind it, and what to read next: [docs/justification.md](docs/justification.md), with sources in [docs/references.md](docs/references.md).*

**Main principle: match boldness to how far the model can be trusted**, measured by leave-one-out Spearman (how well the model ranks each point when refitted without it).

**Methods.** Mostly **Gaussian-process Bayesian optimisation** (BoTorch), with a transform suited to each function:

- **F1:** nearly every output is zero, so a generic GP fails. A purpose-built model sums Gaussian sources fitted to **ln(y)**, so even a vanishingly small reading says how far away a source is.
- **F2:** a GP with a noise floor.
- **F3:** a GP on winsorised outputs to tame an outlier.
- **F5, F7:** a GP on log(output), as values span orders of magnitude.

Linear and quadratic regressions serve as baselines. SVMs give no uncertainty estimate, which acquisition needs, so they were not used.

**Exploration vs exploitation.** Queries maximise **LogNEI** (log noisy expected improvement), either globally or inside a **TuRBO-style trust region**. The region doubles after a new best and halves after two misses. Its sides scale with the GP lengthscales, so inputs the model finds irrelevant are explored at no cost. F7 had one wide UCB probe, in week 4. Week 13 is set per function: F7 a cautious lower confidence bound, F3 the highest-mean observed point, F1 and F4 the best observed point, F2, F5 and F6 by a repeat check on a replicate (F2 and F5 in week 8, F6 in week 11): repeated, the best observed point; differed, the highest-mean observed point; none, the best observed point for F2 and F6 and the highest-mean point for F5 (F5's week-8 replicate repeated, so its week 13 is the best reading), and F8 a further trust-region step.

**Submissions so far:** one row per week. Results and decisions are in each week's reflection; the strategy is in `docs/strategy.md` (published with the final release). Weeks 1 to 5 predate the submission sheet, so they link the planner report.

| Week | Reflection | Submission |
|---|---|---|
| 1 | `reports/week_01_reflection.md` (published with the final release) | `reports/week_01.md` (published with the final release) |
| 2 | `reports/week_02_reflection.md` (published with the final release) | `reports/week_02.md` (published with the final release) |
| 3 | `reports/week_03_reflection.md` (published with the final release) | `reports/week_03.md` (published with the final release) |
| 4 | `reports/week_04_reflection.md` (published with the final release) | `reports/week_04.md` (published with the final release) |
| 5 | `reports/week_05_reflection.md` (published with the final release) | `reports/week_05.md` (published with the final release) |
| 6 | `reports/week_06_reflection.md` (published with the final release) | `reports/week_06_submission.md` (published with the final release) |
| 7 | `reports/week_07_reflection.md` (published with the final release) | `reports/week_07_submission.md` (published with the final release) |
| 8 | `reports/week_08_reflection.md` (published with the final release) | `reports/week_08_submission.md` (published with the final release) |
| 9 | `reports/week_09_reflection.md` (published with the final release) | `reports/week_09_submission.md` (published with the final release) |
| 10 | `reports/week_10_reflection.md` (published with the final release) | `reports/week_10_submission.md` (published with the final release) |

**What makes it distinctive:** each week's fitted models and a fact sheet are archived, and every written reflection is checked number by number against that sheet, so each decision traces back to evidence.
