# Datasheet: the black-box optimisation capstone data set

**What it is:** the initial inputs and outputs for eight hidden objective functions, plus one portal query and its returned output per function per week, **through week 10's readings** (weeks 1–10 recorded; the file state of 2026-12-17). Week 11's queries are planned and have no outputs yet. Structure follows Gebru et al., "Datasheets for Datasets". All counts come from a script run over the files.

## At a glance

| Item | Value |
|---|---|
| Functions | 8, with 2 to 8 inputs, all maximised |
| Instances | 255: 175 initial and 80 weekly (10 per function) |
| Input space | unit hypercube, coordinates in [0, 0.999999] |
| Files | `data/function_<n>/initial_inputs.npy`, `initial_outputs.npy`, `observations.csv` |
| Format | NumPy float64 arrays; UTF-8 CSV (`week,x1..xd,y`), described in [observations-format.md](observations-format.md) |
| Licence | none until v1.0 (all rights reserved) |
| Next update | week 11 reading, appended with `bbo.record` |

## 1. Motivation

- **Task.** Sample-efficient optimisation of expensive black-box functions: find the best peak of each function with 13 queries after 10–40 initial points ([README.md](../README.md), [functions.md](functions.md)). The data trains the project's surrogate models (Gaussian processes, and a Gaussian-source model for F1) and records what each query taught us.
- **Who and why.** Created by the capstone participant (repository owner), working with AI coding assistants. The initial data was supplied by the course. The weekly rows were produced to answer the course's weekly task and to give every decision a traceable evidence record (`docs/strategy.md` (published with the final release) § Ground rules).
- **Funding.** None. No file in the repository records funding or sponsorship; the course is the only organisation involved, and it is not named in any repository file.

## 2. Composition

**Instances.** Each instance is one input point with one output. Initial instances come from the course; each weekly instance is one query the project submitted and the output the portal returned.

| Fn | Dim | Initial rows | Weekly rows | Total | Output range, initial | Output range, weekly | Best reading (where) |
|---|---|---|---|---|---|---|---|
| F1 | 2 | 10 | 10 | 20 | −3.6e-3 to 7.7e-16 | −9.4e-22 to 1.997 | 1.997 (week 1) |
| F2 | 2 | 10 | 10 | 20 | −0.066 to 0.611 | −0.034 to 0.629 | 0.6288 (week 1) |
| F3 | 3 | 15 | 10 | 25 | −0.399 to −0.035 | −0.045 to −0.0013 | −0.00129 (week 5) |
| F4 | 4 | 30 | 10 | 40 | −32.6 to −4.03 | −0.651 to 0.692 | 0.6924 (week 1, repeated week 6) |
| F5 | 4 | 20 | 10 | 30 | 0.113 to 1089 | 196.5 to 8662 | 8662.4 (week 4, repeated week 8) |
| F6 | 5 | 20 | 10 | 30 | −2.57 to −0.714 | −0.456 to −0.149 | −0.1492 (week 4) |
| F7 | 6 | 30 | 10 | 40 | 0.0027 to 1.365 | 0.611 to 3.133 | 3.133 (week 5) |
| F8 | 8 | 40 | 10 | 50 | 5.59 to 9.60 | 9.909 to 9.972 | 9.972 (week 8) |
| **All** | | **175** | **80** | **255** | | | |

F3 and F6 are negated costs: closer to zero is better.

**Complete or a sample; representativeness.** A sample, and deliberately an unrepresentative one. The initial points spread over each box (their mean per-dimension range is 0.80 to 0.96), but weekly queries follow the planner towards each function's best:

| Fn | Median distance of weekly queries to the best point | Weekly queries within 0.1 of it | Mean per-dimension range of weekly queries |
|---|---|---|---|
| F1 | 0.40 | 2 of 10 | 0.99 (maximin exploration) |
| F2 | 0.14 | 3 of 10 | 0.65 |
| F3 | 0.08 | 6 of 10 | 0.36 |
| F4 | 0.045 (all 10 within 0.081) | 10 of 10 | 0.06 |
| F5 | 0.15 | 5 of 10 | 0.71 |
| F6 | 0.14 | 3 of 10 | 0.22 |
| F7 | 0.27 | 1 of 10 | 0.76 |
| F8 | 0.18 | 1 of 10 | 0.26 |

