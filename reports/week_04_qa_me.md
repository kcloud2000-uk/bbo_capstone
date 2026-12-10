## Support vectors
I fitted an RBF SVM to separate each function's top quarter from the rest. Its support vectors (the edge points that decide the boundary) guide the next query in 3 ways:
- Query between support vectors of opposite class  
  The boundary is most uncertain there, which F2's week 4 query tests.
- Keep climbing when the best is a support vector  
  F5's new best sits on the boundary, so the good region probably extends past it.
- Distrust them when almost every point is one  
  For F3 and F7 the SVM is memorising, so the GP's trust region is more informative.

## Surrogate gradients
I trained a neural network ensemble as a cross-check, but the GP stays as my planner for 3 reasons:
- Too few points  
  The network has far more weights than there are observations.
- No calibrated uncertainty  
  My acquisition functions need an honest uncertainty estimate.
- Sensitive to tuning  
  Results swing with the weight decay (a penalty that keeps the weights small), and my data is too small to choose it.

At the best point, both models' gradients (the direction where the output rises fastest) agreed on F2 and F5, which supports week 4's moves. On F3 they disagreed, so I followed the GP, as the network ranks unseen points poorly there.

## Boundary models and trade-offs
Each model draws the good/bad boundary differently:
- Logistic regression and linear SVM  
  A straight boundary, enough where the good region is a half-space, as in F5 and F8.
- RBF SVM  
  A curved boundary for a compact region, as in F4 and F6.
- Neural network  
  Almost any shape, if the data can pin it down.

Using a classifier for exploration has trade-offs:
- The errors don't cost the same  
  A bad region called good wastes one query, but a good region called bad is never queried, so I should only prune confidently bad regions.
- Overconfidence far from the data  
  At F7's week 4 probe, the classifiers' answers depended on their settings, and only the GP said "unknown".
- No sense of exploration  
  It must come from elsewhere.

## Most appropriate model
I think the GP sits between the 3 models. It is flexible enough to fit bowls and ridges, its lengthscales show how much each input matters, and it gives calibrated uncertainty. Linear regression stays a sanity check, the RBF SVM a possible filter, and the neural network a cross-check.

I let the data earn the flexibility. My F1 source model, with a few interpretable parameters, beat every generic model because the physics supplied the structure the data couldn't.

## Steepest gradients
I ranked each function's inputs by average gradient size in both models to prioritise experiments:
- Inputs both call influential  
  Need small, careful steps, which the GP's trust region already gives.
- Inputs both call weak  
  Can be explored almost for free, like F8's x8 in week 3.
- Inputs they disagree on  
  Make the most informative experiments, as in F7.

However, influence is only measured where I have sampled, near each best.

## Neural network boundary and backpropagation
The network did not approximate the boundary well. With the default weight decay it collapsed to the same probability everywhere. With light weight decay it scored best on F1 and F2, but was fully certain almost everywhere, with no zone of doubt.

Backpropagation trains the weights, and the same chain rule run back to the inputs shows which input crosses the boundary fastest. In F2 this says x2 is irrelevant. However, the gradient is local, so it says nothing about how far away the boundary is.

## Was the neural network worth it?
The network captured non-linear patterns much better than linear regression, especially on the peaked functions. Against the GP it depended on tuning: a stricter test that chooses the setting inside each cross-validation fold left it an edge only on F5 and F7, while the GP, which fits its own hyperparameters, leads clearly on 4 functions.

So it is worth it as a cross-check, not as the planner. F7 hints that the GP's kernel may be too smooth around its isolated best, so I could test a different kernel or deep kernel learning, which keeps the GP's uncertainty and adds some of the network's flexibility.
