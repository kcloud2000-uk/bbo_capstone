## Taxonomy, Theoretical Foundations, and Strategic Selection of Acquisition Functions in Bayesian Optimization
> **Note on provenance.** This review is a Gemini Deep Research report, generated from a prompt written by the capstone participant; its text was produced by an AI model. The `[cite: N]` markers are Gemini's own and refer to the numbered Works cited list at the end of this file, which is copied from the PDF export of the same report. Share link: <https://share.gemini.google/dz0IeJtLTSey>

Bayesian optimization serves as a foundational methodology for the global optimization of expensive, derivative-free, black-box objective functions. In settings ranging from aerospace engineering and materials discovery to the hyperparameter tuning of deep neural networks, evaluating an underlying objective $f: \mathcal{X} \to \mathbb{R}$ entails significant computational or experimental expense. To identify the global optimizer $x^* \in \arg\max_{x \in \mathcal{X}} f(x)$ within a restricted evaluation budget, Bayesian optimization relies on two core pillars: a probabilistic surrogate model—predominantly a Gaussian process (GP)—that maintains a posterior probability distribution over candidate functions, and an acquisition function $\alpha(x)$ that translates the surrogate’s epistemic uncertainty into an explicit search strategy.

The acquisition function directs the sequential query process by quantifying the expected utility of candidate inputs, governing the trade-off between exploring unobserved, high-variance domains and exploiting regions known to yield high objective values. The mathematical formulation of an acquisition function dictates optimization dynamics, convergence rates, noise tolerance, and batch scalability.

