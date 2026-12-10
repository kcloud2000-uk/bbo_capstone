### Reasoning behind the week 10 queries
I froze my hand-set settings in week 8, so a setting can now change only through a trigger written before the reading that fires it. Each week the planner proposes a query per function, unless an override I agreed earlier replaces it. The week 9 reviews found no surprise and no needed change, so week 10 follows the standing plan with six planner proposals and two scheduled overrides:

- F1  
As scheduled 2 probes found additional sources, start to refine the source detected in the rest of the schedule
- F4  
Evaluating 4 different models found the pick would yield better than the original planner, as week 9 observation hinted the peak is sharp or rough  

Both overrides were agreed in week 8, before the week 9 readings, which could have cancelled them but did not. Shrinking the F3 and F7 regions after two misses is a rule already in the code, not a new decision.

I accept settings that may be slightly wrong, because re-choosing them every week lost badly on F5 in simulation, and the freeze means no setting is fitted to the readings that judge it.

### Transparency and reproducibility
Another researcher can follow each step:

- Data  
Initial files never change, and a script appends weekly readings.
- Planner report and models
Never edited, seeded, and archived.
- Reviews and decisions  
With their scripts and the options I rejected.
- Reflection and submission sheet  
Both checked by scripts, so an unagreed query gets flagged.

However, the query optimiser moves slightly on flat peaks, re-planning week 7 does not match the archive for three functions (likely a later optimiser fix, not proved), and nobody can generate a new portal reading. A reviewer would also need the hidden functions, the origin of the initial data, the same software versions, and the judgement calls I only made in conversation.

### Assumptions and their limits
My strategy makes 6 assumptions:
- The functions are smooth  
limitation: This fits poorly where a peak is sharp, e.g. F4.
- The peak lies near the current best  
limitation: F1's needle-thin sources could hide where no probe has looked.
- Noise is the same everywhere and the functions don't change  
limitation: Only three functions (F4, F5, F2) have replicates to test this.
- The frozen settings are right enough.  
limitation: For this I gave up F6's shorter lengthscales.
- Simulated worlds stand in for the real functions.  
F1 peak is thin which GP simulation cannot cover hidden sources
- The fit improves as data grows.  
For F3 and F6 have none.

### Gaps and biases in the data
My queries cluster near each best, so the data says little about unvisited ground. The main gaps are:

- F1's unchecked ground  
Part of the square is still open, and its negative readings are left out of the model.
- F5 at the boundary  
A peak just inside the edge cannot be ruled out, and the week 9 pull-back from the edge read lower.
- F3's first input held at zero  
The data carries little evidence about it either way.
- Initial data of unknown origin
- Unagreed queries in weeks 5 and 7  
Valid readings, but not the intended experiments.
- Few replicates
Only three functions have one so far.

### One significant limitation
The planner is over-optimistic at its own picks. F2 and F6 read below their predictions on average, and F6 missed badly in weeks 7 and 8. My reading, not yet tested, is that a model picking the point it rates highest tends to pick where its estimate is too high (a winner's curse). It is hard to fix, because a correction fitted to a handful of surprises would itself be fitted to the readings it is judged on. So predicted gains are inflated, a final pick based on the model's estimate inherits any bias, and settings checked on these eight functions only may not suit other problems.

To limit this, I score every prediction against the next reading and write each rule before the reading that tests it. My week 13 rules also avoid trusting a lucky reading: F2 and F3 take the highest posterior mean (the model's best estimate of the true value), and F6 decides by repeating its best point.