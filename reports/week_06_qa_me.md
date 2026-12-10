## Progressive feature extraction in my strategy
In a CNN each level is built only from the level below, so I started to choose a query by asking which level it tests. For F4 I built 4 levels:
- Raw readings  
  The readings near the best point.
- Edges  
  How far each reading drops from the best, compared with the global bowl-shaped model.
- Parts  
  One factor for how much sharper the peak is than the bowl, which predicted week 5 better than the GP.
- Object  
  An explanation of the whole function, where a sharp peak is now the most likely one.

F1 followed the same path, from tail readings to at least 3 sources, so I stopped the blind corner search and this week I query the fitted second source. However, a high-level feature is only as stable as what sits under it: on F5, one new reading took away most of the model support for my probe.

My features are hand-built from a few points, so this is closer to feature engineering before deep learning.

## LeNet and my incremental improvements
LeNet worked because its structure fitted the problem, and my closest equivalent is the source model for F1, which found the peak in week 1 where a generic GP was useless:
- Good ideas can wait for the right conditions.  
  My F4 replicate was agreed in week 5 but only runs in week 6, because the override was lost at submission.
- ResNet is the better parallel.  
  It learns a correction to something that already works, as my curvature factor for F4 corrects the global bowl, although it rests on very few points.

With 8 queries left per function, a gain has to come from a better assumption rather than more data.

## Trade-offs in exploration and exploitation
Over-parameterisation was the clearest trade-off:
- Too many parameters for the data  
  Only 3 readings pin down the F1 second source, which needs 4 parameters, so its fitted strength is not a fact.
- Model variance  
  The neural network has many weights on a few points, so one F5 reading swung it completely.
- Cost against likely gain  
  The F5 probe has a small chance, but costs little because the best reading is kept anyway.
- Regularising myself  
  F2 missed badly, but I kept the global search, so I do not react to noise.

## Concepts that changed my thinking
Convolution changed my thinking most. Sharing weights assumes the same pattern applies everywhere, and the GP kernel (which sets how smooth the model is) makes the same assumption. F4 breaks it, because one smoothness setting cannot describe a sharp peak on a broad bowl. Other concepts also map onto my set-up:
- Receptive field  
  Each input's lengthscale, so the trust region stays tight on the inputs that matter.
- Pooling  
  My week 13 rules: the maximum for noise-free F1, and an average for noisy F2.
- Over-pooling  
  The GP averages the F4 readings near the best and underrates the best reading.
- Loss  
  New this week: I score unplanned readings as tests the models never saw.

So the F4 problem may be a limit of the kernel's assumption, not only a lack of data.

## Benchmarking success like edge AI
Andrea Dunbar explained that edge devices need fast decisions on very little power. Her people-recognition device runs a simple yes-no check first and only wakes the CNN when needed. This suggests how I could benchmark my project:
- The scarce resource is the query  
  I judge each query by how much it raises the best or settles a question.
- Cheap check first  
  Every reading gets a z-score against its prediction, and only a big surprise triggers a closer review.
- AI is not a panacea  
  My physics-based F1 model beat a CNN, so every new model has to beat the simplest one that already works.
- A decision must arrive on time  
  In week 5 my agreed overrides never reached the portal, so I now submit from a generated sheet that only changes through a logged decision.

I will benchmark each function on improvement, value per query, calibration, submitting as agreed and beating a simpler model.
