# Bayesian Multilevel Modelling

Bayesian multilevel (mixed-effects) models fit in R using brms, applied to the
Student Performance dataset, with random intercepts to account for group-level variation.

## Approach
- Weakly informative priors (Gelman-style)
- Prior sensitivity analysis via powerscale_sensitivity()
- Posterior predictive checks
- K-fold cross-validation with elpd model comparison
- Convergence diagnostics (Rhat, effective sample size)

## Tech
R, brms, Stan
