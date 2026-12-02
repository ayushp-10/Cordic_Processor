# Analysis 6: Monte Carlo (Statistical Variation and Yield)

Related: [Pending Analysis](README.md) · Procedure: Task 6 - Monte Carlo · Prev: [Analysis 5 - PVT Sensitivity](05_PVT.md)

## What this analysis is about

Process corners (Analyses 4 and 5) are deliberately pessimistic bounds: every transistor on the chip is pushed to the same extreme. Real chips are different. Each wafer lands somewhere between the corners (**global process variation**), and neighbouring transistors also differ slightly from each other (**local mismatch**).

**Monte Carlo** simulates many randomly drawn "virtual chips" using the foundry's statistical models. From the resulting distribution we get:
- the **typical spread** (mean μ, standard deviation σ) of delay and power;
- a **statistical worst case** (μ + 3σ ≈ 99.87 % of chips);
- the **functional yield** at the signoff clock: the share of chips that would work.

![MonteCarlo_setup.svg](../Simulations/Monte_Carlo/MonteCarlo_setup.svg)

## What it measures

| Metric | Meaning |
|---|---|
| t_crit | Critical-path arrival time: the largest of arr_x, arr_y, arr_z in each sample |
| P_avg, E_comp | Average power and energy per sin/cos result, per sample |
| μ, σ, μ ± 3σ | Mean, standard deviation and 3σ bounds over all samples |
| Functional yield | Passing samples / total. A sample passes when all of x1…y5 are within spec. |

**Conditions:** CORDIC_TOP (`TB_CORDIC`), gpdk180 statistical section **`stat`**, **300 samples**, VDD = 1.8 V, 27 °C, θ = `0100`, **Tclk = 3.5 ns (the signoff clock from Analysis 5)**.

## Results

| Quantity | Mean μ | σ | σ/μ | μ − 3σ | μ + 3σ | Sampled min / max |
|---|---|---|---|---|---|---|
| **t_crit = arr_x** | **1138.1 ps** | **75.6 ps** | 6.6 % | 911.2 ps | **1365.0 ps** | 914.0 / 1438 ps |
| arr_y | 538.6 ps | 33.1 ps | 6.1 % | 439.3 ps | 637.8 ps | 441.9 / 656.5 ps |
| arr_z | 723.2 ps | 43.9 ps | 6.1 % | 591.5 ps | 855.0 ps | 599.2 / 877.6 ps |
| **P_avg @ 286 MHz** | **3.088 mW** | **161.7 µW** | 5.2 % | 2.603 mW | **3.573 mW** | 2.457 / 3.618 mW |
| E_comp | 54.04 pJ | 2.83 pJ | 5.2 % | 45.55 pJ | 62.53 pJ | 42.99 / 63.32 pJ |

| Functional yield at Tclk = 3.5 ns | Passing | Total | Yield |
|---|---|---|---|
| θ = 0100 | **300** | 300 | **100 %** |

![Histogram_arr_x.png](../Simulations/Monte_Carlo/Histogram_arr_x.png)

![Histogram_Pavg.png](../Simulations/Monte_Carlo/Histogram_Pavg.png)

## What the data says about the circuit

- **Yield is 100 %.** Every one of the 300 virtual chips gives the correct cos/sin codes at every iteration. The integer codes barely move (σ ≤ 67 µ-code), so no sample is near failing.

- **There is plenty of timing slack at the signoff clock.**
  - μ + 3σ of t_crit is 1.365 ns. Add the ≈ 0.47 ns of flip-flop timing overhead measured at nominal (Tclk,min − arr_x, Analysis 5) and the 3σ-worst chip needs about **1.84 ns**.
  - Even the slowest sample (1.438 ns + 0.47 ns ≈ 1.91 ns) has more than 1.5 ns of slack against the 3.5 ns signoff clock.
  - **The signoff clock is safe against statistical variation and does not need to be lowered.**

- **Delay varies more than power** (σ/μ = 6.6 % vs 5.2 %). Delay depends nonlinearly on the drive current (Vt and mobility), while dynamic power mainly depends on capacitance and VDD, which vary less.

- **arr_x is the critical path in all 300 samples.** Variation never changes which path limits the clock.

- **The Monte Carlo mean equals the nominal value.** arr_x is 1138 vs 1130 ps (+0.7 %) and E_comp is 54.04 vs 54.76 pJ (−1.3 %). So the typical model is centred on the statistical distribution.

- **The corners are more pessimistic than reality.**
  - The μ ± 3σ range of t_crit (0.91–1.37 ns) lies **inside** the FF–SS corner range at the same VDD and temperature (0.89–1.49 ns, Analysis 4).
  - Designing to the corners therefore already covers more than 3σ of manufacturing spread. That is the expected and intended relationship.

- **The delay distribution has a slightly longer slow tail.** One sample sits at about +4σ (1.438 ns). A single slow device in the ripple-carry chain adds directly to the path delay, which skews the distribution towards slow values.

## Key takeaways

- ✅ **100 % functional yield (300 / 300)** at the 286 MHz signoff clock.
- Critical-path delay: **1138 ± 76 ps**, with 3σ-worst 1.37 ns, far below the 3.5 ns clock.
- Power at signoff: **3.09 ± 0.16 mW**, with 3σ-worst 3.57 mW. Energy per result: 54 ± 2.8 pJ.
- Statistical spread is smaller than the corner spread, which confirms that the corner-based signoff in Analysis 5 is conservative.
- ⚠ **Not covered:**
  - The Monte Carlo seed, the sampling method and whether mismatch was enabled were not recorded.
  - The run used θ = 0100 only; θ = 1100 was not run.
  - The optional Tclk,min distribution was not run.
