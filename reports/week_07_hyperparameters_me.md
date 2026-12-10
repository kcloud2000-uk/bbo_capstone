### Which week 7 decisions were tuning
I count a decision as tuning only if it re-chose a hand-set setting. That covers the kernel for F2, F6 and F8 and an input transform for F7. F3's second noise view and F5's noise measurement are partly tuning, while the F1 and F4 probes are not.

### Hyperparameters I chose to tune
In week 7 my plan turns from exploring to narrowing, so I prioritised the settings that decide how the planner narrows:
- Kernel  
I switched F2, F6 and F8 to a Matérn kernel, which is rougher and follows a new region more readily after a good reading.
- Noise  
The noise decides whether a best reading is real or luck.
- Trust region  
It is a small input space around the current best observation. I fixed F8's size so it would not shrink to almost nothing, and let F2 search the whole space to reach an untested part of its ridge.
- Input transform  
For F7 I set up a second model that stretches one input, and it only takes over if it predicts the readings better.

### Strategy changes
#### Week 4
My tuning only tested choices I had already made, and it changed none of the queries.

#### Week 7
I overrode all eight proposals, and four of the overrides come straight from re-chosen settings. For the first time, I also spent queries on evidence a setting depends on: F5 repeats its best point to measure noise, and F6 and F7 probe to decide between models. However, F2 spends no query on its noise, because knowing it would change too little.

### Tuning methods and trade-offs
I used 4 methods:
- Comparing a few candidates  
I scored them with leave-one-out (predicting each point the model has not seen) and a forward record (predicting each week from the weeks before). It is cheap, but the scores often barely separate the candidates.
- Simulating the remaining weeks  
It measures the peak found, but the simulated worlds come from my own models. F8's kernel was decided this way.
- A switch rule set in advance  
F7's second model takes over only above a threshold fixed before the reading, so nothing is chosen after the fact.
- Shadow fits  
A shadow model is scored but never decides. For F8, waiting with a shadow lost much of the gain, so I adopted Matérn straight away.

I did not use grid, random or Bayesian search, because I only had a few candidates per function.

### Limitations of the current model
Tuning on so few readings showed me these limits:
- Noise  
F2's readings cap the noise from above but not from below, and one repeated query still leaves it uncertain.
- Sharp peak or noise  
At a single point they look the same, so F6 cannot rule out a sharp peak.
- Over-predictions  
F8's readings all came in below prediction, mostly because the planner picks its own favourite point.
- Too many variants tried  
F7's input transform was the best of many, so its advantage is partly luck.
- Diminishing returns  
F3 and F8 have very little left to gain.

### Applying tuning in future
With larger datasets or more complex models, I would:
- Validate forward in time when data arrive in order.
- Build each alternative into the code as a tested setting.
- Price a measurement before paying for it.
- Run challenger models beside the live one, as in production ML.
- Discount the winner when many variants are tried.

### How does this set-up prepare me to think like a professional?
- Keep rival explanations open. F6's best reading had 3 explanations, and I tested the one that would change my plan.
- Ask what a measurement would change before buying it.
- Don't carry evidence across systems. F4's repeated reading says nothing about F2's noise, just as one dataset's behaviour should not be assumed for another.
- Fix thresholds before the data arrive, otherwise the decision becomes a fit to that reading.
- Write every decision down with its evidence, so I can revisit it and explain each change in the model card.
