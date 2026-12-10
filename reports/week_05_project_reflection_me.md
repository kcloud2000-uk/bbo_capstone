## Repository structure
I organised my repository by what each part does:
- Data  
The initial data, which I never modify, and one observations file per function.
- Code  
A small Python package with fixed commands to record a result and plan the next week.
- Model archive  
The fitted models and a fact sheet for every week, so I can revisit my decisions.
- Reports and docs  
Weekly reports, reflections, one-off notes and my strategy document.

I don't use notebooks, because each week's plan is one command. When I re-ran two past weeks from a copy, every query and model setting came out the same, although I only tested this on one machine.

However, I found some gaps, so I plan these changes:
- Analysis scripts  
This is the biggest gap. The simulations behind my recent decisions were throwaway scripts, so that evidence cannot be re-run. I will keep them in an analysis folder.
- Report history  
Reports don't record which code made them, and the planning command overwrites them without asking. I will save the commit with each report and add a guard.
- Submitted queries  
The week 5 report still lists two picks I overrode, so I will keep a record of what I actually submitted.
- Tests and backup  
I have no automated tests and no remote, so the only record of the portal's responses sits on one disk. I will add both, with a private remote.
- Navigation  
The reports folder keeps growing, so I will add an index by week.

## Coding libraries and packages
My approach is built on these libraries:
- BoTorch, with GPyTorch and PyTorch  
The Gaussian process (GP) models and the acquisition functions that choose each query.
- SciPy  
F1's custom source model.
- NumPy and scikit-learn  
Data handling and cross-validation.

I think these choices suit my problem for 3 reasons:
- Little data and honest uncertainty  
A GP is cheap to fit on so few points, and it tells me how unsure it is. So far my predictions have been well calibrated.
- Control  
A trust region (a small input space around the current best observation) is just a set of limits I pass to the optimiser.
- One framework  
BoTorch already needs PyTorch, so my neural network added no new dependency, while TensorFlow would have meant a second framework.

Most of my trade-offs were between models. I rejected the neural network as the planner, because with so few points it flattens F7's isolated peak, but I kept it as a warning for F5 and F7. I never wrote down a comparison of libraries, so this is my judgement looking back: the scikit-learn GP is much lighter but would need the acquisition functions written by hand, and Ax or Optuna need less code but would hide the per-function rules that make up my strategy. The costs are a large install and a reliance on BoTorch's defaults, so the lock file is essential.

## Documentation
My README clearly describes the purpose, inputs, outputs and objectives, and my strategy document records the rationale, schedule, rules and weekly reviews.

The README needs these changes:
- Progress  
It stops at week 3, so I will add the later weeks, keeping them qualitative.
- Method  
It misses the neural network cross-check, the review flag, and the week 5 move towards queries that test an idea, such as repeating F4's best point.
- Usage  
It has no setup steps, commands or map of the repository.

The strategy document needs these changes:
- Current status  
It has no summary of where each function stands, and one table is broken.
- F4  
This is the most urgent. My plan may switch F4 to a new model from week 6, but I have not built that model yet.
- F7  
My hyperparameter review found the week 8 probe needs a different way to choose its point, but the plan has not changed.

My reflections stay current because my workflow requires them and a checker enforces them, but the README has neither, so I will add it to my weekly steps.
