# References

The papers and books behind the method, and where each is used. [justification.md](justification.md) explains how they fit together; [the acquisition-function review](Bayesian_optimization_acquisition_function.md) covers the acquisition literature in more depth.

## Used in the method

| Reference | Used in |
|---|---|
| Ament, S., Daulton, S., Eriksson, D., Balandat, M. & Bakshy, E. (2023). Unexpected improvements to expected improvement for Bayesian optimization. *NeurIPS*. [arXiv:2310.20708](https://arxiv.org/abs/2310.20708) | LogNEI, the main acquisition (`bbo/acquisition.py` (published with the final release)) |
| Balandat, M., Karrer, B., Jiang, D. R., Daulton, S., Letham, B., Wilson, A. G. & Bakshy, E. (2020). BoTorch: a framework for efficient Monte-Carlo Bayesian optimization. *NeurIPS*. [arXiv:1910.06403](https://arxiv.org/abs/1910.06403) | GP models and acquisition optimisation throughout `bbo/` |
| Eriksson, D., Pearce, M., Gardner, J., Turner, R. D. & Poloczek, M. (2019). Scalable global optimization via local Bayesian optimization. *NeurIPS*. [arXiv:1910.01739](https://arxiv.org/abs/1910.01739) | The TuRBO-style trust region (`bbo/strategies.py` (published with the final release), `bbo/acquisition.py` (published with the final release)) |
| Frazier, P. I., Powell, W. B. & Dayanik, S. (2008). A knowledge-gradient policy for sequential information collection. *SIAM Journal on Control and Optimization* 47(5). | Separating the query from the final recommendation (week-13 LCB; F2's posterior-mean pick) |
| Gardner, J. R., Pleiss, G., Bindel, D., Weinberger, K. Q. & Wilson, A. G. (2018). GPyTorch: blackbox matrix-matrix Gaussian process inference with GPU acceleration. *NeurIPS*. [arXiv:1809.11165](https://arxiv.org/abs/1809.11165) | GP likelihood and noise constraint (`bbo/models.py` (published with the final release)) |
| Hvarfner, C., Hellsten, E. O. & Nardi, L. (2024). Vanilla Bayesian optimization performs great in high dimensions. *ICML*. [arXiv:2402.02229](https://arxiv.org/abs/2402.02229) | BoTorch's dimension-scaled default lengthscale priors, used by every GP |
| Jones, D. R., Schonlau, M. & Welch, W. J. (1998). Efficient global optimization of expensive black-box functions. *Journal of Global Optimization* 13. | Expected improvement, the basis of LogNEI |
| Lakshminarayanan, B., Pritzel, A. & Blundell, C. (2017). Simple and scalable predictive uncertainty estimation using deep ensembles. *NeurIPS*. [arXiv:1612.01474](https://arxiv.org/abs/1612.01474) | The NN cross-check ensemble (`bbo/crosscheck.py` (published with the final release)) |
| Rasmussen, C. E. & Williams, C. K. I. (2006). *Gaussian Processes for Machine Learning*. MIT Press. [gaussianprocess.org/gpml](http://gaussianprocess.org/gpml/) | GP regression, ARD lengthscales, marginal-likelihood fitting |
| Schwarz, G. (1978). Estimating the dimension of a model. *Annals of Statistics* 6(2). | BIC to choose the number of F1 sources (`bbo/models.py` (published with the final release)) |
| Srinivas, N., Krause, A., Kakade, S. & Seeger, M. (2010). Gaussian process optimization in the bandit setting: no regret and experimental design. *ICML*. [arXiv:0912.3995](https://arxiv.org/abs/0912.3995) | F7's UCB probes (β = 9); the week-13 LCB |
| Wilson, A. G., Hu, Z., Salakhutdinov, R. & Xing, E. P. (2016). Deep kernel learning. *AISTATS*. [arXiv:1511.02222](https://arxiv.org/abs/1511.02222) | The `dkl` surrogate in the week-6 CNN test (`reports/week_06_cnn_surrogates.md` (published with the final release)) |

## Reviewed, not adopted

Cited in [the acquisition-function review](Bayesian_optimization_acquisition_function.md):

- Kushner (1964), probability of improvement; Mockus (1978), expected improvement.
- Hennig & Schuler (2012), entropy search; Hernández-Lobato et al. (2014), predictive entropy search.
- Wang & Jegelka (2017), max-value entropy search; Hvarfner et al. and Tu et al. (2022), joint entropy search.
- Moss et al. (2021), GIBBON.

## To consult next

| Reference | Question for this project |
|---|---|
| Eriksson, D. & Jankowiak, M. (2021). High-dimensional Bayesian optimization with sparse axis-aligned subspaces. *UAI*. [arXiv:2103.00349](https://arxiv.org/abs/2103.00349) | Which few inputs matter for F7 and F8? |
| Ru, B., Alvi, A. S., Nguyen, V., Osborne, M. A. & Roberts, S. J. (2020). Bayesian optimisation over multiple continuous and categorical inputs. *ICML*. [arXiv:1906.08878](https://arxiv.org/abs/1906.08878) | Should F8's encoded categories be treated as discrete? |
| Snoek, J., Swersky, K., Zemel, R. & Adams, R. P. (2014). Input warping for Bayesian optimization of non-stationary functions. *ICML*. [arXiv:1402.0929](https://arxiv.org/abs/1402.0929) | Does warping explain F5's peak, or F7's possibly log-scaled hyperparameters? |
| Turner, R. et al. (2021). Bayesian optimization is superior to random search for machine learning hyperparameter tuning: analysis of the black-box optimization challenge 2020. [arXiv:2104.10201](https://arxiv.org/abs/2104.10201) | What worked on small-budget hyperparameter tuning (F7, F8)? |
| Cowen-Rivers, A. I. et al. (2022). HEBO: pushing the limits of sample-efficient hyper-parameter optimisation. *JAIR* 74. [arXiv:2012.03826](https://arxiv.org/abs/2012.03826) | The challenge winner's choices: input and output warping, multi-objective acquisition |
| Frazier, P. I. (2018). A tutorial on Bayesian optimization. [arXiv:1807.02811](https://arxiv.org/abs/1807.02811) | Background, including the knowledge gradient for week 13 |
| Garnett, R. (2023). *Bayesian Optimization*. Cambridge University Press. [bayesoptbook.com](https://bayesoptbook.com/) | Background on everything above |

## NeurIPS 2020 Black-Box Optimisation challenge write-ups

Six team write-ups from the challenge, which supplied the method's design questions on noise, batching and small budgets. What each says, with page references, is in `reports/week_07_results/competition_writeups.md` (published with the final release). The challenge's problems were [bayesmark](https://github.com/uber/bayesmark) hyperparameter-tuning tasks on machine-learning models. The course's eight functions are not from the challenge, and neither is the data.

| Reference | Used in |
|---|---|
| Cowen-Rivers, A. I., Lyu, W., Wang, Z., Tutunov, R., Hao, J., Wang, J. & Bou Ammar, H. (2020). HEBO: heteroscedastic evolutionary Bayesian optimisation (Huawei Noah's Ark Lab; 1st). [arXiv:2012.03826](https://arxiv.org/abs/2012.03826) | Output power transforms, input warping and acquisition ensembles in the write-ups note; the journal version is listed above under "To consult next" |
| Liu, J., Tunguz, B. & Titericz, G. (2020). GPU accelerated exhaustive search for optimal ensemble of black-box optimization algorithms (NVIDIA RAPIDS; 2nd). [arXiv:2012.04201](https://arxiv.org/abs/2012.04201) | Ensembles of optimisers (TuRBO plus scikit-optimize) and holdout overfitting, in the write-ups note |
| Sazanovich, M., Belousov, Y., Nikolskaya, A. & Shpilman, A. (2020). Solving black-box optimization challenge via learning search space partition for local Bayesian optimization (JetBrains Research; 3rd). [arXiv:2012.10335](https://arxiv.org/abs/2012.10335) | Local trust regions that shrink late in the budget, and restarts when stuck, in the write-ups note |
| Wu, J., Cao, M., Shan, L. & Yang, Q. (2020). Higher performance for AutoML: the benefit of various ensemble Bayesian optimization strategy (Du Xiaoman and Fudan University; its repository name suggests 4th). *NeurIPS 2020 BBO challenge write-up*. [Code and write-up](https://github.com/SupUnicorn/bbo_challenge_4th) | Hybrid surrogate ensembles (TuRBO plus pySOT), in the write-ups note |
| Shibata, M., Yanase, T., Imamura, H., Nomura, M., Ohta, T., Sano, S. & Yamazaki, H. V. (2020). Team Optuna Developers' method for black-box optimization challenge 2020 (Preferred Networks and CyberAgent; 5th). *NeurIPS 2020 BBO challenge write-up*. [Code](https://github.com/optuna/bboc-optuna-developers) | Extended TuRBO with several kernels, Sobol starts and restarts on a flat batch, in the write-ups note |
| Awad, N., Shala, G., Deng, D., Mallik, N., Feurer, M., Eggensperger, K., Biedenkapp, A., Vermetten, D., Wang, H., Doerr, C., Lindauer, M. & Hutter, F. (2020). Squirrel: a switching hyperparameter optimizer (AutoML.org and IOHprofiler). [arXiv:2012.08180](https://arxiv.org/abs/2012.08180) | Switching between optimisers by batch, and greedy differential evolution late in the budget, in the write-ups note |

The challenge itself is analysed in Turner et al. (2021), listed under "To consult next".
