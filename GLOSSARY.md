# Black-Box Optimisation Capstone

Maximising eight unknown objective functions by submitting one query per function each week to the Capstone project portal, where every query is expensive and the internals are hidden.

## Language

**Objective function**:
One of the eight hidden functions (Function 1 to Function 8) mapping a point in [0, 1)^d to a scalar output to be maximised.
_Avoid_: Black box, model, task

**Initial data**:
The input/output pairs supplied before the first weekly submission, stored per objective function in `data/`.
_Avoid_: Training data, seed data

**Query**:
A single input point submitted to the portal for one objective function, written as six-decimal coordinates joined by hyphens (e.g. `0.123456-0.654321`).
_Avoid_: Sample, guess, trial

**Observation**:
A query paired with the output the portal returned for it.
_Avoid_: Result, data point

**Weekly submission**:
The set of eight queries, one per objective function, submitted to the portal for one week; there are 13 in total.
_Avoid_: Round, iteration, batch

**Proposal**:
The query the planner chooses for one objective function in one week, before any review.
_Avoid_: Generated pick, planner pick, portal entry

**Override**:
An agreed decision's replacement of a proposal by another query, for one objective function in one week.
_Avoid_: Replacement, manual pick

**Submission sheet**:
The single list a weekly submission is entered from: one query per objective function, the proposal unless an override replaces it, with each override marked by its decision. It lists only the queries to submit: the proposal an override replaces is not shown. It is derived from the proposals and the agreed decisions, never written by hand.
_Avoid_: Portal entries, final queries, submission list

**Final recommendation**:
The week-13 query for an objective function: the point the project stands behind as its answer, whose output is the most surely highest found, rather than one chosen to learn more.
_Avoid_: Prediction, final answer, guess

**Best observed point**:
The query whose reading is the highest so far for an objective function; one of the rules a final recommendation can follow.
_Avoid_: Best point, incumbent

**Highest-mean observed point**:
The already-queried point that the model believes is highest, which discounts a reading that was lucky noise; one of the rules a final recommendation can follow.
_Avoid_: Best observed point (when the two differ), best posterior point

