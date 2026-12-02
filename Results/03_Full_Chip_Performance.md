# Analysis 3: CORDIC_TOP Performance at Nominal

Related: [Pending Analysis](README.md) · Procedure: Task 3 - CORDIC_TOP Performance · Prev: [Analysis 2 - Block Delay Power Area](02_Block_Characterization.md) · Next: [Analysis 4 - Corner Analysis](04_Process_Corners.md)

## What this analysis is about

This analysis characterises the **complete CORDIC processor** at nominal conditions (TT/NN, 1.8 V, 27 °C). It covers:
- **Speed:** which path limits the clock, the fastest clock that works (f_max), and the slowest clock that works (f_min).
- **Power and energy:** the cost of one sin/cos result.
- **Area:** how the transistors are split among the blocks.

## What it measures

| Metric | Meaning |
|---|---|
| **arr_x / arr_y / arr_z** | Arrival time from the CLK edge to the D input of the X, Y and Z registers (the MUX2_4 output) |
| **Segment delays** | arr_x split into REG4 clk→Q, shifter, adder and mux |
| **Tclk,min / f_max** | The smallest clock period at which all outputs x3…y5 are still correct |
| **f_min** | The slowest clock at which the dynamic TSPC flip-flops still hold their data |
| **P_avg, P_leak** | Average power during one computation, and static power |
| **E_comp** | Energy per sin/cos result = P_avg × 5·Tclk |
| **EDP** | E_comp × latency |
| **#T, ΣW·L** | Total transistor count and gate area, and each block's share |

**Conditions:** `CORDIC_TOP_test_loaded`, gpdk180 NN, VDD = 1.8 V, 27 °C, Wn = 1 µm, Wp = 2 µm, L = 180 nm, 10 fF on every cos/sin output. θ = `0100` (main case) and `1100` (overflow / long-carry case).

**Functional check at 100 MHz:** θ = 0100 gives cos = `0111` (0.875) and sin = `0100` (0.5), as Analysis 1 predicts ✅

![waveform_theta0100_Tclk10n.jpg](../Simulations/Full_Chip_Performance/02_functional_check/waveform_theta0100_Tclk10n.jpg)

## Results

### 1. Critical path

![CORDIC_critical_path.svg](../Simulations/Full_Chip_Performance/CORDIC_critical_path.svg)

| Segment | Delay | Share of arr_x |
|---|---|---|
| REG4 clk→Q | 176.3 ps | 15 % |
| SHIFT4 | 394.6 ps | 33 % |
| ADDSUB4 | 518.8 ps | **43 %** |
| MUX2_4 | 106.2 ps | 9 % |
| **arr_x (sum = direct measurement)** | **1.196 ns** | 100 % |
| arr_y / arr_z | 563.1 ps / 721.4 ps | — |

![critical_path_Tclk10n_theta0100.png](../Simulations/Full_Chip_Performance/03_critical_path/critical_path_Tclk10n_theta0100.png)

**What it tells us:**
- **The X path is the critical path**: REG4(Y) → SHIFT4 → ADDSUB4 → MUX2_4 → REG4(X). It is about 2× slower than the Y path.
- **The adder and the shifter together take 76 % of it.** These two blocks are the ones to speed up.
- The measured arrival plus setup (1.196 + 0.070 ≈ 1.27 ns) is **lower than the Task 2 worst-case sum** (1.59 ns). In this cycle the carry does not ripple through all four bits (519 ps vs 916 ps).
- The in-circuit shifter is slower than the isolated one (395 vs 272 ps). The in-circuit path goes through the data input of both MUX levels and drives the adder.
- **The critical path depends on the data.** At θ = 1100 the carry ripples further and arr_x = **1.352 ns** (+13 %).

### 2. Maximum clock frequency

| θ | Tclk,min | f_max | First failure |
|---|---|---|---|
| `0100` | 1.70 ns | ≈ 588 MHz | x3…x5 jump to 15 (1111) while y is still correct |
| `1100` | **1.80 ns** | **≈ 556 MHz** | only x5 wrong (4 instead of 8) |
| **Design** | **1.80 ns** | **≈ 556 MHz** | X path |

![Tclk_1p65n_FAIL.png](../Simulations/Full_Chip_Performance/04_fmax_theta0100/Tclk_1p65n_FAIL.png)

![Tclk_1p70n_PASS.png](../Simulations/Full_Chip_Performance/04_fmax_theta0100/Tclk_1p70n_PASS.png)

*θ = 0100: fails at 1.65 ns (x jumps to 15) and passes at 1.70 ns.*

**What it tells us:**
- **The X path fails first**, which confirms the critical-path result above.
- Tclk,min tracks arr_x. θ = 1100 has an arr_x 13 % longer and needs about 0.10 ns more period.
- The measured Tclk,min is **0.45–0.50 ns longer than arr_x**, far more than the 70 ps REG4 setup time. The most likely extra limit is the **TSPC flip-flop's minimum clock pulse width**: each clock phase is only about 0.85 ns at these periods, and every stage must precharge and evaluate inside it. The smaller Wp in this testbench (2 µm vs 3 µm in Task 2) also contributes. So the clock is limited by both the logic and the flip-flop timing, not by the logic alone.
- Only two angles were swept. 556 MHz is the worst case among those tested.

### 3. Minimum clock frequency (dynamic storage)

