# The relaxation time of softly reflected Brownian queues in tandem

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.25566205](https://doi.org/10.5281/zenodo.25566205) (all versions).

Yitzchak Shmalo

The paper studies the d-dimensional diffusion

    dX_i = dB_i + (μ_i + u(X_i) - u(X_{i-1})) dt,   i = 1, ..., d,

in which a decreasing force u replaces the reflection of d Brownian queues in tandem. W. Tang
([Exponential ergodicity and convergence for generalized reflected Brownian motion](https://arxiv.org/abs/1806.03755),
Conjecture 1.5) conjectured that its distance to equilibrium in total variation decays at an exponential rate of order 1/d.

- For u(x) = e^{-βx} g(x) with g nonincreasing and bounded above and below, any nondegenerate covariance matrix and all sums
  μ_1 + ... + μ_j negative, the paper gives an explicit rate and upper bounds for the best rate. The rate stays bounded below as
  d grows when the drifts are bounded away from 0 and the covariance matrix is bounded. It is of order exactly 1/d when only the
  first queue has a drift.
- For u(x) = e^{-x}, independent standard noises and all drifts equal to -1, the process started from 0 needs a time of order log d
  to come close to equilibrium.
- For decreasing forces with a slope condition the rate is at least λ/d for any nondegenerate noise, and at least λ for independent
  noises, where λ depends only on the force, the smallest drift and the largest variance.

Forces that increase on part of the half-line, which Tang's assumptions allow, are not covered. They are the first of the open
problems in Section 7.

The paper is `paper/main.pdf`, with source `paper/main.tex`.