Distances are Euclidean in the unit box. F4's weekly queries span about 1e-5 of the box volume, F8's about 1e-6, against 0.4–0.7 for the initial points of every function. Details per function: `reports/week_10_results/README.md` (published with the final release).

**Format.** An initial instance is a row of `initial_inputs.npy` (float64, shape n × d) and the matching entry of `initial_outputs.npy` (shape n). A weekly instance is one CSV row: `week`, `x1`..`xd` (six decimals), `y` (full precision, unnormalised).

**Labels.** The label is the single real output `y`. No other target exists.

**Missing, odd or incomplete data.**
- **F1 readings that underflow.** F1 has needle-thin peaks, so most readings are vanishingly small. Of its 20 readings, 4 are non-zero but below 1e-100 in size (smallest 2.4e-243), 2 are exactly 0 (weeks 2 and 7: float64 underflow, not a failed query), and only 3 exceed 1e-3 (1.997 in week 1, 0.998 in week 6, 1.577 in week 10).
- **F1 negative readings.** 5 of 20 are negative (3 initial; weeks 8 and 9, at −1.3e-29 and −9.4e-22). The project treats them as probably real, because positive and negative sources seem to coexist, not as errors (`docs/strategy.md` (published with the final release)).
- **Unagreed queries.** Week 7: all eight queries were the planner's proposals, not the agreed overrides, recorded with `--not-as-agreed` (`reports/week_07_results/README.md` (published with the final release); the lost-week plan is in that file's discussion log, "Adapting weeks 8–13 to the lost week"). Week 5: the F4 and F5 queries were also proposals instead of overrides (`reports/week_06_accidental_queries.md` (published with the final release)). They are valid data, flagged in the records; the CSV has no notes column.
- **No lost readings.** Every submitted query returned an output; the "lost week" was a lost test plan, not missing rows.

**Relationships.** All instances of one function share one hidden function; functions are independent. Replicates exist: F4 weeks 1 and 6 and F5 weeks 4 and 8 returned identical outputs to the last digit; F2 weeks 7 and 8 differ (0.5971 and 0.6261). The initial data holds no replicates. Queries are probes of the planner's models, so a row's position depends on earlier rows.

**Splits.** None is recommended. Points are chosen adaptively one at a time, so a held-out split would be tiny and would not match the training distribution. The project scores models by the **next reading's z-score** (each week's reading against the prediction made before it existed), leave-one-out ranking (Spearman), and simulation of the remaining weeks (`docs/strategy.md` (published with the final release)).

**External resources.** The functions are hidden behind the course portal; queries go through it and only submitted queries return outputs, days later.

**Sensitive content, subpopulations, individuals.** None. The functions are synthetic, described through stories (contamination field, drug trial, warehouse placement, chemical yield, cake recipe, ML tuning). Nothing is personal, offensive or confidential, and no individual can be identified. The only grouping is the eight functions.

**Other.** Output scales differ by orders of magnitude (F1 around 1e-200 to 2; F5 up to 8,662), so figures should never be compared across functions.

## 3. Collection process

