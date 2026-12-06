# Theoretical physics and applied probability

**English** · [简体中文](https://github.com/R1kieL/R1kieL/blob/main/README.zh-CN.md)

Current projects ask how restarting changes the time needed to find a target, when random pulses drive a signal across a threshold, and what correlations reveal about irreversibility or hidden lattice order.

The manuscripts are unsigned and were developed with OpenAI Codex. Each entry pairs a versioned paper with the calculation that tests it. The badges link to numerical checks and paper builds on the default branch. Independent human peer review remains open.

## Search and threshold crossing

**[One clock for an unknown target distance](https://github.com/R1kieL/brownian-renewal-resetting)**<br>
For one-dimensional Brownian search with independent renewal timeouts, one clock guarantees a mean search time at most $4x^2/D$ for every target distance $x$ above a specified lower bound. The constant 4 is sharp. Time integrals and a spatial-kernel calculation test explicit clocks.

[Paper · v0.1](https://github.com/R1kieL/brownian-renewal-resetting/blob/v0.1/output/pdf/robust_resetting.pdf) · [Kernel and clock checks](https://github.com/R1kieL/brownian-renewal-resetting/blob/v0.1/verify_resetting.py) · [![Build status for one clock for an unknown target distance](https://github.com/R1kieL/brownian-renewal-resetting/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/brownian-renewal-resetting/actions/workflows/reproduce.yml?query=branch%3Amain)

**[Restarting a team of Brownian searchers](https://github.com/R1kieL/collective-brownian-sharp-restart)**<br>
Every finite team has a unique optimal restart period. With 50 searchers the optimal restart saves about 7.36 × 10⁻²³ of the mean search time under free diffusion. A positive tail integral resolves gains too small for ordinary subtraction.

[Paper · v0.2](https://github.com/R1kieL/collective-brownian-sharp-restart/blob/v0.2/output/pdf/collective_restart.pdf) · [High-precision checks](https://github.com/R1kieL/collective-brownian-sharp-restart/blob/v0.2/verify.py) · [![Build status for restarting a team of brownian searchers](https://github.com/R1kieL/collective-brownian-sharp-restart/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/collective-brownian-sharp-restart/actions/workflows/reproduce.yml?query=branch%3Amain)

**[Threshold crossing by two-stage pulses](https://github.com/R1kieL/erlang-renewal-shot-noise)**<br>
For exponentially decaying shot noise with Erlang-2 pulses and independent renewal gaps, two series give the joint transform of crossing time, pulse count and overshoot. A direct recursion and 600,000 simulated paths test the calculation.

[Paper · v0.1](https://github.com/R1kieL/erlang-renewal-shot-noise/blob/v0.1/output/pdf/erlang_passage.pdf) · [Recursion and simulation](https://github.com/R1kieL/erlang-renewal-shot-noise/blob/v0.1/verify.py) · [![Build status for threshold crossing by two-stage pulses](https://github.com/R1kieL/erlang-renewal-shot-noise/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/erlang-renewal-shot-noise/actions/workflows/reproduce.yml?query=branch%3Amain)

## Collective resetting in active matter

**[A vacant ballistic front](https://github.com/R1kieL/run-and-tumble-front-vacancies)**<br>
An external clock resets a gas of run-and-tumble particles. Conditional on an empty right front, the median gap grows with population for stretched-exponential clock exponents below ½ and shrinks above ½. A propagator calculation and simulated gases check the predictions.

[Paper · v0.1](https://github.com/R1kieL/run-and-tumble-front-vacancies/blob/v0.1/output/pdf/front_vacancies.pdf) · [Propagator and trajectory checks](https://github.com/R1kieL/run-and-tumble-front-vacancies/blob/v0.1/verify.py) · [![Build status for a vacant ballistic front](https://github.com/R1kieL/run-and-tumble-front-vacancies/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/run-and-tumble-front-vacancies/actions/workflows/reproduce.yml?query=branch%3Amain)

**[When the first wall hit resets the gas](https://github.com/R1kieL/first-passage-resetting-telegraph-gas)**<br>
With at least three particles the gas has a stationary distribution. As population grows at fixed wall distance, the leader approaches a uniform position between origin and wall. When the wall distance grows logarithmically with population, the limiting law depends on the coefficient of that growth. Simulated cycles test the finite-population distribution.

[Paper · v0.1](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/blob/v0.1/output/pdf/stationary_leader.pdf) · [Stationary occupation checks](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/blob/v0.1/verify.py) · [![Build status for when the first wall hit resets the gas](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/first-passage-resetting-telegraph-gas/actions/workflows/reproduce.yml?query=branch%3Amain)

## Correlations, irreversibility and hidden order

**[Irreversibility at finite observation lag](https://github.com/R1kieL/finite-lag-correlation-asymmetry)**<br>
For stationary finite-state Markov jump processes, the manuscript derives the cycle-affinity bound on correlation asymmetry at every positive lag with nonzero normalization. Exact rational bounds on a five-state ring also show how a sampled cycle can exceed the microscopic affinity.

[Paper · v0.2](https://github.com/R1kieL/finite-lag-correlation-asymmetry/blob/v0.2/output/pdf/finite_lag.pdf) · [Ring certificates and network checks](https://github.com/R1kieL/finite-lag-correlation-asymmetry/blob/v0.2/verify.py) · [![Build status for irreversibility at finite observation lag](https://github.com/R1kieL/finite-lag-correlation-asymmetry/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/finite-lag-correlation-asymmetry/actions/workflows/reproduce.yml?query=branch%3Amain)

**[Detecting a randomly displaced lattice](https://github.com/R1kieL/higher-order-lattice-cloaking)**<br>
For a randomly shifted Bravais lattice with independent, identically distributed site displacements, the displacement spectrum determines the first order at which a persistent periodic correlation appears. A worked chain first reveals its lattice at order fourteen. The optimal unrestricted displacement cost on a triangular lattice remains open.

[Paper · v0.2](https://github.com/R1kieL/higher-order-lattice-cloaking/blob/v0.2/output/pdf/lattice_cloaking.pdf) · [Finite-ring counts and integral checks](https://github.com/R1kieL/higher-order-lattice-cloaking/blob/v0.2/verify.py) · [![Build status for detecting a randomly displaced lattice](https://github.com/R1kieL/higher-order-lattice-cloaking/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/higher-order-lattice-cloaking/actions/workflows/reproduce.yml?query=branch%3Amain)

## Citing the work

For a manuscript, each repository gives a title-first reference and an importable `CITATION.bib` pointing to the tagged PDF. For its verification code, **Cite this repository** provides a versioned software citation. The manuscripts and original figures carry CC BY 4.0, and the Python code carries MIT.
