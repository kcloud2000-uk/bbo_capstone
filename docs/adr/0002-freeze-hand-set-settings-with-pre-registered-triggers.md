---
status: accepted
---

# Freeze hand-set settings for weeks 8–13, changing them only on pre-registered triggers

After week 7 each function's hand-set settings (noise floor, kernel family, priors, output transform, trust-region constants, thresholds; see `GLOSSARY.md`) were reviewed against a general hyperparameter-optimisation guide, and four ways of tuning them over the remaining weeks were simulated (`reports/week_07_hpo/` (published with the final release), `reports/week_07_hpo/policy.md` (published with the final release)). From week 8 the hand-set settings are **frozen**. A setting changes only when a trigger written down *before* the reading that fires it does so, and no setting is ever re-chosen by a fit score (leave-one-out, forward replay or marginal likelihood). Learned hyperparameters (lengthscales, noise, mean) are still re-fitted every week. A correctness fix to shared code, such as the acquisition optimiser's, is not a setting change and is outside this rule.

The triggers and agreed changes recorded with this decision:

- **F2, F3, F6:** frozen. F6 also carries one **pending review task**, not a trigger: when its week-7 probe is read, the reading is reviewed against the F6 review's guide (−0.17 or higher, a new best above −0.149 included, leans to a sharp peak), and the user decides then whether to re-run its shorter-lengthscale check before week 9.
  - *Note (2026-12-09):* F6's pending review task was closed in the lost week as not applicable, probe not run (`reports/week_08_decisions/F6.md`). F3's week-13 rule changed under W09-D3, from the lower confidence bound to the highest-mean observed point (F3's one setting change; `reports/week_09_decisions/F3.md`). F2's and F6's rules moved under the lost-week amendment (`reports/week_08_decisions/README.md`).
- **F5:** planned with Matérn-5/2 from week 8 (a model decision taken on simulated outcome, with RBF kept as a shadow fit). Its noise is held at sd 0.05 log units for weeks 8–12 if the week-7 replicate repeats 8662 within 0.1%.
  - *Note (2026-11-28), correction:* the lost-week amendment moved this to the week-8 replicate, holding weeks 9–12.
- **F7:** its rival-model rule as agreed in week 7; ε stays at 0.1 and is never re-chosen after a reading.
- **F8:** from week 8 the noise prior is dropped and the trust-region side is held at 0.4. Both revert to the agreed settings (prior on, side 0.2) after two weekly readings more than 2 sd *below* the prediction.
- **F1, F4:** their free rule changes (F1's 100× detection threshold, F4's view-A roughness width 0.01) are adopted as written decisions before the readings they affect.

## Considered Options

Paired simulations of weeks 8–13 on F2, F5, F6 and F8, with worlds from two kernels under repeating and noisy readings, scored on best reading, true peak found and week-13 true value (gains on the true peak against frozen settings):

- **Weekly re-selection by leave-one-out.** Rejected. On F5 it chose a Box-Cox transform every week and lost about 1,000 yield (−1,056 ± 75), and it lost on F8. F2's gain (+0.0086) came only from worlds with no noise, and F2 is the one function described as noisy. The per-function reviews had already shown that choosing settings by leave-one-out on 16–46 readings does worse than keeping them fixed.
- **Weekly re-selection by forward replay.** Rejected. Safe, but never the best option on F5, F6 or F8. It changed a setting about twice per run and later undid 9–42% of those changes, each of which the model card would have to explain.
- **One re-selection at week 10.** Rejected as the default. It is the best of the score-based policies, but gains less than the triggers where they fire.
- **Adopt every "worth a trial" change now.** Rejected where it overrides a threshold set before the evidence was run. On F6 it gains +0.003 more than the trigger, but only by shortening fitted lengthscales by hand against the review's own 0.01 bar. It is adopted for F8, where it is level or ahead in every kind of world.

## Consequences

- Every change in weeks 8–13 is decided and written down before the reading that causes it. The model card explains at most one change per function, with its trigger, and the weekly model archive (`models/week_NN/`) records which settings made each prediction.
- A two-sided exit was considered for F8 and rejected: in F5's simulation it undid a change after good surprises.
- Settings that the simulations found worth a little more (F6's ×0.7 lengthscales, a week-10 checkpoint) are given up in exchange for a record in which no setting was fitted to the readings it is judged on.

## Amendment (2026-11-24): the lost-week exception

In week 7 every function's planner proposal was submitted in place of the agreed override: eight *unagreed readings* (`reports/week_07_results/README.md` (published with the final release)). For weeks 8–13 only, three kinds of change to a function's plan are allowed, each written down before the reading it affects, in `reports/week_08_decisions/F<n>.md`:

1. **A fix**, so that a rule or script reads only a reading at its agreed point.
2. **A re-timing** of an agreed decision.
3. **A new hand-set setting**, recorded as that function's one model-card change and backed by the remaining-weeks simulation against the project's aim, never by a fit score.

Nothing else in this ADR changes: a setting is still never re-chosen by a fit score, and a trigger is still written before the reading that fires it. The exception ends with week 13.
