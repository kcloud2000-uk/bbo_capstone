## Hyperparameters I chose to tune
I split the settings into 2 groups:
- Learned settings  
The GP lengthscales, mean and noise are already tuned every week by fitting the model to the data, so I left them alone.
- Hand-set settings  
The noise floor and noise prior, the kernel, the output transform, the trust-region size and the thresholds in my own rules. These are what I reviewed for each function.

I prioritised them by one question: would a sensible alternative value change a future query or the final result? The noise level and trust-region size came first, because with so few readings they decide whether the planner chases a single reading or keeps exploring. The biggest finding was not a model setting at all. The tool that searches the acquisition function was often missing its best point because of a clash between library versions, and solving each restart on its own fixed it.

## Strategy changes
### Weeks 1-6
I chose the settings once, from the function descriptions and a few leave-one-out checks, and in week 4 I swept a couple of them to test my choices.

### Week 8
From week 8 I froze the hand-set settings. A setting can only change if a trigger I wrote down before seeing the reading fires. F5 moves to a Matérn kernel, F8 drops its noise prior and uses a wider trust region with a written rule to undo it, and F1 and F4 each change one hand-set value in their own rules. The other functions stay as they are. I never spend a portal query on tuning, so every query still goes to finding the peak. The optimiser fix also showed that one of my earlier F2 queries, its worst reading, was a missed search rather than a real choice.

## Tuning methods and trade-offs
I used several methods, each with its own trade-off:
- Manual adjustment, one setting at a time  
Cheap and easy to explain, but it misses settings that only help together, as in F8.
- Grid search  
I scored each grid with leave-one-out and a replay of past weeks, but the 2 scores often disagreed, and picking the winner on so few points overfits.
- Fitting the GP to the data  
It is free, but the priors can matter more than the data, as with F8's noise.
- Random search, TPE and evolution strategies  
I tested them as ways to search the functions directly, and they lost to the GP planner.
- Hyperband  
It does not apply, because it needs a cheap partial result and the portal only returns one final number.
- Simulating the remaining weeks  
This was my main method. It judges a setting by the peak it finds rather than by how well it fits, but it is slow and partly circular, because the simulated worlds come from my own fitted models.

## Limitations as the data grows
Tuning made my model's limits clearer:
- Overfitting the choice of setting  
Re-choosing a setting by leave-one-out did worse than keeping it fixed, for F2, F6 and F8.
- Fit scores aim at the wrong target  
For F5, choosing by fit picked a transform that would have lost a lot of yield. The score is also dominated by points far from the peak, which no remaining query will visit.
- Irrelevant features  
Some inputs barely matter, such as x2 in F2, and the data alone cannot tell a flat input from an unlucky sample.
- Noise  
Most functions can only separate noise from signal with a repeated query.
- Diminishing returns  
For F1 and F3 there is almost nothing left to gain from tuning.

## Applying tuning in future
On larger datasets or more complex models, I would:
- Fix the search space and the scoring rule before looking at results.
- Use honest validation, such as nested cross-validation, which becomes affordable with more data.
- Match the method to the cost: random search as a baseline, Bayesian optimisation for expensive trials, and Hyperband when cheap partial results exist.
- Check the tuning tools themselves with several seeds and pinned library versions.
- Track how often a setting changes and gets undone.

For the rest of the capstone, I keep the triggers and record each outcome in the model card.

## How does this set-up prepare me to think like a professional?
- Know what the data can and cannot tell me. With few readings, the data can fit the model but cannot choose between many settings, which is common in real projects with small labelled sets.
- Every query spent on tuning is one not spent on the goal, so evidence has a cost.
- Write the rules down before the data arrives, so I don't change course after every surprise, and I can explain every change later.
- Use simulation for decisions I cannot test live, but state its limits.
- Debug the tools as well as the model. My most useful finding this week was a tooling fault, not a better setting.
- Accept a small loss for a cleaner record. Some options that broke my earlier rules gained a little more, but I gave that up for a record where no setting was fitted to the readings it is judged on.