**Probe**:
A query placed for what its reading will teach (where a hidden source might be, a region's level, or which of two explanations holds), not chosen to beat the best observation. A query's kind follows from why it was chosen, not from what any one model predicts there.
_Avoid_: Exploration query, scout, test point

**Replicate**:
A query identical to an earlier one, submitted again unchanged to learn whether the portal returns the same output.
_Avoid_: Repeat, re-query, confirmation

**Fresh noise**:
Variation in an objective function's output that is drawn anew for every query, so a replicate can return a different output from the original.
_Avoid_: Random noise, measurement error

**Fixed noise**:
Small-scale variation in an objective function's output that belongs to the input itself, so a replicate returns exactly the original output while nearby points can still differ unpredictably. A replicate cannot tell fixed noise from no noise; only nearby queries can.
_Avoid_: Deterministic noise, seeded noise

**Negative reading**:
An output below zero from an objective function whose model works on the size of its outputs on a log scale. It is a real value of the function, kept as a sign and a size, not noise.
_Avoid_: Underflow, noise

**Refinement**:
A query near the best observation, placed to pin down where its peak is; it need not read higher.
_Avoid_: Polish, local step, fine-tune

**Trust region**:
The box around the best reading inside which a local search may propose. Its side doubles after a new best and halves after two misses in a row, a **miss** being a reading that does not beat the best.
_Avoid_: Search box, local window

**Uncounted week**:
A week whose reading never counts as a miss for its objective function's trust region, such as F7's weeks 7 and 8.
_Avoid_: Skipped week, excluded week

**Hit**:
A query at the point a model has solved as the peak, placed to read the maximum itself.
_Avoid_: Shot, final step, exploit query

**Working ceiling**:
An upper bound assumed for one objective function's output, from its description rather than its readings, used to judge how much a query could still gain but not built into the surrogate. Only functions whose description implies a bound have one.
_Avoid_: Cap, maximum, known optimum

**Weekly report**:
Every document filed under one week: the planner report, the reflection, the submission sheet and any week notes. When they disagree, the submission sheet says what to submit, the reflection what was agreed and why, and the planner report what was proposed. Together the weekly reports log the whole project.
_Avoid_: Progress report, weekly plan

**Planner report**:
The planner's own account of one week: its proposals, the models behind them and every acquisition's candidates. It is generated and never edited; the reflection amends it.
_Avoid_: Weekly report (for this file alone), portal table

**Surprise flag**:
A reading more than 2 sd from the planner's prediction, which calls for a review of that objective function before the next week is planned.
_Avoid_: Miss (a reading can be a miss without being a surprise), outlier

**Week note**:
A one-off analysis, Q&A or review filed under a week. It informs that week's decisions but decides nothing itself: an override it suggests counts only once it is an agreed decision.
_Avoid_: Memo, option note

**NN cross-check**:
A second opinion on the proposal, from a neural-network ensemble fitted to the same observations. It ran for F5 in weeks 5 and 6 and runs for no function now; F7 left it in week 7 with its far probe. A gap of more than 2 GP sd raises a warning that prompts a review; it never changes the query by itself.
_Avoid_: NN planner, NN override

**Shadow fit**:
A second model fitted to one objective function's observations each week and scored against each new reading, which never decides a query. It exists to record whether a different view of the function would have predicted better.
_Avoid_: Second opinion, backup model, rival model

**Rival model**:
A second model scored against each new reading in the same way as a shadow fit, which takes over planning for its objective function whenever it has predicted the readings better than the planner's model, and hands planning back if it falls behind.
_Avoid_: Shadow fit, challenger, alternative surrogate

**Running score**:
Each rival model's total log predictive density on the readings it has predicted. The leader plans the next week, and a tie goes to the plain model.
_Avoid_: Fit score, leaderboard

**View**:
One of F4's four models of its peak, whose predictions are mixed by how well each has predicted the readings.
_Avoid_: Hypothesis, scenario

**Learned hyperparameter**:
A setting of a model that is re-fitted from an objective function's observations every week, such as a GP's lengthscales, noise level or mean.
_Avoid_: Bare "hyperparameter" (F7's and F8's inputs are themselves ML hyperparameters), tuned parameter

**Model card**:
The project's deliverable describing the method, its data, evaluation and known limitations under the course's headings; it is final once the final submission is read.
_Avoid_: Card draft, model report

**Model card draft**:
The git-tracked working file, in the DeepMind layout, that collected model-card entries per function from week 7; it is not a deliverable.
_Avoid_: Model card (for the working file), staging notes

**Data sheet**:
The deliverable describing the data set: what it contains, how it was gathered, and its limits.
_Avoid_: Data card, data README

**Hand-written note**:
A write-up in the participant's own words that condenses one or more reports within the coursework's word limit.
_Avoid_: Personal report, personal-voice file, summary

**Working repository**:
The repository where the weekly work is done and recorded; it is the only source of truth for every file the showcase repository holds.
_Avoid_: Source repo, private repo, original

**Showcase repository**:
The public repository that presents the project to graders and other readers; it only receives files published from the working repository.
_Avoid_: Mirror, copy, presentation repo, new repo

**Publish**:
To move a chosen set of files from the working repository to the showcase repository, one way only.
_Avoid_: Copy, mirror, sync, push (for this step)

**Hand-set setting**:
A setting of a model or of the planner that is chosen by a decision rather than fitted from the observations, such as a noise floor, kernel family, prior, output transform, trust-region constant or threshold. It changes only by a recorded decision.
_Avoid_: Bare "hyperparameter", config, knob

**Trigger**:
A rule, written down before the reading that fires it, that changes a hand-set setting; after week 7 it is the only way one changes. Rules that only move a query, such as the trust region's halving or a rival model taking over, are not triggers.
_Avoid_: Pre-registered rule (as a separate term), condition

**Reflection**:
The part of a weekly report that explains the reasoning behind that week's queries and decisions, as distinct from the figures the planner generates.
_Avoid_: Summary, commentary

**Unagreed reading**:
An observation whose query differs from the week's submission sheet. It is valid data and is scored as an out-of-sample test, but it answers no planned test.
_Avoid_: Accidental query, unplanned reading

**Lost week**:
Week 7, when the planner's proposals were submitted instead of the agreed queries, so every reading that week was an unagreed reading and the schedules for weeks 8–13 were re-timed.
_Avoid_: Bad week, wasted week

**Repeat check**:
The test of whether a replicate's reading matches the earlier reading at the same query, within the function's stated tolerance. It has three outcomes: repeated, differed, or no replicate (that week's query was not at the point). The outcome chooses the function's final recommendation rule; "no replicate" chooses its stated fallback.
_Avoid_: Noise test, replicate test