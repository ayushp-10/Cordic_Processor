# Analysis 5: PVT Sensitivity and Signoff Clock

Related: [Pending Analysis](README.md) · Procedure: [Task 5 - PVT Step-by-Step (CORDIC_TOP_test)](../Simulations/PVT/Task%205%20-%20PVT%20Step-by-Step%20%28CORDIC_TOP_test%29.md) · Prev: [Analysis 4 - Corner Analysis](04_Process_Corners.md) · Next: [Analysis 6 - Monte Carlo](06_Monte_Carlo.md)

## What this analysis is about

A real chip has to work at every combination of **P**rocess corner, supply **V**oltage (±10 %) and **T**emperature (−40 to 125 °C). This analysis looks at those three factors for CORDIC_TOP in three stages:
1. **One factor at a time** (VDD only, then temperature only): what each factor does to delay, power and leakage, and why.
2. **The full 45-point PVT matrix** (5 corners × 3 VDD × 3 T): where the worst cases are.
3. **The operating window:** the slowest point sets the maximum clock and the leakiest point sets the minimum clock. From these a **signoff clock** is chosen that works everywhere, and then verified.

![PVT_matrix.svg](../Simulations/PVT/PVT_matrix.svg)

## What it measures

| Metric | Meaning |
|---|---|
| arr_x / arr_y / arr_z | Arrival times. arr_x is the critical path at every point. |
| Tclk,min / f_max | The smallest clock period at which x1…y5 are all still correct |
| f_min | The slowest clock before the dynamic TSPC nodes lose their data |
| P_avg, E_comp | Average power and energy per sin/cos result |
| P_leak | Static power at the DC operating point |
| Pass / fail | All of x1…y5 within ±0.5 of the expected codes (θ = 0100: x = 5 5 7 7 7, y = 0 5 3 4 4) |

**Testbench:** `CORDIC_TOP_test`, outputs unloaded, Wn = 1 µm, Wp = 2 µm, L = 180 nm, θ = `0100`.

## Results

### 1. Nominal reference (NN / 1.8 V / 27 °C)

| Quantity | Value |
|---|---|
| Functional at 100 MHz | ✅ |
| P_avg @ 100 MHz / E_comp | 1.095 mW / 54.76 pJ |
| arr_x / arr_y / arr_z | 1.130 / 0.537 / 0.721 ns |
| P_leak | 8.46 nW |
| **Tclk,min / f_max** | **1.60 ns / 625 MHz**. The X path fails first, at 1.55 ns. |

![step7_coarse_Pavg_Ecomp_vs_Tclk.png](../Simulations/PVT/step7_coarse_Pavg_Ecomp_vs_Tclk.png)

*Tclk sweep: P_avg rises as the period shrinks while E_comp stays flat, which is the CV² behaviour.*

### 2. Voltage sensitivity (NN, 27 °C)

| VDD | P_avg @ 100 MHz | arr_x | P_leak | f_max |
|---|---|---|---|---|
| 1.62 V (−10 %) | 861 µW (−21.4 %) | 1.303 ns (+15.3 %) | 7.06 nW (−16.6 %) | 541 MHz (−13.5 %) |
| 1.80 V | 1.095 mW | 1.130 ns | 8.46 nW | 625 MHz |
| 1.98 V (+10 %) | 1.365 mW (+24.6 %) | 1.017 ns (−10.0 %) | 10.04 nW (+18.6 %) | 690 MHz (+10.3 %) |

![step8_vdd_sweep_marker_1p80V.png](../Simulations/PVT/step8_vdd_sweep_marker_1p80V.png)

**What the data says about the circuit:**
- **Power rises slightly faster than VDD²** (fitted exponent ≈ 2.3). The CV² switching energy explains most of it. The extra part is most likely short-circuit current, which also grows with VDD.
- **Delay is more sensitive to low VDD** (+15 %) than to high VDD (−10 %), as expected from t ∝ VDD / (VDD − Vt)^α. f_max follows arr_x almost exactly.
- **Leakage current itself rises with VDD** (≈ VDD^0.76), not just the power. That points to **DIBL**: a higher drain voltage lowers Vt and the transistors leak more.