## Epistemic Uncertainty and the Mechanics of Acquisition Functions
A Gaussian process models an unknown objective function by specifying a prior distribution over functions such that any finite collection of locations follows a multivariate Gaussian distribution. Formally, a GP is defined by a prior mean function $m(x)$ and a positive-definite covariance kernel $k(x, x')$:
$$f(x) \sim \mathcal{GP}(m(x), k(x, x'))$$
Given a dataset of $n$ noisy evaluations $\mathcal{D}_n = \{(x_i, y_i)\}_{i=1}^n$, where observations are contaminated by independent additive Gaussian noise $y_i = f(x_i) + \epsilon_i$ with $\epsilon_i \sim \mathcal{N}(0, \sigma_\epsilon^2)$, the joint distribution over observed targets and an unevaluated test point $x \in \mathcal{X}$ remains Gaussian. Conditioned on $\mathcal{D}_n$, the posterior predictive distribution is Gaussian, $f(x) \mid \mathcal{D}_n \sim \mathcal{N}(\mu_n(x), \sigma_n^2(x))$, parameterized by:
$$\mu_n(x) = m(x) + \mathbf{k}_n(x)^\top (\mathbf{K}_n + \sigma_\epsilon^2 \mathbf{I})^{-1} (\mathbf{y}_n - \mathbf{m}_n)$$
$$\sigma_n^2(x) = k(x, x) - \mathbf{k}_n(x)^\top (\mathbf{K}_n + \sigma_\epsilon^2 \mathbf{I})^{-1} \mathbf{k}_n(x)$$
Here, $\mathbf{K}_n \in \mathbb{R}^{n \times n}$ denotes the kernel Gram matrix with entries $[\mathbf{K}_n]_{ij} = k(x_i, x_j)$, $\mathbf{k}_n(x) = [k(x_1, x), \dots, k(x_n, x)]^\top$, and $\mathbf{y}_n = [y_1, \dots, y_n]^\top$.The acquisition function $\alpha(x; \mathcal{D}_n)$ operates as an auxiliary objective constructed from $\mu_n(x)$ and $\sigma_n^2(x)$. The next evaluation point is chosen by globally maximizing this auxiliary function over the feasible domain:
$$x_{n+1} = \arg\max_{x \in \mathcal{X}} \alpha(x; \mathcal{D}_n)$$
The acquisition function formalizes the exploration-exploitation balance. Exploitation concentrates candidate queries in regions where $\mu_n(x)$ is elevated, maximizing immediate return. Exploration directs queries toward under-sampled regions where predictive variance $\sigma_n^2(x)$ is high, refining model accuracy across the domain to reveal potentially superior modes.

The formal definition of utility separates acquisition policies into two distinct decision paradigms: cumulative regret minimization and simple regret minimization. Multi-armed bandit formulations focus on minimizing cumulative regret over a horizon $T$, defined as $R_T = \sum_{t=1}^T (\sup_{x \in \mathcal{X}} f(x) - f(x_t))$. Cumulative regret penalizes every exploratory evaluation that falls below the global optimum. Consequently, algorithms designed for cumulative regret minimization, such as traditional upper confidence bound variants, inherently restrict aggressive exploration, as every suboptimal sample permanently degrades performance.

In contrast, classical black-box Bayesian optimization is fundamentally a best-arm identification problem governed by Bayesian decision theory, aiming to minimize simple regret, defined as $r_T = \sup_{x \in \mathcal{X}} f(x) - f(x^*_T)$, where $x^*_T$ represents the final recommendation after $T$ iterations. Under simple regret, the performance of intermediate evaluations is irrelevant; queries that yield poor objective values remain useful as long as they reduce posterior uncertainty regarding the global maximizer. This fundamental divergence explains why acquisition policies optimizing cumulative regret can exhibit conservative search trajectories that underperform on pure discovery tasks.

## Comprehensive Taxonomy and Mathematical Formalisms
Acquisition functions can be classified into four primary mathematical families based on their underlying utility models: improvement-based heuristics, optimistic bounds and sampling methods, lookahead decision-theoretic valuations, and information-theoretic formulations.

### Improvement-Based Utility Formulations
Improvement-based methods evaluate the degree to which a candidate point improves upon an established target threshold, typically the current best observed objective value $\tau = y^* = \max_{i \le n} y_i$ (in noise-free contexts) or the maximum of the posterior mean.

Introduced by Kushner (1964), Probability of Improvement measures the probability that a candidate point exceeds the incumbent target by at least a predefined margin $\xi \ge 0$:
$$\alpha_{\text{PI}}(x) = \mathbb{P}(f(x) \ge y^* + \xi) = \Phi\left( \frac{\mu_n(x) - y^* - \xi}{\sigma_n(x)} \right)$$
where $\Phi(\cdot)$ denotes the standard normal cumulative distribution function. While analytically tractable, PI exhibits severe greediness. Because PI treats any positive improvement equally regardless of its magnitude, the metric assigns higher value to points near the incumbent where predictive variance is infinitesimal but $\mu_n(x)$ marginally clears $y^*$, rather than unexplored regions offering massive potential gains under moderate uncertainty. While tuning the trade-off parameter $\xi$ manually alters exploration intensity, static choices routinely cause premature convergence and entrapment in local extrema.

Proposed by Mockus (1978) and popularized through the Efficient Global Optimization framework of Jones et al. (1998), Expected Improvement weights the probability of improvement by its prospective magnitude:
$$\alpha_{\text{EI}}(x) = \mathbb{E}\left[ \max(0, f(x) - y^*) \right]$$
Under a Gaussian posterior distribution, this expectation evaluates to an analytic closed form via integration by parts:
$$\alpha_{\text{EI}}(x) = (\mu_n(x) - y^*) \Phi(z) + \sigma_n(x) \phi(z)$$
where $\phi(\cdot)$ is the standard normal probability density function, and the normalized improvement metric $z$ is defined as:
$$z = \begin{cases} \dfrac{\mu_n(x) - y^*}{\sigma_n(x)}, & \sigma_n(x) > 0 \\ 0, & \sigma_n(x) = 0 \end{cases}$$
The first term, $(\mu_n(x) - y^*) \Phi(z)$, drives exploitation by rewarding high predicted mean values, while the second term, $\sigma_n(x) \phi(z)$, promotes exploration in regions of elevated posterior standard deviation. Expected Improvement remains one of the most widely applied acquisition functions due to its balance of simplicity, lack of tuning hyperparameters, and analytic gradient availability. However, in its canonical form, EI exhibits sensitivity to observation noise (as setting $y^*$ to an observed noisy point distorts improvement scales) and severe numerical underflow during auxiliary optimization.

Ament et al. (2023) established that canonical EI suffers from vanishing values and gradients across vast portions of the input space. As search dimensionality grows or initial samples accumulate, the normalized score $z$ becomes deeply negative across unevaluated regions where the surrogate predicts sub-incumbent performance. Evaluating $\Phi(z)$ and $\phi(z)$ using standard 64-bit floating-point arithmetic causes underflow to absolute zero when $z \lesssim -8$, creating completely flat regions where gradient-based auxiliary optimizers stall.

To remedy this, the Log Expected Improvement formulation exacts an analytic reformulation in logarithmic space:
$$\text{LogEI}(x) = \log \left( \mathbb{E}[\max(0, f(x) - y^*)] \right) = \log(\sigma_n(x)) + \log h(z)$$
where $h(z) = z\Phi(z) + \phi(z)$. Rather than computing $h(z)$ directly, $\log h(z)$ is computed piecewise via scaled complementary error functions and asymptotic expansions:
$$\log h(z) = \begin{cases}  \log(\phi(z) + z\Phi(z)), & z > -1 \\  -\frac{z^2}{2} - c_1 + \text{log1mexp}\left( \log\left( \text{erfcx}\left(-\frac{z}{\sqrt{2}}\right) \vert{}z\vert{} \right) + c_2 \right), & -\frac{1}{\sqrt{\epsilon}} < z \le -1 \\  -\frac{z^2}{2} - c_1 - 2\log(\vert{}z\vert{}), & z \le -\frac{1}{\sqrt{\epsilon}}  \end{cases}$$
where $c_1 = \frac{1}{2}\log(2\pi)$, $c_2 = \frac{1}{2}\log(\pi/2)$, $\epsilon$ is machine precision, $\text{erfcx}(x) = \exp(x^2)\text{erfc}(x)$, and $\text{log1mexp}(x) = \log(1 - \exp(x))$. In the distant tail ($z \to -\infty$), $\log h(z)$ scales quadratically with $-z^2/2$, preserving well-behaved, non-vanishing linear gradients with respect to $z$ across the domain. This transformation restores the ability of gradient-based optimizers to traverse flat regions toward promising peaks, systematically outperforming standard implementations across high-dimensional and constrained tasks without modifying the underlying Bayesian model.

### Optimistic Surrogates and Posterior Sampling Policies
Optimistic and randomized policies translate posterior uncertainty into utility by targeting upper confidence limits or drawing discrete function paths directly from the model.

Formulated by Srinivas et al. (2010), Gaussian Process Upper Confidence Bound implements the optimism in the face of uncertainty heuristic:
$$\alpha_{\text{UCB}}(x) = \mu_n(x) + \beta_{n+1}^{1/2} \sigma_n(x)$$
The non-negative hyperparameter $\beta_n$ controls the preference between exploitation and exploration. Under compact subsets $\mathcal{X} \subset \mathbb{R}^d$ and reproducing kernel Hilbert space assumptions, scheduled sequences of $\beta_n$ yield sublinear cumulative regret bounds of order $\mathcal{O}^*(\sqrt{T \gamma_T})$, where $\gamma_T$ is the maximum information gain attainable regarding the objective using $T$ evaluations. GP-UCB provides clear theoretical guarantees for cumulative regret minimization. However, its empirical performance is sensitive to the selection of $\beta_n$. Theoretical values derived from proof bounds are excessively exploratory, leading practitioners to rely on empirical heuristics. Furthermore, because GP-UCB is designed to minimize cumulative regret rather than simple regret, it penalizes exploratory queries in regions of high uncertainty if their mean is low, sometimes causing it to miss the true global optimum when given restricted evaluation budgets.

Gaussian Process Thompson Sampling selects candidate inputs according to their posterior probability of being the global optimizer. At iteration $n$, a sample function path $\tilde{f}^{(n)}$ is drawn from the posterior distribution $\mathcal{GP}(\mu_n, k_n)$, and the next query point is selected as its global maximizer:
$$\tilde{f}^{(n)} \sim \mathcal{GP}(\mu_n, k_n), \quad x_{n+1} = \arg\max_{x \in \mathcal{X}} \tilde{f}^{(n)}(x)$$
Drawing continuous sample paths from a GP requires explicit functional approximations, typically using random Fourier features or path-wise updates based on Matern kernel decompositions. Thompson Sampling exhibits higher sampling variance than analytical criteria like EI, which can degrade query efficiency in sequential, low-noise settings. However, its performance improves in asynchronous or massively parallel batch regimes; generating $q$ independent posterior paths allows parallel candidate selection without complex joint integration.

### Decision-Theoretic Lookahead: The Knowledge Gradient
The Knowledge Gradient family, established by Frazier, Powell, and Dayanik (2008, 2009), treats Bayesian optimization explicitly as a sequential decision problem under uncertainty. Unlike myopic improvement heuristics that evaluate points solely on prospective immediate objective increases, KG quantifies the value of information. KG explicitly decouples the sampling decision $x_{n+1}$ from the terminal recommendation point $x^*_n$. If the optimization were terminated at step $n$, a risk-neutral decision-maker would recommend the point maximizing the current posterior mean:
$$\mu_n^* = \max_{x' \in \mathcal{X}} \mu_n(x')$$
KG measures the expected incremental increase in this maximum posterior mean achieved by querying candidate input $x$ and observing its resulting, potentially noisy outcome $y$:
$$\alpha_{\text{KG}}(x) = \mathbb{E}_n \left[ \max_{x' \in \mathcal{X}} \mu_{n+1}(x') - \max_{x' \in \mathcal{X}} \mu_n(x') \;\middle\vert{}\; x_{n+1} = x \right]$$
where $\mathbb{E}_n[\cdot]$ denotes conditional expectation given $\mathcal{D}_n$. Because the posterior mean update satisfies:
$$\mu_{n+1}(x') = \mu_n(x') + \frac{\text{Cov}_n(f(x'), f(x))}{\sqrt{\text{Var}_n(f(x)) + \sigma_\epsilon^2}} Z, \quad Z \sim \mathcal{N}(0, 1)$$
KG rewards candidate queries that shift posterior beliefs across the entire domain, even if the queried location itself has a poor objective value.

KG is one-step Bayes-optimal for simple regret by construction. It natively handles high observation noise without the heuristic fixes required by EI, as the target $\max \mu_{n+1}(x')$ naturally smooths out point evaluation noise. Furthermore, KG generalizes systematically to multi-fidelity regimes (continuous-fidelity KG, misoKG) and derivative-integrated settings (d-KG), where queries yield vector-valued gradients. The primary drawback of KG is computational cost. Evaluating $\alpha_{\text{KG}}(x)$ requires solving a nested global optimization problem: for every candidate $x$, one must integrate over possible observation outcomes $Z$ and optimize $\mu_{n+1}(x')$ over $\mathcal{X}$. Modern implementations resolve this using sample-average approximation, infinitesimal perturbation analysis, and envelope-theorem gradient estimators within autograd frameworks, but the evaluation overhead remains considerably higher than standard analytical functions.

### Information-Theoretic Active Search Criteria
Information-theoretic acquisition functions discard improvement heuristics in favor of Shannon information gain. These methods aim to maximize the reduction in differential entropy regarding an optimal target statistic $S(f)$, framing optimization as an active learning problem. The general information-theoretic acquisition metric evaluates the mutual information $I(x; S(f) \mid \mathcal{D}_n)$ between the prospective evaluation $(x, y)$ and the statistic $S(f)$:
$$\alpha_{\text{IT}}(x) = H(p(S \mid \mathcal{D}_n)) - \mathbb{E}_{y \sim p(y \mid x, \mathcal{D}_n)} \left[ H(p(S \mid \mathcal{D}_n \cup \{(x, y)\})) \right]$$
Applying the symmetry of mutual information, $I(A; B) = H(A) - H(A \mid B) = H(B) - H(B \mid A)$, allows this objective to be rewritten in a computationally advantageous predictive form:
$$\alpha_{\text{IT}}(x) = H(p(y \mid \mathcal{D}_n, x)) - \mathbb{E}_{S} \left[ H(p(y \mid \mathcal{D}_n, x, S)) \right]$$
where $H(p(y \mid \mathcal{D}_n, x)) = \frac{1}{2} \log\left( 2\pi e (\sigma_n^2(x) + \sigma_\epsilon^2) \right)$ is the differential entropy of the univariate Gaussian predictive distribution. The methodological divergence between information-theoretic techniques rests on the definition of $S(f)$ and the approximations used to evaluate the conditional entropy $\mathbb{E}_{S}[H(p(y \mid \mathcal{D}_n, x, S))]$.

In Entropy Search (Hennig & Schuler, 2012), the target statistic is the spatial location of the global maximizer, $S(f) = x^* = \arg\max_{x \in \mathcal{X}} f(x)$. Direct computation of $H(p(x^* \mid \mathcal{D}_n))$ is intractable because $p(x^* \mid \mathcal{D}_n)$ is a non-Gaussian, multimodal density across $\mathbb{R}^d$, requiring continuous approximations over dense spatial grids. Predictive Entropy Search (Hernández-Lobato et al., 2014) applies the mutual information symmetry identity, expressing the acquisition function as the differential entropy of the predictive distribution minus the expected differential entropy conditioned on the maximizer location $x^*$:
$$\alpha_{\text{PES}}(x) = H(p(y \mid \mathcal{D}_n, x)) - \mathbb{E}_{x^* \sim p(x^* \mid \mathcal{D}_n)} \left[ H(p(y \mid \mathcal{D}_n, x, x^*)) \right]$$
Conditioning on $x^*$ requires constraining the Gaussian process such that $f(x^*) \ge f(x')$ for all $x' \in \mathcal{X}$, an operation typically approximated via Expectation Propagation. While PES provides high sample efficiency, its EP routines can introduce numerical instability and impose substantial computational overhead, limiting scalability in higher dimensions.

Wang and Jegelka (2017) addressed the computational bottlenecks of PES by redefining the target statistic as the maximum scalar objective value, $S(f) = y^* = \max_{x \in \mathcal{X}} f(x)$, shifting the focus from input space to output space:
$$\alpha_{\text{MES}}(x) = I((x, y); y^* \mid \mathcal{D}_n) = H(p(y \mid \mathcal{D}_n, x)) - \mathbb{E}_{y^*} \left[ H(p(y \mid \mathcal{D}_n, x, y^*)) \right]$$
Because $y^*$ is a one-dimensional scalar, sampling it is significantly easier than sampling spatial maximizers $x^*$. The scalar distribution $p(y^* \mid \mathcal{D}_n)$ is modeled using extreme value theory, typically via a Gumbel distribution fitted to empirical maximums drawn across posterior samples. Conditioned on $y^*$, the distribution of $f(x)$ is a univariate Gaussian truncated from above at $y^*$. The differential entropy of a truncated normal distribution with upper truncation bound $y^*$, mean $\mu_n(x)$, and variance $\sigma_n^2(x)$ possesses an exact analytical expression:
$$\alpha_{\text{MES}}(x) \approx \frac{1}{\vert{}M\vert{}} \sum_{y^* \in M} \left[ \frac{\gamma_{y^*}(x) \phi(\gamma_{y^*}(x))}{2 \Phi(\gamma_{y^*}(x))} - \log \Phi(\gamma_{y^*}(x)) \right]$$
where $\gamma_{y^*}(x) = \frac{y^* - \mu_n(x)}{\sigma_n(x)}$, and $M$ is a finite set of Monte Carlo samples drawn from $p(y^* \mid \mathcal{D}_n)$. MES reduces the computational runtime of information-theoretic optimization by multiple orders of magnitude while matching or exceeding the sample efficiency of PES. However, it can struggle in multi-modal landscapes where knowledge of the optimal value provides weak spatial localization regarding the actual maximizer.

Introduced by Hvarfner et al. and Tu et al. (2022), Joint Entropy Search simultaneously considers information gain regarding the joint input-output pair $S(f) = (x^*, y^*)$:
$$\alpha_{\text{JES}}(x) = I((x, y); (x^*, y^*) \mid \mathcal{D}_n) = H(p(y \mid \mathcal{D}_n, x)) - \mathbb{E}_{(x^*, y^*)} \left[ H(p(y \mid \mathcal{D}_n, x, x^*, y^*)) \right]$$
Conditioning on both $x^*$ and $y^*$ allows JES to bypass the EP approximations used in PES. Once $(x^*, y^*)$ is drawn from the posterior via path-wise sampling and subsequent local optimization, the requirement $f(x^*) = y^*$ along with the local optimality condition $\nabla f(x^*) = 0$ can be incorporated using standard Gaussian process conditioning rules, yielding a tractable, lightweight formulation.

Moss et al. (2021) developed the General-purpose Information-Based Bayesian Optimisation framework to extend MES to synchronous batch settings and non-Euclidean search spaces without requiring expensive nested integrations or heuristic fantasy rollouts. GIBBON derives an analytical lower bound on the batch mutual information $I(\{x_i\}_{i=1}^B; y^*)$:
$$\alpha_{\text{GIBBON}}(\{x_i\}_{i=1}^B) = \frac{1}{2}\log \vert{}C\vert{} + \sum_{i=1}^B \hat{\alpha}_{\text{MES}}(x_i)$$
where $C \in \mathbb{R}^{B \times B}$ is the predictive correlation matrix among candidate batch points, and $\hat{\alpha}_{\text{MES}}$ is an analytical approximation of the single-point MES utility. The first term, $\frac{1}{2}\log \vert{}C\vert{}$, directly penalizes predictive correlation between points in the batch, encouraging structural diversity analogously to a Determinantal Point Process. The second term drives queries toward regions with high information content regarding the maximum value. Because it computes in closed form, GIBBON provides a scalable, computationally lightweight mechanism for information-theoretic batch optimization.

### Parallelization and Batch Candidate Generation
High-throughput parallel experimental workflows, such as multi-well automated chemistry synthesizers or distributed computing clusters, require generating a batch of $q$ candidate evaluation points $X_{\text{batch}} = \{x^{(1)}, \dots, x^{(q)}\}$ simultaneously.

Multi-point Expected Improvement ($q$-EI) generalizes sequential EI by measuring the expected improvement delivered by the best-performing design within candidate batch $X_{\text{batch}}$:
$$\alpha_{q\text{-EI}}(X_{\text{batch}}) = \mathbb{E}\left[ \max \left(0, \max_{j=1, \dots, q} f(x^{(j)}) - y^* \right) \right]$$
Evaluating the maximum over $q$ correlated Gaussian random variables cannot be performed in closed form for $q > 2$. Modern implementations leverage the reparameterization trick with quasi-Monte Carlo sampling. The joint posterior distribution over the batch is reparameterized as $\mathbf{f}(X_{\text{batch}}) = \boldsymbol{\mu}(X_{\text{batch}}) + \mathbf{L}(X_{\text{batch}}) \boldsymbol{\epsilon}$, where $\boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I}_q)$ and $\mathbf{L}\mathbf{L}^\top = \mathbf{\Sigma}(X_{\text{batch}})$ is the Cholesky factorization of the batch covariance matrix. Gradients with respect to the input coordinates $\nabla_{X_{\text{batch}}} \alpha_{q\text{-EI}}$ are then propagated directly through the Cholesky factor and the piecewise linear operator via subgradient backpropagation, allowing efficient joint optimization over continuous domains.

In the presence of observation noise, conditioning improvements on the maximum observed value $y^*$ degrades performance, as this value can be distorted by positive noise realizations. Noisy Expected Improvement ($q$-NEI) resolves this by including observed locations into the joint fantasy distribution, integrating out uncertainty over the true baseline incumbent. Combining $q$-NEI with the logarithmic scaling of LogEI yields $q$-LogNEI, which stabilizes gradients across both batch dimensions and noisy landscapes.

### Quantitative and Behavioral Comparison Across Paradigms
Evaluating acquisition functions requires weighing mathematical properties against computational complexity, noise tolerance, and optimization behavior across distinct operational dimensions.

|Acquisition Function|Mathematical Objective Formulation|Auxiliary Optimization Method|Per-Iteration Auxiliary Cost|Noise Handling Mechanism|Theoretical Foundation|
|:---|:---|:---|:---|:---|:---|
|Probability of Improvement (PI)[cite: 7, 15]|$\Phi\left(\frac{\mu(x) - y^* - \xi}{\sigma(x)}\right)$|Analytic; Exact Gradients|$\mathcal{O}(d)$ per candidate|Brittle; requires heuristic baseline adjustments|Empirical improvement heuristic|
|Expected Improvement (EI)[cite: 6, 7]|$(\mu(x) - y^*)\Phi(z) + \sigma(x)\phi(z)$|Analytic; Exact Gradients|$\mathcal{O}(d)$ per candidate|Distorted by noise spikes; requires heuristic plug-in targets|One-step Bayes optimality in noiseless limit|
|LogEI / LogNEI[cite: 19, 20, 22]|$\log(\sigma(x)) + \log h(z)$|Analytic / qMC; Stable Backprop Gradients|$\mathcal{O}(d)$ sequential; $\mathcal{O}(q^3 + q \cdot d)$ batch|Stable via joint fantasy sampling over incumbents|Numerically robust improvement theory|
|GP-UCB[cite: 7, 9]|$\mu(x) + \beta_t^{1/2}\sigma(x)$|Analytic; Exact Gradients|$\mathcal{O}(d)$ per candidate|Native; incorporates $\sigma_\epsilon^2$ into GP posterior|Sublinear Cumulative Regret Bounds|
|Thompson Sampling (TS)[cite: 7, 25]|$\arg\max_x \tilde{f}(x), \; \tilde{f} \sim \mathcal{GP}$|Continuous / Discrete path optimization|$\mathcal{O}(M_{\text{features}} \cdot d)$|Native; samples posterior paths with noise variance|Probability matching / Bayesian Bandit theory|
|Knowledge Gradient (KG)[cite: 5, 14]|$\mathbb{E}_n\left[\max_{x'} \mu_{n+1}(x')\right] - \mu_n^*$|Nested qMC; Envelope Theorem / IPA|$\mathcal{O}(M_{\text{outer}} M_{\text{inner}} d)$ (High)|Explicit; models expected shift in smoothed posterior mean|One-step Bayes-optimal for Simple Regret|
|Entropy Search (ES / PES)[cite: 16, 17]|$I(x; x^*)$ via EP approximations|Numerical approximation; EP updates|$\mathcal{O}(M_{\text{samples}} d^3)$ (Very High)|Native; integrates noise into predictive density|Mutual information over minimizer location|
|Max-value Entropy Search (MES)[cite: 6, 16]|$I(x; y^*)$ via Truncated Gaussians|Analytic differential entropy; Gumbel sampling|$\mathcal{O}(\vert{}M\vert{} \cdot d)$ (Moderate)|Native; Gaussian predictive likelihood includes noise|Mutual information over optimum value|
|Joint Entropy Search (JES)[cite: 33]|$I(x; (x^*, y^*))$ via standard conditioning|Path sampling + exact GP conditioning|$\mathcal{O}(\vert{}M\vert{} \cdot d)$ (Moderate)|Native; conditions jointly on noiseless extrema|Joint spatial-value mutual information|
|GIBBON[cite: 16, 35]|$\frac{1}{2}\log\vert C\vert + \sum_i \hat{\alpha}_{\text{MES}}(x_i)$|Closed-form Lower Bound; Determinant gradients|$\mathcal{O}(B^3 + B \cdot d)$ (Low for Batch)|Native; inherits MES noise formulation|Information-theoretic lower bound|

|Acquisition Function|Regret Minimization Focus|Batch Scaling Capability|Susceptibility to Vanishing Gradients|Tendency Toward Premature Exploitation|
|:---|:---|:---|:---|:---|
|Probability of Improvement (PI)[cite: 7, 11]|Simple Regret (Heuristic)|Poor; requires heuristic fantasies|Moderate; CDF tails drop to numerical zero|Severe; clusters excessively near current best|
|Expected Improvement (EI)[cite: 6, 11]|Simple Regret|Moderate; $q$-EI via qMC|Severe; vanishes when $z \lesssim -8$[cite: 19, 21]|Moderate; greedy when length scales are small|
|LogEI / LogNEI[cite: 18, 20]|Simple Regret|High; $q$-LogEI / $q$-LogNEI via qMC|None; analytically eliminated across domain|Low; maintains smooth exploratory gradient|
|GP-UCB[cite: 9, 11]|Cumulative Regret|Moderate; heuristic spatial penalization|Low; driven directly by standard deviation|Dependent on $\beta_t$; low with static high $\beta$[cite: 7]|
|Thompson Sampling (TS)[cite: 7, 25]|Cumulative Regret|Very High; independent sample paths|None; stochastic realizations across domain|Very Low; high stochasticity prevents stalling|
|Knowledge Gradient (KG)[cite: 11, 14]|Simple Regret (Optimal)|High ($q$-KG via IPA), but computationally heavy|Low; diffusive updates to mean surface|Very Low; considers global epistemic shifts|
|Entropy Search (ES / PES)[cite: 33, 34]|Simple Regret|Poor; intractable joint distribution over batches|Low; entropy changes cover wide regions|Very Low; purely informative criterion|
|Max-value Entropy Search (MES)[cite: 6, 38]|Simple Regret|Moderate; requires sequential fantasy rollouts|Low; truncated Gaussian entropy gradients|Low-Moderate; weak localization in multimodal surfaces|
|Joint Entropy Search (JES)[cite: 33]|Simple Regret|Moderate; batch fantasies via GP conditioning|Low; gradient anchored by $(x^*, y^*)$[cite: 33]|Very Low; jointly constrained spatial targets|
|GIBBON[cite: 16, 35]|Simple Regret|Exceptionally High; analytical batch determinant|Low; smooth analytical lower bound|Very Low; determinant explicitly forces spatial spread|

The practical convergence of Bayesian optimization depends on the interaction between surrogate accuracy, acquisition function behavior, and the numerical efficiency of auxiliary optimization. Optimizing an expensive black-box function $f(x)$ is replaced with a sequence of cheaper optimizations over the acquisition surface $\alpha(x)$. However, acquisition landscapes are frequently multimodal and feature narrow peaks surrounded by expansive, flat regions.

When canonical acquisition functions such as EI suffer from vanishing values, multi-start gradient-based optimizers like L-BFGS-B fail to locate promising basins of attraction unless initialized close to them. Under these conditions, algorithms fall back on near-random exploration, which degrades optimization in higher dimensions ($d > 10$). The LogEI family addresses this failure mode by maintaining well-behaved gradient signals across the entire domain, improving convergence without increasing sample complexity.

Improvement-based metrics, particularly Probability of Improvement, concentrate queries locally around the incumbent. In contrast, information-theoretic criteria and Knowledge Gradient can query regions with low predicted mean values if those points provide significant information about the global optimum. When evaluation budgets are severely limited ($N \le 20$), information-theoretic methods may expend valuable iterations mapping function boundaries to eliminate suboptimal modes rather than climbing the dominant local peak. Conversely, in larger budgets ($N \ge 100$), this non-myopic exploration helps avoid local traps that can stall improvement heuristics.

## Problem-Driven Selection Rationale and Decision Framework
Selecting an acquisition function requires matching problem characteristics—including noise structure, evaluation cost, parallelism, and dimensionality—with the mathematical properties of the acquisition criterion.

### Observation Noise Regimes
In deterministic computer-simulated environments, such as computational fluid dynamics and structural finite-element analyses, function values are evaluated without stochastic noise. In these settings, analytic Expected Improvement, computed via LogEI to prevent tail underflow, provides robust, parameter-free performance.

Laboratory wet-lab experiments, physical testing, and stochastic machine learning training runs introduce non-trivial observation noise. In these contexts, canonical EI degrades because setting the incumbent target $\tau$ to the maximum observed noisy sample artificially inflates exploration thresholds or rewards noisy outliers.

In noisy settings, practitioners should deploy $q$-LogNEI or Knowledge Gradient. KG handles noise robustly because it defines utility through the expected improvement in the integrated posterior mean surface rather than progress past a noisy point observation. When computational budget restricts the use of KG, $q$-LogNEI provides a scalable alternative by integrating over posterior incumbent uncertainty.

### Computational Evaluation Budgets and Overhead Limits
The relative computational cost of evaluating the objective function compared to optimizing the acquisition function should guide selection. In high-cost regimes where single evaluations require hours or days, such as physical chemistry experiments or complex finite-element simulations, the auxiliary runtime of the acquisition function is negligible. Here, maximizing sample efficiency is paramount. Practitioners should prioritize Knowledge Gradient or Joint Entropy Search, as their global information valuation justifies the multi-minute auxiliary optimization routines.

In moderate-to-low cost regimes where objective evaluations complete in seconds or a few minutes, such as the hyperparameter tuning of shallow models or algorithmic benchmarking, complex lookahead or expectation propagation approximations become a computational bottleneck. Under these conditions, LogEI, GIBBON, or GP-UCB are well-suited, computing in milliseconds to seconds while maintaining strong convergence characteristics.

### Batching and High-Throughput Parallelism
When experimental platforms evaluate $q$ configurations in parallel, acquisition functions must balance individual quality with batch diversity. For moderate batch sizes ($q \le 8$), $q$-LogNEI optimized via the reparameterization trick provides high performance and joint spatial coordination.

For larger synchronous batches ($q \ge 16$) or non-Euclidean design spaces, $q$-EI can struggle due to the cubic scaling of joint covariance factorizations. In this regime, GIBBON scales effectively by decoupling batch diversification into an analytic determinant penalty, circumventing the need for expensive fantasy evaluations. For distributed, asynchronous clusters where candidate suggestions must be generated on demand without batch synchronization, Gaussian Process Thompson Sampling provides an embarrassingly parallel mechanism with minimal coordination overhead.

### Search Space Dimensionality and Complex Landscapes
Standard global Bayesian optimization often degrades in high-dimensional spaces ($d > 20$) due to the curse of dimensionality and the flat geometry of acquisition surfaces. While structural strategies such as TuRBO restrict search to localized trust regions, the choice of acquisition function within those regions remains critical. Within local trust regions, LogEI and $q$-LogNEI prevent numerical underflow, maintaining actionable gradient trajectories toward local optima. Global information-theoretic methods can struggle computationally in high dimensions unless paired with dimensionality-reduction or localized descent-sequence formulations.

When low-fidelity approximations are available, Continuous-Fidelity Knowledge Gradient (cfKG) or misoKG optimize information gain per unit cost, adaptively deciding both the candidate location and the fidelity level to evaluate. In constrained environments where black-box constraints must be satisfied, constrained adaptations of LogEI (LogConstrainedEI) or information-theoretic formulations (MESMOC, CMES-IBO) incorporate constraint feasibility indicators directly into the acquisition surface. When mapping a Pareto frontier across competing objectives, Expected Hypervolume Improvement ($q$-LogEHVI) or Pareto-frontier entropy metrics (PFES, MESMO) provide balanced coverage across the trade-off surface.

|Problem Setting|Evaluation Noise|Parallelism / Batch Size (q)|Recommended Acquisition Function|Primary Technical Rationale|Practical Pitfalls to Avoid|
|:---|:---|:---|:---|:---|:---|
|Deterministic High-Fidelity Simulation[cite: 1, 3]|Noiseless ($\sigma_\epsilon^2 = 0$)|Sequential ($q = 1$)|LogEI[cite: 19, 20]|Analytic tractability, parameter-free balance, non-vanishing gradient guidance across flat spaces.|Using standard analytic EI, which risks underflow and optimization failure in flat regions.|
|Expensive Physical Testing / Wet-Lab Chemistry[cite: 1, 46]|Moderate to High ($\sigma_\epsilon^2 > 0$)|Sequential or Small Batch ($q \le 4$)|Knowledge Gradient (KG / $q$-KG)[cite: 1, 14]|One-step Bayes optimality for simple regret; values global improvement of the smoothed posterior mean surface.|Relying on classical EI, where noisy evaluations distort incumbent thresholds and mislead search.|
|High-Throughput Robotic Screening[cite: 35, 47]|Moderate Noise|Large Synchronous Batch ($q \ge 16$)|GIBBON[cite: 16, 35]|Analytical determinant lower bound enforces batch diversity without expensive joint rollouts.|Applying standard $q$-EI via qMC, which suffers from cubic Cholesky complexity as $q$ increases.|
|Asynchronous Distributed Cluster Tuning[cite: 7, 25]|Low to Moderate|Asynchronous Parallel Streams|GP Thompson Sampling (GP-TS)[cite: 7, 25]|Native parallelization via drawing independent posterior function paths across worker threads.|Using myopic deterministic functions without fantasy mechanisms, which causes worker query clustering.|
|Multi-Fidelity Engineering Design[cite: 28, 29]|Variable across tiers|Sequential or Small Batch|Continuous-Fidelity KG (cfKG / misoKG)[cite: 28, 29]|Evaluates marginal value of information per unit cost across continuous and discrete fidelity levels.|Employing standard single-fidelity heuristics weighted naively by cost, which leads to biased queries.|
|Constrained High-Dimensional Tuning[cite: 10, 20]|Low to Moderate|Batch ($q \ge 2$)|$q$-LogConstrainedEI / TuRBO + LogNEI[cite: 10, 20]|Maintains numerically stable gradients across constrained boundaries without tail underflow.|Using unconstrained heuristics with penalty functions, which create artificial discontinuities in surrogate models.|
|Multi-Objective Frontier Mapping[cite: 34, 38]|Low Noise|Small Batch ($q \le 4$)|$q$-LogEHVI / JES-MO[cite: 20, 49]|Jointly optimizes hypervolume coverage along the Pareto frontier with stable logarithmic gradients.|Scalarizing multiple objectives into a single sum, which fails to capture non-convex Pareto fronts.|

## Synthesis and Strategic Outlook
Acquisition functions translate the uncertainty of probabilistic surrogate models into actionable decision rules for black-box optimization. The field has evolved from early heuristic formulations, such as Probability of Improvement and canonical Expected Improvement, toward mathematically grounded frameworks: decision-theoretic lookahead policies represented by Knowledge Gradient, information-theoretic criteria including MES, JES, and GIBBON, and numerically stabilized formulations like LogEI.

For multi-fidelity search spaces, Continuous-Fidelity Knowledge Gradient and misoKG remain the primary choices for allocating budget across variable cost tiers. When running large synchronous batches ($q \ge 16$), GIBBON offers efficient batch diversification through its analytic determinant lower bound. In asynchronous distributed systems, Gaussian Process Thompson Sampling enables continuous querying across parallel worker streams with negligible coordination overhead. Under high observation noise, $q$-LogNEI and Knowledge Gradient provide robust convergence by marginalizing over incumbent uncertainty or tracking posterior mean shifts. Finally, in standard sequential or small-batch regimes, expensive physical experiments benefit most from the global information valuations of Joint Entropy Search or Knowledge Gradient, whereas fast computational evaluations are effectively served by LogEI and $q$-LogEI.

This methodological evolution reflects a clear theoretical distinction between cumulative regret minimization, which prioritizes conservative exploration in bandit settings, and simple regret minimization, which drives discovery in Bayesian optimization. Concurrently, advances in logarithmic reformulations highlight the vital role of numerical stability in auxiliary optimization, ensuring that acquisition policies perform reliably across complex parameter spaces. Selecting an effective acquisition function requires balancing these theoretical foundations against computational constraints, matching the utility model to the noise characteristics, budget limits, and parallel architecture of the application domain.

## Works cited

1. A Tutorial on Bayesian Optimization | Request PDF - ResearchGate, <https://www.researchgate.net/publication/326290370_A_Tutorial_on_Bayesian_Optimization>
2. bayesoptbook.pdf, <https://bayesoptbook.com/book/bayesoptbook.pdf>
3. Bayesian Optimization - ResearchGate, <https://www.researchgate.net/publication/367411651_Bayesian_Optimization>
4. Pareto-efficient Acquisition Functions for Cost-Aware Bayesian, <https://meta-learn.github.io/2020/papers/10_paper.pdf>
5. A tutorial on bayesian optimization - arXiv, <https://arxiv.org/pdf/1807.02811>
6. Joint Entropy Search for Maximally-Informed Bayesian Optimization, <https://scispace.com/pdf/joint-entropy-search-for-maximally-informed-bayesian-13ghenj0.pdf>
7. Exploring Bayesian Optimization - Distill.pub, <https://distill.pub/2020/bayesian-optimization/>
8. A Unified Framework for Entropy Search and Expected Improvement, <https://arxiv.org/html/2501.18756v1>
9. High Dimensional Bayesian Optimization with Elastic Gaussian, <http://proceedings.mlr.press/v70/rana17a/rana17a.pdf>
10. Unleashing the Potential of Acquisition Functions in High, <https://eprints.whiterose.ac.uk/id/eprint/208039/1/1663_unleashing_the_potential_of_ac.pdf>
11. On the Finite-Time Performance of the Knowledge Gradient Algorithm, <https://proceedings.mlr.press/v162/li22f/li22f.pdf>
12. My model-centric view of Bayesian optimization - Austin Tripp, <https://www.austintripp.ca/blog/2026-01-25-model-centric-bo/>
13. Cost-aware Stopping for Bayesian Optimization - arXiv, <https://arxiv.org/html/2507.12453v3>
14. The Parallel Knowledge Gradient Method for Batch Bayesian ... - arXiv, <https://arxiv.org/pdf/1606.04414>
15. Minimum Regret Search for Single- and Multi-Task Optimization - arXiv, <https://arxiv.org/html/1602.01064v3>
16. GIBBON: General-purpose Information-Based Bayesian OptimisatioN, <https://jmlr.org/papers/volume22/21-0120/21-0120.pdf>
17. Bayesian Optimization, Part 2: Acquisition Functions, <https://blog.quipu-strands.com/bayesopt_2_acq_fns>
18. Unexpected Improvements to Expected Improvement for Bayesian, <https://proceedings.neurips.cc/paper/2023/hash/419f72cbd568ad62183f8132a3605a2a-Abstract-Conference.html>
19. Unexpected Improvements to Expected Improvement for Bayesian, <https://arxiv.org/html/2310.20708v2>
20. Unexpected Improvements to Expected Improvement for Bayesian, <https://openreview.net/forum?id=1vyAG6j9PE&noteId=RY0KEJ2zCi>
21. Unexpected Improvements to Expected Improvement for Bayesian, <https://liner.com/review/unexpected-improvements-to-expected-improvement-for-bayesian-optimization>
22. botorch.acquisition, <https://botorch.readthedocs.io/en/stable/acquisition.html>
23. Unexpected Improvements to Expected Improvement for Bayesian, <https://arxiv.org/html/2310.20708v3>
24. Randomized Gaussian Process Upper Confidence Bound with, <https://proceedings.mlr.press/v202/takeno23a/takeno23a.pdf>
25. (PDF) Optimizing Posterior Samples for Bayesian Optimization via, <https://www.researchgate.net/publication/392100777_Optimizing_Posterior_Samples_for_Bayesian_Optimization_via_Rootfinding>
26. local entropy search over descent sequences - ICLR Proceedings, <https://proceedings.iclr.cc/paper_files/paper/2026/file/1b3035f142d6abc301fb0476151314b5-Paper-Conference.pdf>
27. Knowledge Gradient: Capturing Value of Information in Iterative, <https://www.mdpi.com/2227-7390/10/23/4527>
28. Multi-Information Source Optimization - NIPS, <http://papers.neurips.cc/paper/7016-multi-information-source-optimization.pdf>
29. Continuous-Fidelity Bayesian Optimization with Knowledge Gradient, <https://bayesopt.github.io/papers/2017/20.pdf>
30. Bayesian Optimization with Gradients - NIPS, <https://papers.nips.cc/paper/2017/file/64a08e5f1e6c39faeb90108c430eb120-Paper.pdf>
31. Practical Two-Step Lookahead Bayesian Optimization - NIPS, <http://papers.neurips.cc/paper/9174-practical-two-step-lookahead-bayesian-optimization.pdf>
32. Information-theoretic acquisition functions - BoTorch, <https://botorch.org/docs/tutorials/information_theoretic_acquisition_functions>
33. Joint Entropy Search for Maximally-Informed Bayesian Optimization, <https://openreview.net/pdf?id=4R5x8no2Ts->
34. Multi-objective Bayesian Optimization using Pareto-frontier Entropy, <http://proceedings.mlr.press/v119/suzuki20a/suzuki20a.pdf>
35. The GIBBON acquisition function for efficient batch entropy search, <https://archive.botorch.org/v/0.8.5/tutorials/GIBBON_for_efficient_batch_entropy_search>
36. Max-value Entropy Search for Multi-Objective Bayesian Optimization, <https://arxiv.org/pdf/2009.01721>
37. Robot Learning with Crash Constraints - arXiv, <https://arxiv.org/html/2010.08669v3>
38. Max-value Entropy Search for Multi-Objective Bayesian Optimization, <http://papers.neurips.cc/paper/8997-max-value-entropy-search-for-multi-objective-bayesian-optimization.pdf>
39. GIBBON: General-purpose Information-Based Bayesian OptimisatioN, <https://arxiv.org/abs/2102.03324>
40. The GIBBON acquisition function for efficient batch entropy search, <https://botorch.org/docs/tutorials/GIBBON_for_efficient_batch_entropy_search>
41. arXiv:2404.17997v1 [cs.LG] 27 Apr 2024, <https://arxiv.org/pdf/2404.17997>
42. A Simple and Efficient Approach to Batch Bayesian Optimization, <https://arxiv.org/html/2411.16206v2>
43. UC San Diego Electronic Theses and Dissertations - eScholarship.org, <https://escholarship.org/content/qt26p4w53f/qt26p4w53f.pdf>
44. Bayesian optimization - Wikipedia, <https://en.wikipedia.org/wiki/Bayesian_optimization>
45. FunBO: Discovering Acquisition Functions for Bayesian Optimization, <https://icml.cc/virtual/2025/poster/44948>
46. Bayesian Optimization of Genetic Algorithm Hyperparameters in a, <https://arxiv.org/html/2607.07289v1>
47. Optimizing Active Learning for Chemical Space Exploration, <http://theochemtek.com/posts/optimizing-active-learning-for-chemical-space-exploration-strategies-for-enhanced-model-performance-in-drug-discovery>
48. Constrained Max-value Entropy Search via Information Lower Bound, <https://proceedings.mlr.press/v162/takeno22a/takeno22a.pdf>
49. Self-Correcting Bayesian Optimization through Bayesian Active, <https://arxiv.org/html/2304.11005v3>
