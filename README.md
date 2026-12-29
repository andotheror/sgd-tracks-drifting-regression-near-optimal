# SGD Tracks a Drifting Regression Within a Factor 4/e of Optimal

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/sgd-tracks-a-drifting-regression-within-a-factor-4-e-of-optimal.html) | [DOI](https://doi.org/10.5281/zenodo.25756820)

How much accuracy does stochastic gradient descent lose when it follows a drifting linear model?

For isotropic features in high dimension at most a factor 4/e ≈ 1.47 compared with any algorithm. The d parameters perform a random walk, and v is the drift during d examples relative to the noise variance. The steady-state excess risk of the optimal learner, the Kalman filter, tends to e^h/(1−h) − 1 times the noise variance with h = (√(v²+16v) − v)/8. For SGD with the best constant step size it is (v + √(v²+4v))/2. Momentum and averaging with fixed coefficients do not help.

Keywords: stochastic gradient descent, concept drift, online learning, Kalman filter, drifting linear regression, adaptive filtering, preconditioning, momentum, iterate averaging, random matrix theory, minimax risk, tracking

The [first release](main_old_2026-12-27.pdf) of December 27, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25706336)).
