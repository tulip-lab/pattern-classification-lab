# M07 — Stochastic methods

## M07A — From simulation to decision

- [Open the notebook](M07A-Stochastic-Methods-from-Simulation-to-Decision.ipynb)
- [Open in Google Colab](https://colab.research.google.com/github/tulip-lab/pattern-classification-lab/blob/develop/M07-Stochastic-Methods/M07A-Stochastic-Methods-from-Simulation-to-Decision.ipynb)
- Alignment: CLO2, CLO3
- Duration: approximately 3 hours, or two shorter practicals at the MCMC–GP bridge
- Reproduction: run from the setup cell with NumPy and Matplotlib. The six `weekly-replay` cells reproduce the weekly experiment independently of §§1–5. The optional §10 uses scikit-learn and the setup and §6 helpers.

One synthetic airport connects two decisions. In §§1–5 estimate overload risk,
compare independent draws with Metropolis chains and decide whether to add
capacity. In §6 forecast seven daily arrival counts from eight synthetic
weeks, compare kernels and report pointwise prediction intervals and risks.
In §7 use joint weekly draws to allocate extra capacity between weekdays
and weekends. Compare EI, UCB, greedy and random search with three common
starts and five additional evaluations. Record trial four and the best
tested plan before checking the full grid and a fresh simulation batch.
Compare the first trial to reach each recommendation with mean grid gaps
over 100 matched starts. Report the paired cost difference and its MCSE.
Contrast the original start with the selected (12, 43, 98) counterexample.
Skip the §7 extension for a quick run or use its 2,000 cached-grid replays
to examine paired uncertainty at 100, 500 and 2,000 starts.

The optional exercises cover weekday effects, forecasting queue times (§8)
and transferring the decision process to hospital planning (§9). In §10 tune an SVM
on synthetic data. Keep the same validation folds across 20 trials and
evaluate the locked model once on the test set. Retain
the seed, uncertainty estimates, diagnostic plots, trial history, decisions
and limitations in your evidence ledger.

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
