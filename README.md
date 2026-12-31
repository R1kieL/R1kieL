# Theoretical physics and applied probability

**English** · [简体中文](https://github.com/R1kieL/R1kieL/blob/main/README.zh-CN.md)

How many hidden states does a molecular clock need? When should a Brownian particle turn back? How can every quantum measurement sum miss a target while the average trace hits it? These working papers explore stochastic thermodynamics, quantum physics and applied probability through examples you can check.

<p align="center">
<a href="https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/reading/output/pdf/guide.pdf" title="An eleven-state clock · Illustrated guide"><img src="https://raw.githubusercontent.com/R1kieL/markov-ring-coherence/v0.1/reading/frontispiece.svg" alt="An eleven-state clock" width="31%"></a>
<a href="https://github.com/R1kieL/spatial-reset-search/blob/v0.1/reading/output/pdf/guide.pdf" title="A search with returns · Illustrated guide"><img src="https://raw.githubusercontent.com/R1kieL/spatial-reset-search/v0.1/reading/frontispiece.svg" alt="A search with returns" width="31%"></a>
<a href="https://r1kiel.github.io/cycle-current-synthesis/" title="What can one current reveal? · Interactive guide"><img src="https://raw.githubusercontent.com/R1kieL/R1kieL/main/plates/winding-current.svg" alt="Winding currents and hidden states" width="31%"></a>
<br>
<a href="https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/reading/output/pdf/guide.pdf" title="A star of five spins · Illustrated guide"><img src="https://raw.githubusercontent.com/R1kieL/qubit-star-entanglement/v0.1/reading/frontispiece.svg" alt="A star of five spins" width="31%"></a>
<a href="https://github.com/R1kieL/record-reset-search/blob/v0.1/reading/output/pdf/guide.pdf" title="A record and a retreat · Illustrated guide"><img src="https://raw.githubusercontent.com/R1kieL/record-reset-search/v0.1/reading/frontispiece.svg" alt="A record and a retreat" width="31%"></a>
<a href="https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/reading/output/pdf/guide.pdf" title="The eighth moment · Illustrated guide"><img src="https://raw.githubusercontent.com/R1kieL/higher-order-unbiased-measurements/v0.1/reading/frontispiece.svg" alt="The eighth moment" width="31%"></a>
</p>

**Select a plate to open its guide.** The experiments below follow the same order. All six also work offline after download.

**Try online** · [Clock](https://r1kiel.github.io/markov-ring-coherence/) · [Spatial resetting](https://r1kiel.github.io/spatial-reset-search/) · [Winding current](https://r1kiel.github.io/cycle-current-synthesis/) · [Spin star](https://r1kiel.github.io/qubit-star-entanglement/) · [Record search](https://r1kiel.github.io/record-reset-search/) · [Eighth moment](https://r1kiel.github.io/higher-order-unbiased-measurements/)

The manuscripts are unsigned and were developed with OpenAI Codex. Each entry pairs a versioned paper with the calculation that tests it. The badges link to numerical checks and paper builds on the default branch. Independent human peer review remains open.

## Currents, clocks and entropy first passage on a ring

**[How small can a molecular clock be?](https://github.com/R1kieL/markov-ring-coherence)** · [11-page guide](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/reading/output/pdf/guide.pdf) · [Run online](https://r1kiel.github.io/markov-ring-coherence/)<br>
On a bidirectional Markov ring the slowest nonstationary pair $-1\pm2i$ requires at least seven states. An entropy production budget of five raises the minimum to eleven. The cost follows a different law when the angular frequency falls below the decay rate.

[Coherence bound](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/output/pdf/coherence.pdf) · [Fixed size](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/output/pdf/finite.pdf) · [Weak oscillations](https://github.com/R1kieL/markov-ring-coherence/blob/v0.1/output/pdf/low.pdf) · [Offline HTML](https://github.com/R1kieL/markov-ring-coherence/releases/download/v0.1/experiment.html) · [Reproduce](https://github.com/R1kieL/markov-ring-coherence/blob/main/reading/reproduce.md) · [v0.1 · Files](https://github.com/R1kieL/markov-ring-coherence/releases/tag/v0.1) · [![Reproduction checks for markov-ring-coherence](https://github.com/R1kieL/markov-ring-coherence/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/markov-ring-coherence/actions/workflows/reproduce.yml?query=branch%3Amain)

---

**[Which current fluctuations can one bare ring produce?](https://github.com/R1kieL/ring-winding-cumulants)**<br>
The first paper gives the convex hull and sign thresholds for bidirectional Markov rings. The second determines the exact attainable region. For long-time winding cumulant rates $C_j$, the supremum of $C_4/C_2$ at $C_3/C_1=0$ is about 0.04196136. Only two boundary points occur at finite positive rates.

[Exact region · v0.2](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.2/boundary/output/pdf/region.pdf) · [Hull and thresholds · v0.1](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.1/output/pdf/winding.pdf) · [Exact decisions](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.2/boundary/exact.py) · [Threshold checks](https://github.com/R1kieL/ring-winding-cumulants/blob/v0.1/verify.py) · [![Reproduction checks for ring-winding-cumulants](https://github.com/R1kieL/ring-winding-cumulants/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/ring-winding-cumulants/actions/workflows/reproduce.yml?query=branch%3Amain)

---

**[One current, three questions](https://github.com/R1kieL/cycle-current-synthesis)** · [Interactive guide](https://r1kiel.github.io/cycle-current-synthesis/) · [8-page illustrated guide](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/output/pdf/guide.pdf) · [Topic downloads](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3.2) · [Reproduce the examples](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/reproduce.md) · [![Reproduction checks for cycle-current-synthesis](https://github.com/R1kieL/cycle-current-synthesis/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/cycle-current-synthesis/actions/workflows/reproduce.yml?query=branch%3Amain)

**[How few states can produce the current?](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/size.md)**<br>
A longer ring can use fewer states overall. For one set of four cumulants, the shortest feasible ring needs 42 sites and 29 extra states. A ring with 46 sites and 12 leaves brings the total down to 58. In a separate example a limit on escape rates raises the minimum from five to seven.

[Ring length and affinity](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/output/pdf/synthesis.pdf) · [Minimum total](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.2/minimum/output/pdf/minimum.pdf) · [Fixed affinity](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/fixed.pdf) · [Size ZIP](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.2/size.zip)

**[Can two different networks look identical?](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/topology.md)**<br>
A six-state network with two cycles and a seven-state network with one cycle give the same law for all observed crossing times and signs in every stationary window. Each is minimal under its own topology constraint.

[Identical records](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/invisible.pdf) · [Exact rates](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/fixed/data/marked-pair.json) · [Topology ZIP](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.2/topology.zip)

**[How long must a winding current be observed?](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3.2/reading/time.md)**<br>
Let $T$ bound the mean return time from each branch state. In a test at fixed error the duration grows as $T^2$ when the smaller candidate really has at most six states. It grows as $T^4$ when only four cumulants need a six-state explanation.

[Observation time](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/output/pdf/sampling.pdf) · [Adversarial checks](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/REVIEW.md) · [Time ZIP](https://github.com/R1kieL/cycle-current-synthesis/releases/download/v0.3.2/time.zip)

<details>
<summary>Original versions and calculation details</summary>

[Later studies](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.3/fixed/README.md) · [v0.3 archive](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3) · [v0.3.1 guide](https://github.com/R1kieL/cycle-current-synthesis/releases/tag/v0.3.1) · [Minimum checks](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.2/minimum/README.md) · [Inverse problem](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/cycle.py) · [Worked example](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/budget.py) · [First paper checks](https://github.com/R1kieL/cycle-current-synthesis/blob/v0.1/verify.py)

</details>

---

**[How many states do three passage statistics reveal together?](https://github.com/R1kieL/ring-passage-cumulants)**<br>
The manuscript gives sharp upper and lower bounds on scaled entropy first-passage skewness and excess kurtosis for every finite bidirectional Markov ring at positive cycle affinity. In a six-state example, any pair among normalized variance, scaled skewness and scaled excess kurtosis fits a three-state ring. All three together rule out every ring with five or fewer states.

[Paper · v0.1](https://github.com/R1kieL/ring-passage-cumulants/blob/v0.1/output/pdf/ring_passage.pdf) · [Passage equations and state-count checks](https://github.com/R1kieL/ring-passage-cumulants/blob/v0.1/verify.py) · [![Build status for ring-passage-cumulants](https://github.com/R1kieL/ring-passage-cumulants/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/ring-passage-cumulants/actions/workflows/reproduce.yml?query=branch%3Amain)

## Enzyme turnover and the four-state case

**[Counting hidden states from turnover times](https://github.com/R1kieL/turnover-moment-bounds)**<br>
In a single cycle with one irreversible release, a squared coefficient of variation of 1/2 and a skewness of 1.99 together require at least 53 states. The paper constructs a 53-state cycle with those population moments and quantifies the sampling precision needed to exclude 52 states.

[Paper · v0.1](https://github.com/R1kieL/turnover-moment-bounds/blob/v0.1/output/pdf/turnover_bounds.pdf) · [Exact moment and state-count checks](https://github.com/R1kieL/turnover-moment-bounds/blob/v0.1/verify.py) · [![Build status for turnover-moment-bounds](https://github.com/R1kieL/turnover-moment-bounds/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/turnover-moment-bounds/actions/workflows/reproduce.yml?query=branch%3Amain)

**[Which four-state ring minimizes entropy first-passage skewness?](https://github.com/R1kieL/four-state-entropy-passage)**<br>
At fixed positive affinity, the large-threshold skewness has a sharp four-branch lower bound. Below the last crossing, fast intermediate states approach the bound. At and above the crossing, near affinity 7.895864, only a homogeneous ring attains it at finite positive rates.

[Paper · v0.1](https://github.com/R1kieL/four-state-entropy-passage/blob/v0.1/output/pdf/four_state_skewness.pdf) · [Spectral and lifted-chain checks](https://github.com/R1kieL/four-state-entropy-passage/blob/v0.1/verify.py) · [![Build status for four-state-entropy-passage](https://github.com/R1kieL/four-state-entropy-passage/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/four-state-entropy-passage/actions/workflows/reproduce.yml?query=branch%3Amain)

## Quantum measurements, entanglement and dynamics

**[Can four neighbors beat Heisenberg exchange?](https://github.com/R1kieL/qubit-star-entanglement)** · [10-page guide](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/reading/output/pdf/guide.pdf) · [Run online](https://r1kiel.github.io/qubit-star-entanglement/)<br>
One integer matrix on a five-qubit star beats the Heisenberg entanglement gap at fixed single-bond width when local fields are allowed. Hold the whole-star width fixed and Heisenberg stays optimal. Two companion papers treat uniform fields and thermal entanglement.

[Star bounds](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/output/pdf/stars.pdf) · [Uniform fields](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/output/pdf/field.pdf) · [Thermal limits](https://github.com/R1kieL/qubit-star-entanglement/blob/v0.1/output/pdf/temperature.pdf) · [Offline HTML](https://github.com/R1kieL/qubit-star-entanglement/releases/download/v0.1/experiment.html) · [Reproduce](https://github.com/R1kieL/qubit-star-entanglement/blob/main/reading/reproduce.md) · [v0.1 · Files](https://github.com/R1kieL/qubit-star-entanglement/releases/tag/v0.1) · [![Reproduction checks for qubit-star-entanglement](https://github.com/R1kieL/qubit-star-entanglement/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/qubit-star-entanglement/actions/workflows/reproduce.yml?query=branch%3Amain)

**[What does the eighth moment see?](https://github.com/R1kieL/higher-order-unbiased-measurements)** · [9-page guide](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/reading/output/pdf/guide.pdf) · [Run online](https://r1kiel.github.io/higher-order-unbiased-measurements/)<br>
In the eight-dimensional example of Designolle and Farkas, all four triples of measurements pass. For the four-setting sum, averaging 256 outcome strings hides the discrepancy at powers four and six. The eighth trace exceeds its target by $3/128$ on average.

[Recognition and noise](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/output/pdf/unbiased.pdf) · [Pure-state obstruction](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/v0.1/output/pdf/four.pdf) · [Offline HTML](https://github.com/R1kieL/higher-order-unbiased-measurements/releases/download/v0.1/experiment.html) · [Reproduce](https://github.com/R1kieL/higher-order-unbiased-measurements/blob/main/reading/reproduce.md) · [v0.1 · Files](https://github.com/R1kieL/higher-order-unbiased-measurements/releases/tag/v0.1) · [![Reproduction checks for higher-order-unbiased-measurements](https://github.com/R1kieL/higher-order-unbiased-measurements/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/higher-order-unbiased-measurements/actions/workflows/reproduce.yml?query=branch%3Amain)

**[Resolving three dark states in a finite observation window](https://github.com/R1kieL/three-dark-state-recurrence)**<br>
Three slow decay rates determine the restarted and conditional mean return counts. In a four-level example with two pairs that split on different scales, the restart mean develops a plateau at two. The overall half width scales as $T^{-1/4}$ with the number of attempts per run.

[Paper · v0.1](https://github.com/R1kieL/three-dark-state-recurrence/blob/v0.1/output/pdf/three_dark_states.pdf) · [Measurement and renewal checks](https://github.com/R1kieL/three-dark-state-recurrence/blob/v0.1/verify.py) · [![Build status for three-dark-state-recurrence](https://github.com/R1kieL/three-dark-state-recurrence/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/three-dark-state-recurrence/actions/workflows/reproduce.yml?query=branch%3Amain)

## Search and threshold crossing

**[Can moving one target change which search is faster?](https://github.com/R1kieL/spatial-reset-search)** · [10-page guide](https://github.com/R1kieL/spatial-reset-search/blob/v0.1/reading/output/pdf/guide.pdf) · [Run online](https://r1kiel.github.io/spatial-reset-search/)<br>
For symmetric target laws with finite positive optimal times, free spatial resetting saves at least 27.90% of the best static-potential mean time. With directional bias, two laws can have the same optimal potential time and opposite winners.

[Optimal resetting](https://github.com/R1kieL/spatial-reset-search/blob/v0.1/output/pdf/search.pdf) · [Directional bias](https://github.com/R1kieL/spatial-reset-search/blob/v0.1/output/pdf/direction.pdf) · [Offline HTML](https://github.com/R1kieL/spatial-reset-search/releases/download/v0.1/experiment.html) · [Reproduce](https://github.com/R1kieL/spatial-reset-search/blob/main/reading/reproduce.md) · [v0.1 · Files](https://github.com/R1kieL/spatial-reset-search/releases/tag/v0.1) · [![Reproduction checks for spatial-reset-search](https://github.com/R1kieL/spatial-reset-search/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/spatial-reset-search/actions/workflows/reproduce.yml?query=branch%3Amain)

**[When should a Brownian searcher turn back?](https://github.com/R1kieL/record-reset-search)** · [8-page guide](https://github.com/R1kieL/record-reset-search/blob/v0.1/reading/output/pdf/guide.pdf) · [Run online](https://r1kiel.github.io/record-reset-search/)<br>
Only a positive lower bound on the target distance is known. With continuous observation and free instantaneous returns, the optimal worst-case mean time is about $0.956289$ in units of $a^2/D$, for a fixed target $a$ and diffusivity $D$. Each new record moves the return line.

[Record policy](https://github.com/R1kieL/record-reset-search/blob/v0.1/output/pdf/records.pdf) · [Offline HTML](https://github.com/R1kieL/record-reset-search/releases/download/v0.1/experiment.html) · [Reproduce](https://github.com/R1kieL/record-reset-search/blob/main/reading/reproduce.md) · [v0.1 · Files](https://github.com/R1kieL/record-reset-search/releases/tag/v0.1) · [![Reproduction checks for record-reset-search](https://github.com/R1kieL/record-reset-search/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/record-reset-search/actions/workflows/reproduce.yml?query=branch%3Amain)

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

**[What can two autocorrelation lags reveal about hidden driving?](https://github.com/R1kieL/two-lag-markov-affinity)**<br>
A scalar signal can look identical in reverse while two of its autocorrelations require driving in the hidden Markov network. The first paper gives the sharp lower bound on maximum cycle affinity from $d=\rho(h)^2-\rho(2h)>0$. When $r=\rho(h)$ is fixed between zero and one and $d$ tends to zero, the second finds that only $r=1/e$ permits the leading operator bound to be approached, even with arbitrarily many states.

[38-page reader · v0.2](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.2/output/pdf/readers/two-lags.pdf) · [Two papers with code (ZIP)](https://github.com/R1kieL/two-lag-markov-affinity/releases/download/v0.2/two-lags-core-v0.2.zip) · [Browse by question](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.2/guide/README.md) · [![Reproduction checks for two-lag-markov-affinity](https://github.com/R1kieL/two-lag-markov-affinity/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/two-lag-markov-affinity/actions/workflows/reproduce.yml?query=branch%3Amain)

<details>
<summary>Original papers and standalone checks</summary>

[Nine-page introduction · v0.1](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.1/output/pdf/sharp_gap.pdf) · [Equality theorem](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.1/followup/rigidity/output/pdf/rigidity.pdf) · [Checks and examples](https://github.com/R1kieL/two-lag-markov-affinity/blob/v0.1/followup/rigidity/README.md)

</details>

**[Irreversibility at finite observation lag](https://github.com/R1kieL/finite-lag-correlation-asymmetry)**<br>
For stationary finite-state Markov jump processes, the manuscript derives the cycle-affinity bound on correlation asymmetry at every positive lag with nonzero normalization. Exact rational bounds on a five-state ring also show how a sampled cycle can exceed the microscopic affinity.

[Paper · v0.2](https://github.com/R1kieL/finite-lag-correlation-asymmetry/blob/v0.2/output/pdf/finite_lag.pdf) · [Ring certificates and network checks](https://github.com/R1kieL/finite-lag-correlation-asymmetry/blob/v0.2/verify.py) · [![Build status for irreversibility at finite observation lag](https://github.com/R1kieL/finite-lag-correlation-asymmetry/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/finite-lag-correlation-asymmetry/actions/workflows/reproduce.yml?query=branch%3Amain)

**[Detecting a randomly displaced lattice](https://github.com/R1kieL/higher-order-lattice-cloaking)**<br>
For a randomly shifted Bravais lattice with independent, identically distributed site displacements, the displacement spectrum determines the first order at which a persistent periodic correlation appears. A worked chain first reveals its lattice at order fourteen. The optimal unrestricted displacement cost on a triangular lattice remains open.

[Paper · v0.2](https://github.com/R1kieL/higher-order-lattice-cloaking/blob/v0.2/output/pdf/lattice_cloaking.pdf) · [Finite-ring counts and integral checks](https://github.com/R1kieL/higher-order-lattice-cloaking/blob/v0.2/verify.py) · [![Build status for detecting a randomly displaced lattice](https://github.com/R1kieL/higher-order-lattice-cloaking/actions/workflows/reproduce.yml/badge.svg?branch=main)](https://github.com/R1kieL/higher-order-lattice-cloaking/actions/workflows/reproduce.yml?query=branch%3Amain)

## Citing the work

For a manuscript, each repository gives a title-first reference and an importable `CITATION.bib` pointing to the tagged PDF. For its verification code, **Cite this repository** provides a versioned software citation. The manuscripts and original figures carry CC BY 4.0. The Python code carries MIT. Each repository describes the terms for other materials.