| Tclk | Result | P_avg | E_comp | tcq_y |
|---|---|---|---|---|
| 100 ns | ✅ | 108.7 µW | 54.37 pJ | 176.2 ps |
| 1 µs | ✅ | 10.92 µW | 54.58 pJ | 175.3 ps |
| 10 µs | ✅ | 1.094 µW | 54.68 pJ | 173.1 ps |
| 100 µs | ✅ | 116.6 nW | **58.30 pJ** | 168.7 ps |
| 1 ms, 10 ms | not completed (runtime) | — | — | — |

![04_Tclk_100u.png](../Simulations/Full_Chip_Performance/08_fmin_sweep/04_Tclk_100u.png)

**What it tells us:**
- At TT / 27 °C the circuit works down to **10 kHz at least (f_min ≤ 10 kHz)**.
- **Leakage starts to show in the energy.** E_comp rises by 4.1 pJ at 100 µs, and P_leak × 500 µs = 4.23 pJ accounts for it. The model E_comp = E_dynamic + P_leak·5·Tclk matches every point within 0.3 pJ.
- **tcq drifts down as the clock slows** (176 → 169 ps). The floating internal TSPC nodes drift further during long clock phases. This is the retention mechanism starting to show while the outputs are still correct.
- Analysis 5 finds the real f_min limit at the hot leakage corner.

### 4. Power and energy (θ = 0100)

| Quantity | @ 100 MHz | @ 278 MHz (f_max/2) |
|---|---|---|
| P_avg | **1.085 mW** | **3.009 mW** |
| P_leak | 8.464 nW | 8.464 nW |
| Latency (5 cycles) | 50 ns | 18 ns |
| **E_comp** | **54.24 pJ** | **54.17 pJ** |
| EDP | 2.71 × 10⁻¹⁸ J·s | 0.975 × 10⁻¹⁸ J·s |

![power_theta0100_Tclk10n_100MHz.png](../Simulations/Full_Chip_Performance/06_power_energy/power_theta0100_Tclk10n_100MHz.png)

**What it tells us:**
- **Power scales linearly with frequency** and **energy per result is constant** (within 0.13 %). This is the CV² signature of dynamic power. A faster clock gives a lower EDP (2.8× better at 278 MHz) at the same energy.
- The effective switched capacitance is ≈ 10.85 pJ per cycle ÷ 1.8² ≈ **3.3 pF per cycle**.
- Leakage is **8.5 nW, about 0.0008 % of P_avg**, so it is negligible at nominal conditions.
- **Data dependence:** θ = 1100 costs **26 % more energy** (68.4 vs 54.2 pJ), because x wraps 0101 → 1000 → 0111 → 1000 and flips all four bits several times.
- Near f_max, P_avg is 6.0–7.2 mW and the EDP is the lowest of all runs (0.44 × 10⁻¹⁸ J·s).

### 5. Area

| Block | Copies | #T | Share of #T | ΣW·L (µm²) | Share of area |
|---|---|---|---|---|---|
| ADDSUB4 | 3 | 792 | **57.1 %** | 218.2 | **57.7 %** |
| REG4 | 3 | 180 | 13.0 % | 47.5 | 12.6 % |
| SHIFT4 | 2 | 176 | 12.7 % | 47.5 | 12.6 % |
| MUX2_4 | 3 | 168 | 12.1 % | 45.4 | 12.0 % |
| COUNTER2 | 1 | 56 | 4.0 % | 15.7 | 4.1 % |
| ATAN_ROM + INV | 2 | 14 | 1.0 % | 3.8 | 1.0 % |
| **CORDIC_TOP** | — | **1386** (700 N / 686 P) | 100 % | **378.0** | 100 % |

**What it tells us:**
- **The three adder/subtractors are 57 % of the design** and 43 % of the critical path, so the same block dominates both. A 28 T mirror adder would cut the design to about 1120 T (−19 %) and shorten the carry path.
- Muxing (shifters + load muxes) is another 25 %. A transmission-gate MUX2 would roughly halve it.
- The NOR2 cells have a fixed 2 µm width (they do not follow Wn/Wp) and sit on the adder's carry path. Sizing sweeps will not resize them.

## Summary

| Metric | Value |
|---|---|
| Critical path | X path; ADDSUB4 43 %, shifter 33 %, clk→Q 15 %, mux 9 % |
| arr_x | 1.196 ns (θ = 0100), 1.352 ns (θ = 1100) |
| **f_max** | **≈ 556 MHz** (Tclk,min 1.80 ns, θ = 1100); 588 MHz for θ = 0100 |
| f_min | ≤ 10 kHz (verified at Tclk = 100 µs) |
| P_avg @ 100 MHz | 1.085 mW (θ = 0100), 1.370 mW (θ = 1100) |
| P_leak | 8.46 nW |
| **Energy per sin/cos** | **54.2 pJ** (θ = 0100), 68.4 pJ (θ = 1100) |
| EDP | 2.71 × 10⁻¹⁸ J·s @ 100 MHz |
| Area | **1386 T / 378 µm²** (ΣW·L; real layout would be about 10–20× larger) |
| Latency / throughput | 5 cycles; ≈ 111 M results/s at f_max |

## Key takeaways

- The processor runs at up to **≈ 556 MHz at nominal**. It is limited by the X path (adder + shifter) **plus** about 0.5 ns of TSPC flip-flop timing overhead.
- The energy per result (**≈ 54 pJ**) does not depend on the clock, so running faster gives a better energy-delay product.
- Leakage is irrelevant at 27 °C, but it shows up in the energy at very slow clocks. The dynamic flip-flops set a lower frequency limit (examined in Analysis 5).
- **ADDSUB4 is the single best optimisation target**: it is 57 % of the area and 43 % of the critical path.
