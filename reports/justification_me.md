## Technical justification
My main approach is Gaussian-process Bayesian optimisation, and I match how boldly I search each function to how far I can trust its model. Each function starts with few observations and gets one query a week, so I need a model that works with little data and says how uncertain it is, which guides where to explore (Rasmussen & Williams, 2006). A GP does both, but an SVM gives no uncertainty, and a neural network trained on so few points gives one that cannot be trusted. I measure trust with LOO Spearman (refitting the model without each point and checking how well it ranks the missing one), which sets my stance:
- Exploit  
  Where the model is nearly perfect, as in F4 and F8.
- Balance  
  Where the model is moderately reliable, as in F5 and F6.
- Search locally  
  Where a standout best point meets a weak model, as in F7.
- Purpose-built model  
  Where a generic GP fails, as in F1, where I used the physics of sources fading with distance on a log scale.
- Confirm, then explore  
  Where noise hides the signal, as in F2.

The results so far support the choice: all 8 queries in week 1 beat the previous best, the z-scores show the model's uncertainty is honest, and in week 6 every neural network and CNN I tested predicted worse than the GP.

## Papers that guide my design
I built on established methods rather than inventing my own rules:
- LogEI (Ament et al., 2023)  
  Plain expected improvement (Jones et al., 1998) goes flat far from the best point, so the search gets stuck, but the log version fixes this, which is why I use LogNEI.
- TuRBO (Eriksson et al., 2019)  
  A trust region, a small input space around the current best observation that grows after a new best and shrinks after misses. Mine grows faster than the paper's default, as I only have 13 queries.
- GP-UCB (Srinivas et al., 2010)  
  An optimistic pick that I use for F7's wide probes.
- Knowledge gradient (Frazier et al., 2008)  
  The point I query to learn need not be the point I recommend, so week 13 uses a cautious pick that is both good and well understood.
- Dimension-scaled priors (Hvarfner et al., 2024)  
  They let a plain GP work well with many inputs, so F7 and F8 need no special method.

These papers give me tested rules for narrowing the search, not ad hoc ones.

## Libraries
My approach is built on BoTorch (Balandat et al., 2020), which sits on GPyTorch (Gardner et al., 2018) and PyTorch:
- BoTorch  
  It provides LogNEI, a fitted noise level and an acquisition optimiser, which scikit-learn's GP lacks, and Optuna is built for hundreds of evaluations.
- PyTorch  
  It already comes with BoTorch, so my neural network checks need no second framework such as TensorFlow.
- SciPy and scikit-learn  
  A least-squares fit for F1's source model, and cross-validation.
- uv  
  A locked environment, so anyone can rerun any week exactly.

## Documenting my reasoning
I keep every decision traceable in the repository:
- README, justification and references pages  
  An overview, a weekly summary, and why I chose this method.
- Strategy document  
  The plan for each function, kept in step with the code.
- Weekly reports  
  The planner's proposals, my reflection checked against the week's fact sheet, and the sheet showing what I actually submitted.
- Model archive  
  Every fitted model is saved, so any week can be reloaded and inspected.

I still plan to add decision records for my biggest method choices. Logging every decision this way lets peers and employers trace each query back to its evidence.

## Next sources
I may refine my strategy with:
- SAASBO (Eriksson & Jankowiak, 2021)  
  It could show which few inputs matter for F7 and F8.
- Mixed-input methods such as CoCaBO (Ru et al., 2020)  
  F8's encoded categories may be better treated as discrete choices.
- Input warping (Snoek et al., 2014)  
  It could explain F5's peak at the boundary.
- Noise-aware GPs  
  They may model F2's noise better.
- Benchmarks and other tools  
  The NeurIPS black-box optimisation challenge (Turner et al., 2021) and its winner HEBO (Cowen-Rivers et al., 2022), to learn what worked on small-budget tuning, and other tools rerun on my archived observations for comparison.