![step9_Pleak_vs_VDD_marker_1p80V.png](../Simulations/PVT/step9_Pleak_vs_VDD_marker_1p80V.png)

### 3. Temperature sensitivity (NN, 1.8 V)

| Temp | P_avg @ 100 MHz | arr_x | P_leak | f_max |
|---|---|---|---|---|
| −40 °C | 1.009 mW (−7.9 %) | 1.002 ns (−11.3 %) | ⚠ suspect | 690 MHz (+10.3 %) |
| 27 °C | 1.095 mW | 1.130 ns | 8.46 nW | 625 MHz |
| 125 °C | 1.075 mW (−1.8 %) | 1.342 ns (**+18.7 %**) | **1.116 µW (×132)** | 526 MHz (−15.8 %) |

![step12_refine_125C_1p8n-2p3n.png](../Simulations/PVT/step12_refine_125C_1p8n-2p3n.png)

*At 125 °C the outputs fail at 1.85 ns and pass from 1.90 ns.*

**What the data says about the circuit:**
- **Hot means slow.** Carrier mobility drops at high temperature, so the critical path is 19 % slower at 125 °C. In this 180 nm process the mobility effect is stronger than the falling Vt.
- **Hot means leaky.** Subthreshold leakage rises roughly exponentially with temperature: ×132 from 27 °C to 125 °C. Even so, it is only about 0.1 % of P_avg.
- **Dynamic power hardly depends on temperature** (within 8 %). CV²f does not depend on temperature. The small changes come from the short-circuit and glitch energy, which depend on edge speed.
- ⚠ **The cold leakage values are not trusted.** −40 °C gives 294 µW, which is about 35 000× more than at 27 °C, while leakage should *fall* when cold. The most likely cause is that the DC operating point settles with a floating dynamic TSPC node at a mid-rail voltage, which makes a gate conduct crowbar current. That is a simulation artefact, not real leakage, and it is excluded from the conclusions.

### 4. The full 45-point PVT matrix

**Functional at 100 MHz: 45 / 45 pass ✅**

**f_max (MHz) per PVT point** (0.1 ns sweep resolution, values from the CSV):

| Proc | VDD | −40 °C | 27 °C | 125 °C |
|---|---|---|---|---|
| FF | 1.98 | **≥ 909** | 833 | 714 |
| FF | 1.80 | 833 | 769 | 667 |
| FF | 1.62 | 769 | 667 | 588 |
| FS | 1.98 | 714 | 667 | 588 |
| FS | 1.80 | 667 | 625 | 526 |
| FS | 1.62 | 588 | 526 | 476 |
| NN | 1.98 | 769 | 667 | 588 |
| NN | 1.80 | 667 | 625 | 526 |
| NN | 1.62 | 588 | 526 | 455 |
| SF | 1.98 | 714 | 667 | 556 |
| SF | 1.80 | 667 | 588 | 500 |
| SF | 1.62 | 588 | 526 | 455 |
| SS | 1.98 | 588 | 526 | 455 |
| SS | 1.80 | 526 | 476 | 400 |
| SS | 1.62 | 455 | 400 | **357** |

![step16_results_10n_part1_NN_FF.png](../Simulations/PVT/step16_results_10n_part1_NN_FF.png)

**Extremes:**

| Quantity | Minimum (where) | Maximum (where) |
|---|---|---|
| f_max | **357 MHz (SS / 1.62 V / 125 °C)** | > 909 MHz (FF / 1.98 V / −40 °C) |
| arr_x | 737 ps (FF / 1.98 V / −40 °C) | **2.012 ns (SS / 1.62 V / 125 °C)** |
| P_avg @ 100 MHz | 754 µW (SF / 1.62 V / −40 °C) | **1.489 mW (FF / 1.98 V / 125 °C)** |
| E_comp | 37.7 pJ | 74.4 pJ |
| P_leak (valid values) | 3.1 nW (FS / 1.62 V / −40 °C) | **5.99 µW (FF / 1.98 V / 125 °C)** |