- **How.** Initial data supplied by the course (how it was generated is unknown; the model card draft notes that F8's has no repeated values and no lattice). Then one portal query per function per week, entered from the submission sheet and recorded with `bbo.record`.
- **Goal of each query.** Proposals from the Bayesian-optimisation planner (`bbo.suggest`), replaced by recorded overrides where the project decided on a test, such as a replicate or probe (`reports/week_11_reflection.md` (published with the final release), `reports/week_11_decisions/README.md` (published with the final release)).
- **Sampling strategy.** Deterministic and model-guided, not random. Weeks 1–6 explore (LogNEI, with F1 maximin), weeks 7–12 mostly search trust regions, and week 13 is a final recommendation.
- **Time frame.** Portal dates are not in the repository. The dates the readings were committed: week 1 on 2026-10-07, week 2 on 10-10, week 3 on 10-24, week 4 on 10-30, week 5 on 11-08, week 6 on 11-14, week 7 on 11-24, week 8 on 11-28. Week 9's rows were saved on 2026-12-04 and committed on 2026-12-09, and week 10's were committed on 2026-12-17.
- **Ethics.** Not applicable: no human subjects, no personal data, and no review was sought.
- **Impact on individuals.** None.
- **Process.** [ADR 0001](adr/0001-submit-from-a-generated-submission-sheet.md): queries are entered from `reports/week_NN_submission.md`, generated from the proposals plus agreed overrides. `bbo.record` refuses a query that differs from the sheet unless given `--not-as-agreed`. Weeks 1–5 had no sheet.

## 4. Preprocessing

All transforms live in model code ([`bbo/strategies.py`](../bbo/strategies.py), [`bbo/models.py`](../bbo/models.py)); no stored file is transformed. Every GP also standardises its outputs.

| Fn | Output transform | Other settings |
|---|---|---|
| F1 | Source model fitted to log of positive readings | positive-only, no GP |
| F2 | none | noise floor 0.05, Matérn kernel |
| F3 | winsorised (floor at Q1 − 1.5 IQR) | trust region |
| F4 | none | |
| F5 | log | Matérn kernel; noise held at sd 0.05 (log units) in weeks 9–12 if the week-8 replicate repeated, which it did |
| F6 | none | Matérn kernel |
| F7 | log | rival GP with a fixed log warp on x3 (ε 0.1) plans when its running score leads |
| F8 | none | Matérn kernel, no noise prior |

**Missing or negative values.** F1's model uses only positive readings and ignores zeros and negatives. Log transforms (F5, F7) require positive outputs, which those functions return. Other handling is set per function in `docs/strategy.md` (published with the final release).

**Raw data kept.** Yes. The `.npy` files are never modified; the CSV is append-only.

## 5. Uses

- **Intended.** Fitting and judging surrogates for these eight functions, choosing the next query, and reproducing the project's weekly decisions.
- **Potential.** A worked example of small-budget optimisation, and evidence on noise and model calibration.
- **Risks and biases.** Sampling bias towards exploited regions: weekly rows cluster near each best, so the data says little about regions the planner never visited, and may miss a higher peak elsewhere (F1's sources are needle-thin; the box is 2–8 dimensional with 19–49 points). Noise estimates rest on few replicates (one pair for F2, F4 and F5 each, and none for F1, F3, F6, F7 or F8).
- **Not suitable for.** Training a general-purpose surrogate; estimating global properties of a function; benchmarking other optimisers without accounting for the adaptive sampling; any claim about a real contamination, drug, warehouse, yield, recipe or ML system.
- **Guidance.** Read each function's weekly review before using its rows.

## 6. Distribution

- **Sharing.** Published in stages in a public showcase repository (`kcloud2000-uk/bbo_capstone`). Release 1 and the weekly releases after it (one per planned week from week 11) hold the documents, without the code, data and weekly reports. The data (initial `.npy` files and weekly readings), the code and the weekly reports follow at v1.0, after the week-13 deadline. Links to files not yet released are shown as plain paths marked as published with the final release.
- **Licence.** None until v1.0, so all rights are reserved for now; this is decided again at v1.0. The data was supplied by the course, and its terms on sharing are checked before v1.0.
- **Fees.** None.

## 7. Maintenance

- **Maintainer.** The capstone participant (repository owner).
- **Updates.** Weekly append with `bbo.record`; git history is the version control; each week's models are archived in `models/week_NN/` and not deleted.
- **After week 13.** Week 13's reading is the last. The data is then frozen; the datasheet will be revised once for the final counts.
- **Policies.** Initial data is never modified. Corrections are made as dated notes, not by rewriting rows. A duplicate week raises an error in `bbo.record`.

## Reflections behind this datasheet

- `reports/week_05_project_reflection.md` (published with the final release): how the repository separates data, code, archive and reports (§2, §7).
- `reports/week_06_accidental_queries.md` (published with the final release): the unagreed F4 and F5 readings and how they were scored out of sample (§2).
- `reports/week_07_results/README.md` (published with the final release): the lost week and the unagreed readings (§2, §3).
- `reports/week_07_hyperparameters.md` (published with the final release) and `reports/week_08_hyperparameters.md` (published with the final release) hyperparameter notes, with [ADR 0002](adr/0002-freeze-hand-set-settings-with-pre-registered-triggers.md): hand-set settings and transforms (§4).
- `reports/week_08_qa_section.md` (published with the final release): that every query came from code, not from the assistant (§3).
- `reports/week_09_scaling_evidence.md` (published with the final release): why small, adaptive samples cannot support fitted laws (§5).
