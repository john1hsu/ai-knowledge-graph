---
id: kt:trust-region-policy-optimization
type: Algorithm
title: Trust region policy optimization
aliases: [TRPO]
domain: reinforcement-learning
summary: >-
  An on-policy policy-gradient algorithm that improves a policy by maximizing an importance-weighted surrogate
  advantage subject to a limit on the average KL divergence between the new and old policies, solved with
  conjugate gradient and a backtracking line search.
maturity: established
broader: [kt:policy-gradient]
related: [kt:actor-critic, kt:policy-iteration, kt:generalized-advantage-estimation, kt:deep-reinforcement-learning-from-human-preferences]
relations:
  - {predicate: createdBy, object: kt:uc-berkeley}
  - {predicate: basedOn, object: kt:natural-policy-gradient}
  - {predicate: supersededBy, object: kt:proximal-policy-optimization}
  - {predicate: evaluatedOn, object: kt:arcade-learning-environment}
sources:
  - id: s1
    title: "Trust Region Policy Optimization"
    publisher: ICML 2015, PMLR vol. 37, pp. 1889-1897 (Schulman, Levine, Abbeel, Jordan and Moritz)
    url: https://proceedings.mlr.press/v37/schulman15.html
    type: peer-reviewed
    accessed: 2026-12-03
  - id: s2
    title: "Trust Region Policy Optimization (arXiv 1502.05477, full text)"
    publisher: Schulman, Levine, Moritz, Jordan and Abbeel (UC Berkeley), arXiv, 2015 (v5 2017)
    url: https://arxiv.org/abs/1502.05477
    type: primary
    accessed: 2026-12-03
  - id: s3
    title: "Trust Region Policy Optimization (ar5iv HTML rendering)"
    publisher: ar5iv rendering of arXiv 1502.05477
    url: https://ar5iv.arxiv.org/html/1502.05477
    type: primary
    accessed: 2026-12-03
  - id: s4
    title: "Spinning Up in Deep RL: Trust Region Policy Optimization"
    publisher: OpenAI
    url: https://spinningup.openai.com/en/latest/algorithms/trpo.html
    type: lab-research
    accessed: 2026-12-03
  - id: s5
    title: "A Natural Policy Gradient"
    publisher: NIPS 2001, Advances in Neural Information Processing Systems 14 (Sham M. Kakade)
    url: https://papers.nips.cc/paper/2073-a-natural-policy-gradient
    type: peer-reviewed
    accessed: 2026-12-03
created: 2026-12-03
---

# Trust region policy optimization

Trust region policy optimization (TRPO) is a policy-gradient reinforcement learning algorithm that updates a stochastic policy by taking the largest step that improves a surrogate objective while keeping the new policy within a fixed KL-divergence "trust region" of the old one.[^s4] It was introduced by John Schulman, Sergey Levine, Philipp Moritz, Michael Jordan and Pieter Abbeel of UC Berkeley, posted to arXiv in February 2015 and published at ICML 2015.[^s1][^s2] The authors presented it as a practical approximation of a procedure with guaranteed monotonic improvement that scales to large nonlinear policies such as neural networks.[^s1]

## Theory: guaranteed improvement

The paper starts from an identity expressing a new policy's expected discounted return as the old policy's return plus the new policy's expected advantage under the old policy's advantage function.[^s3] Replacing the new policy's state distribution with the old one gives a local surrogate objective L. Theorem 1 bounds the true return from below by L minus a penalty proportional to the maximum KL divergence between the two policies, with coefficient C = 4εγ/(1−γ)², where ε is the largest absolute advantage and γ the discount.[^s3] Maximizing this lower bound at every iteration is a minorization-maximization scheme that can never make the policy worse.[^s3]

## The practical algorithm

The theoretical penalty forces very small steps, so the authors swapped it for a hard constraint and then relaxed the per-state maximum KL into the average KL over visited states, bounded by a constant δ.[^s3] Each update therefore solves: maximize the expected importance-weighted advantage, the ratio of new to old action probabilities times the advantage, subject to the average KL being at most δ.[^s4] A linear approximation of the objective and a quadratic approximation of the KL give an analytic step of size √(2δ / gᵀH⁻¹g) in the direction H⁻¹g, where g is the policy gradient and H the Hessian of the average KL (the Fisher information matrix).[^s4]

Because H is too large to form for a neural network, TRPO solves Hx = g by conjugate gradient using only Hessian-vector products, then shrinks the step with a backtracking line search until the KL limit holds and the surrogate improves.[^s4][^s3] The authors found the line search essential: without it the method occasionally took steps large enough to wreck performance.[^s3] The paper offers two ways to estimate the objective: "single path," which samples ordinary trajectories and works on physical systems, and "vine," which branches several rollouts from chosen states and gives lower variance but requires a simulator that can reset to arbitrary states.[^s3] OpenAI's reference implementation defaults to δ = 0.01, 10 conjugate-gradient iterations and a backtracking coefficient of 0.8, and supports discrete and continuous actions.[^s4]

## Results and limitations

In the 2015 experiments, TRPO learned simulated swimming, hopping and walking gaits in MuJoCo using one KL limit (δ = 0.01) throughout, while a fixed-step natural gradient succeeded only on the easier tasks and derivative-free methods such as CEM and CMA lagged on larger problems.[^s3][^s1] It also played seven Atari games from raw pixels with a 33,500-parameter convolutional policy; each TRPO run was performed once, and 500 iterations took about 30 hours on a 16-core machine.[^s3] TRPO is on-policy, so every update needs fresh samples from the current policy, and each update requires Hessian-vector products, conjugate-gradient iterations and a line search on top of the ordinary gradient.[^s4] The vine estimator's lower variance comes at the price of many more simulator calls and state resets.[^s3] The paper itself notes that its practical algorithm departs from the theory that motivates it, so the monotonic-improvement guarantee does not formally hold for TRPO as run.[^s1]

## Connections

TRPO is a refinement of the policy-gradient family (broader). It builds on Sham Kakade's natural policy gradient, which uses the geometry of the policy's parameter space to choose a steepest-ascent direction; TRPO's paper shows natural gradient as the special case of a linear objective and quadratic KL without the enforced constraint.[^s5][^s3] It is related to policy iteration, which the authors describe as a limiting case of the same framework, and to actor-critic methods and generalized advantage estimation, which supply the value baseline and advantage estimates in practical implementations.[^s3][^s4] Its Atari evaluation used games from the Arcade Learning Environment.[^s3] In this graph it is superseded by proximal policy optimization, a simpler first-order method from the same lead author, and it is linked to deep reinforcement learning from human preferences, which used TRPO for its simulated-robotics experiments.

## Sources
[^s1]: Schulman, Levine, Abbeel, Jordan and Moritz, "Trust Region Policy Optimization", ICML 2015, PMLR 37:1889-1897. https://proceedings.mlr.press/v37/schulman15.html (accessed 2026-12-03)
[^s2]: Schulman et al., "Trust Region Policy Optimization", arXiv 1502.05477. https://arxiv.org/abs/1502.05477 (accessed 2026-12-03)
[^s3]: Schulman et al., "Trust Region Policy Optimization", ar5iv HTML rendering. https://ar5iv.arxiv.org/html/1502.05477 (accessed 2026-12-03)
[^s4]: OpenAI, "Spinning Up in Deep RL: Trust Region Policy Optimization". https://spinningup.openai.com/en/latest/algorithms/trpo.html (accessed 2026-12-03)
[^s5]: Kakade, "A Natural Policy Gradient", NIPS 2001. https://papers.nips.cc/paper/2073-a-natural-policy-gradient (accessed 2026-12-03)