**What the data says about the circuit:**
- **The worst cases are exactly where theory puts them.** The slowest point is **SS / low V / hot**: every factor slows the transistors. The highest power and leakage are at **FF / high V / hot**.
- f_max spans about **2.5×** across PVT (357 → > 909 MHz) and P_avg about 2×. **Speed is much more sensitive to PVT than energy.**
- The order holds at every V and T: **FF > FS ≳ NN ≳ SF > SS**. Higher V is always faster and higher T is always slower.
- The X path is the critical path at all 45 points.
- All 6 FS and SF points at 1.62 V pass. The flip-flop is not ratio-limited even at low supply.
- ⚠ 12 cold or slow-NMOS corners report leakage in the tens to hundreds of µW. This is the same DC-solution artefact as above and those values are excluded.

### 5. f_min at the leakage worst case (FF / 1.98 V / 125 °C)

| Tclk | Result |
|---|---|
| ≤ 1.2 µs | ✅ |
| 1.4 µs | ❌ first failure (y2 drifts to 3.41) |
| ≥ 10 µs | ❌ all codes ≈ 0 (every stored bit has leaked away) |

**f_min ≈ 833 kHz** (the true limit is between 1.2 and 1.4 µs).

![step20_fmin_refine_FF_1p98V_125C_1u-2p2u.png](../Simulations/PVT/step20_fmin_refine_FF_1p98V_125C_1u-2p2u.png)

**What it tells us:**
- The TSPC flip-flops store data as charge on floating nodes. At the hottest, leakiest corner that charge leaks away after about 0.6 µs per clock phase, and bits flip.
- At slow clocks the **y datapath fails first**, unlike the fast-clock limit, where x fails first.
- **Design consequence:** the CORDIC cannot be clocked slower than about 1 MHz, and its clock cannot be stopped or gated without losing state. A static flip-flop would remove this limit, at a cost in area and power.

### 6. Signoff clock

| Step | Value |
|---|---|
| Slowest PVT point | SS / 1.62 V / 125 °C → Tclk,min 2.8 ns, f ≈ 357 MHz |
| With a 15 % margin | f ≤ 304 MHz → Tclk ≥ 3.29 ns |
| **Chosen** | **Tclk = 3.5 ns → f ≈ 286 MHz** (20 % actual margin, +0.7 ns slack) |
| Lower limit | f_min ≈ 0.83 MHz, about 340× below the signoff clock ✅ |

**Verification at 3.5 ns: 45 / 45 PVT points pass ✅.**
- All codes are within 0.003 of the ideal integers, even at SS / 1.62 V / 125 °C. No point passes marginally.
- Power at the signoff clock is **2.15–4.25 mW**, with 3.12 mW at nominal.
- E_comp is the same as at 100 MHz (54.67 vs 54.76 pJ nominal).

![step22_signoff_3p5n_part1_NN_FF.png](../Simulations/PVT/step22_signoff_3p5n_part1_NN_FF.png)

## Key takeaways

- **Operating window across all PVT:** ≈ 0.83 MHz ≤ f ≤ 357 MHz. **Signoff clock: 286 MHz (Tclk = 3.5 ns)**, verified at all 45 points.
- **Process** has the largest effect on speed, then **temperature** (+19 % delay when hot), then **VDD** (±10–15 % delay).
- **VDD** has the largest effect on power (∝ VDD^2.3). **Temperature** has the largest effect on leakage (×132 when hot).
- At nominal the design is more than 2× faster than the signoff clock. The signoff clock is set entirely by the SS / low-V / hot corner.
- ⚠ **Open items:**
  - θ = 1100 (the longer carry path) was not checked across PVT at the signoff clock.
  - The cold leakage values need a DC-node check.
  - ✅ All cut-off values have been confirmed against the exported CSV files. Only the f_min wide sweep (10 ns → 10 ms) has no CSV export and is still read from the plot.
