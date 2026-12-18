# M07 — Stochastic methods

## M07A — From simulation to decision

- [Open the notebook](M07A-Stochastic-Methods-from-Simulation-to-Decision.ipynb)
- [Open in Google Colab](https://colab.research.google.com/github/tulip-lab/pattern-classification-lab/blob/develop/M07-Stochastic-Methods/M07A-Stochastic-Methods-from-Simulation-to-Decision.ipynb)
- Alignment: CLO2, CLO3
- Duration: approximately 3 hours, or two shorter practicals at the MCMC–GP bridge
- Review status: executable candidate; licensing recorded; publication pending

One synthetic Airport arrivals case carries learners from Monte Carlo risk
estimation through Metropolis–Hastings, Gibbs sampling, chain diagnostics, and
a predictive capacity decision, using the same Poisson model, threshold
(11,000 trips) and teaching posteriors as lecture M07 Sections 1–3. An optional
extension fits synthetic weekday and weekend rates with a two-dimensional
Metropolis sampler, checks it against a grid and runs a posterior predictive
check. As in the lecture, the
lab then switches to a synthetic smart-greenhouse case for Gaussian-process
regression, GP temporal forecasting, and Bayesian optimisation. Each method
adds evidence to the same decision ledger.

Prerequisites are random variables, Poisson and Normal distributions, conditional
probability, means and variances, basic Python/NumPy, and reading a line chart.
The guided path uses deterministic synthetic data and requires no download.

Legacy migration candidates:

- [Resampling and Simulation](https://github.com/tulip-lab/flip01/blob/master/F1A-13-ResamplingAndSimulation.ipynb)
- [MCMC](https://github.com/tulip-lab/flip01/blob/master/F1A-14-MCMC.ipynb)
- [Auxiliary-variable MCMC](https://github.com/tulip-lab/flip01/blob/master/F1A-15-AuxiliaryVariableMCMC.ipynb)

These legacy links remain migration references only. M07A is a newly authored
reconstruction and does not copy legacy cells, outputs, datasets, or dependency
files.
