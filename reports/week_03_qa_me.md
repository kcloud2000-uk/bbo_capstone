## Strategy changes

### Week 1
I started with model-driven queries in week 1.  

### Week 2
All functions still stuck with model-driven queries, but the F1 model switched to exploration after a record-high observation meant the model's prediction could not find a better point.

### Week 3
Sticking with the past strategy gave a strange query for F7, with x1 and x2 both at zero, so I tried changing the acquisition function to the posterior mean and ran a long-term simulation comparing the current model's choice with the posterior-mean choice to check the long-term performance, but the change turned out to be inferior in the long term. In addition, I ran a simulation for F8 to see what would happen if an exploration-focused strategy were used. Because of the high dimension of the input data, even if there are peaks elsewhere in the input space, exploration has a low chance of landing near them, so the cost of exploration cannot be justified. All models therefore stick with the week 2 strategy, with hyperparameter tuning only.

## Balance between exploration and exploitation
I balance exploration and exploitation based on 3 factors:
- Acquisition function.
- Trust regions.  
It is a small input space around the current best observation. It starts with a small area, grows after each improved observation to encourage exploration, and shrinks if a worse observation is seen.
- Long-term scheduling  
My original plan set exploration for weeks 1-6, then a focus on exploitation in weeks 7-12, and a cautious pick in week 13.

## SVM impact to strategy  
SVM can help prune the candidate pool before the acquisition function, or act as a guardrail against low-confidence input space. In simulations with cross-validation, some functions could work better with the correct kernel:  
- Soft-margin linear SVM  
  Works on part of the input space for F5 and F8.
- RBF  
  It helps to prune the input space for queries, to maximize the gain from each query, as the filter is non-linear, as in F4 and F1. However, it requires repeated hyperparameter tuning to find the kernel's parameters, and it may be vulnerable to overfitting.

SVM can act as an assistant filter for GP, especially during the exploitation weeks.

## Limitations of the current model
No sign of overfitting has been detected at the current stage:
- Cross-validation using the LOO Spearman value (which is effective for measuring generalization on small datasets) is improving across weeks.
- The noise level of the model is under control, and the observations are within the range of the model's noise estimate.
- Z-score measurements show the predictions are well calibrated.

However, the current problem may be underfitting a very sharp peak in F1 and F4, which may affect the coming exploitation weeks.

## How does this set-up prepare you to think like a data scientist?
- Decide under uncertainty instead of waiting for certainty. Every week needs a query whether or not the model is good. The question is never "is the model right?" but "how much should I trust it, and what does a wrong guess cost?"
- Working on real cases, I learned that domain knowledge is very important when I approach a problem. Learning about the problem from its description helps me decide on the model. For example, for the radiation behavior in F1, I applied my physics knowledge that radiation decays with distance on a log scale, which helped me decide on the model. With the help of LLMs nowadays, learning about the problem I work on is becoming an important step for a data scientist.
- Write decision rules down before seeing the data. I always need to log all my choices every week, and the thinking steps I have gone through are very important, so I can revisit my steps and make the correct judgement when facing an exceptional result.
- Check your own reasoning, not just the model's. Instead of just following the model's query suggestion, I always test my own idea whenever I see something unexpected. For example, in F7 this week the model suggested a strange input, which I thought needed an override. Although testing showed that in the long term the model's prediction still performs better than my decision, thinking critically about the model is important.
