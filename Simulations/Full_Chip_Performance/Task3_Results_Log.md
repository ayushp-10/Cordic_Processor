# Task 3 – CORDIC_TOP Performance: Results Log

Testbench: `VLSI_Project / CORDIC_TOP_test_loaded` (maestro view), DUT instance `I0`, supply source `V1`
Technology: gpdk180, model file `gpdk.scs`, section NN (typical)
Conditions: VDD = 1.8 V, 27 °C, Tr = 100 ps, Wn = 1 µm, Wp = 2 µm, Ln = Lp = 180 nm
Load: 10 fF on each of cos<3:0> and sin<3:0>
Transient stop time: 6·Tclk. Results are read at 5·Tclk (after the 4th iteration edge).

Screenshot evidence is in the numbered folders next to this file:

| Folder | Contents |
|---|---|
| `01_setup/` | testbench and CORDIC_TOP schematics, maestro setup (Tclk = 10n, θ = 0100), model library (gpdk.scs, NN), outputs setup, task3_expressions.txt |
| `02_functional_check/` | waveforms for θ = 0100 and θ = 1100 at Tclk = 10 ns |
| `03_critical_path/` | the seven delay values at Tclk = 10 ns, θ = 0100 |
| `04_fmax_theta0100/` | boundary points: 1.65 ns (fail) and 1.70 ns (pass) |
| `05_fmax_theta1100/` | boundary points: 1.75 ns (fail) and 1.80 ns (pass) |
| `06_power_energy/` | power, energy and leakage at 100 MHz and 278 MHz, for θ = 0100 (§4a–4c) and θ = 1100 (§4e) |
| `07_area/` | Area-count output; netlist in Schematics/CORDIC_TOP |
| `08_fmin_sweep/` | results at Tclk = 100 ns, 1 µs, 10 µs, 100 µs |

The coarse sweeps (§3a, §3c) are reported as tables only; their boundary points are evidenced by the fine-sweep screenshots.

---

## 1. Functional check (θ = 0100 = 0.5 rad, Tclk = 10 ns)
Evidence: `02_functional_check/waveform_theta0100_Tclk10n.jpg`

| Clock edge | Time | cos (x) | sin (y) | Step |
|---|---|---|---|---|
| #1 | 5 ns | 0101 | 0000 | LOAD: x = K, y = 0 |
| #2 | 15 ns | 0101 | 0101 | iteration i = 0 |
| #3 | 25 ns | 0111 | 0011 | i = 1 |
| #4 | 35 ns | 0111 | 0100 | i = 2 |
| #5 | 45 ns | **0111** | **0100** | i = 3 → final result |

Final: cos = 0111 = 0.875 (ideal 0.878), sin = 0100 = 0.5 (ideal 0.479). Within one LSB (0.125). Matches the Task 3 guide's expected x5 = 7, y5 = 4.
Edge #6 (55 ns) keeps rotating because nothing halts the registers, so results are read between 45 and 55 ns.

---

## 2. Critical path (Tclk = 10 ns, θ = 0100, measured in the cycle after edge #2)
Evidence: `03_critical_path/critical_path_Tclk10n_theta0100.png`

| Segment | Measured from → to | Delay | Share |
|---|---|---|---|
| tcq_y (REG4 clock→Q) | CLK ↑ → sin<2> | 176.3 ps | 15 % |
| t_sh (Shifter, NAND-MUX based) | sin<2> → I0/ys<1> | 394.6 ps | 33 % |
| t_as (ADDSUB4 ripple) | I0/ys<1> → I0/xn<1> | 518.8 ps | 43 % |
| t_mux (MUX2_4) | I0/xn<1> → I0/xm<1> | 106.2 ps | 9 % |
| **Sum** | | **1195.9 ps** | |
| **arr_x** (CLK ↑ → X register input) | measured directly | **1.196 ns** ✓ | |
| arr_y (CLK ↑ → Y register input) | | 563.1 ps | |
| arr_z (CLK ↑ → Z register input) | | 721.4 ps | |

- The segments sum exactly to arr_x, so the measurement is self-consistent.
- **Critical path = X path (path A):** REG4(Y) → SHIFT4 → ADDSUB4 → MUX2_4 → REG4(X). It is about 2× slower than the Y and Z paths.
- The adder (43 %) and shifter (33 %) dominate.
- Note: inside I0, y<3:0> and x<3:0> are the same nets as the top-level sin<3:0> and cos<3:0>, so they are measured as /sin<n> and /cos<n>.
- These delays are identical at every Tclk in the f_max sweeps (gate delay does not depend on clock period). At very slow clocks (§6) clock-to-Q drifts slightly.

---

## 3. f_max sweep (θ = 0100; pass = x3,x4,x5 = 7,7,7 and y3,y4,y5 = 3,4,4)

### 3a. Coarse sweep, Tclk = 1n : 0.25n : 6n (21 points)
Evidence: table only (boundary confirmed by the §3b screenshots).

| Tclk | x3 x4 x5 | y3 y4 y5 | Result |
|---|---|---|---|
| 1.00 ns | 5 4 5 | 5 5 4 | ✗ fail (delay expressions eval err: period shorter than path) |
| 1.25 ns | 7 5 0 | 11 9 8 | ✗ fail |
| 1.50 ns | 15 15 15 | 3 2 1 | ✗ fail |
| 1.75 ns | 7 7 7 | 3 4 4 | ✓ pass |
| 2.00 – 6.00 ns (every 0.25 ns) | 7 7 7 | 3 4 4 | ✓ pass at all 17 points |

### 3b. Fine sweep, Tclk = 1.5n : 0.05n : 1.75n (6 points)
Evidence: `04_fmax_theta0100/Tclk_1p65n_FAIL.png`, `04_fmax_theta0100/Tclk_1p70n_PASS.png`

| Tclk | x3 x4 x5 | y3 y4 y5 | Result |
|---|---|---|---|
| 1.50 ns | 15 15 15 | 3 2 1 | ✗ |
| 1.55 ns | 15 15 15 | 3 2 1 | ✗ |
| 1.60 ns | 15 15 15 | 3 2 3 | ✗ |
| 1.65 ns | 15 15 15 | 3 2 1 | ✗ |
| **1.70 ns** | **7 7 7** | **3 4 4** | ✓ **first pass** |
| 1.75 ns | 7 7 7 | 3 4 4 | ✓ |

### Result (θ = 0100)
- **Tclk,min = 1.70 ns → f_max ≈ 588 MHz** (true limit between 588 and 606 MHz; 588 MHz is the last verified passing point).
- **Failure mode:** at every failing point x jumps to 15 (1111) from cycle 3 while y3 is still correct, so the **X path fails first**. This agrees with the critical-path result (arr_x is the slowest arrival).
- **Timing overhead:** Tclk,min − arr_x = 1.70 − 1.196 ≈ 0.50 ns for REG4 setup + margin. Compare with REG4 t_setup from Task 2; if that is much smaller, the gap points to the DFF's minimum clock pulse width (high phase ≈ 0.75 ns at this period).

### 3c. Coarse sweep, θ = 1100 (−0.5 rad), Tclk = 1n : 0.25n : 2.5n
Evidence: table only (boundary confirmed by the §3d screenshots); waveform in `02_functional_check/waveform_theta1100_Tclk10n.png`
Pass = x3,x4,x5 = 8,7,8 and y3,y4,y5 = 13,15,15 (bit-accurate expected values; guide: x5 = 8, y5 = 15)

| Tclk | x3 x4 x5 | y3 y4 y5 | arr_x | Result |
|---|---|---|---|---|
| 1.00 ns | 14 14 8 | 9 7 6 | — | ✗ fail |
| 1.25 ns | 2 13 12 | 15 15 14 | — | ✗ fail |
| 1.50 ns | 14 13 14 | 13 14 13 | — | ✗ fail |
| 1.75 ns | 8 7 **4** | 13 15 15 | 1.352 ns | ✗ fail (only x5 wrong) |
| **2.00 ns** | **8 7 8** | **13 15 15** | 1.352 ns | ✓ **first pass** |
| 2.25 ns | 8 7 8 | 13 15 15 | 1.352 ns | ✓ |
| 2.50 ns | 8 7 8 | 13 15 15 | 1.352 ns | ✓ |

- **Tclk,min for θ = 1100 lies between 1.75 and 2.00 ns** (refined to 1.80 ns in §3d). This angle is slower than θ = 0100, so it sets the overall f_max.
- **Failure mode at 1.75 ns:** y and x3, x4 are right; only x5 is wrong, so the **X path fails in the last iteration**.
- **The critical path is data-dependent:** arr_x = 1.352 ns at θ = 1100 vs 1.196 ns at θ = 0100 (a longer carry ripple in the X add/sub for this data). Worst-case arrival measured so far = **1.352 ns**.
- The per-segment expressions (tcq_y, t_sh, arr_z) show eval err and t_mux ≈ 545 ps for this angle. The bits they watch (sin<2> rising, zm<3> falling) don't make those transitions in that cycle for this data, so the segment split is only valid for θ = 0100. arr_x and arr_y remain valid.

**Note for the report – overflow at this angle:** hand calculation shows x reaches +1.0 after iteration 1 and again after iteration 3. +1.0 cannot be represented in signed Q1.3, so it wraps to 1000 (−1.0). The hardware matches the bit-accurate model exactly (so the circuit is correct), but the numerical answer (cos = 1000, sin = 1111 = −0.125) is far from the true cos(−0.5) = 0.878, sin(−0.5) = −0.479. This is the known limitation of having no guard bit or saturation on the x/y path.

The θ = 1100 waveform (`02_functional_check/waveform_theta1100_Tclk10n.png`) shows this cycle by cycle:

| After edge | cos (x) | sin (y) | Note |
|---|---|---|---|
| 5 ns (load) | 0101 | 0000 | x = K |
| 15 ns | 0101 | 1011 | y = −0.625 |
| 25 ns | **1000** | 1101 | x reached +1.0 and wrapped to −1.0 |
| 35 ns | 0111 | 1111 | |
| 45 ns (final) | **1000** | **1111** | read at 50 ns |

### 3d. Fine sweep, θ = 1100, Tclk = 1.75n : 0.05n : 2.0n (6 points)
Evidence: `05_fmax_theta1100/Tclk_1p75n_FAIL.png`, `05_fmax_theta1100/Tclk_1p80n_PASS.png`

| Tclk | x3 x4 x5 | y3 y4 y5 | arr_x | Result |
|---|---|---|---|---|
| 1.75 ns | 8 7 **4** | 13 15 15 | 1.352 ns | ✗ (only x5 wrong) |
| **1.80 ns** | **8 7 8** | **13 15 15** | 1.352 ns | ✓ **first pass** |
| 1.85 ns | 8 7 8 | 13 15 15 | 1.352 ns | ✓ |
| 1.90 ns | 8 7 8 | 13 15 15 | 1.352 ns | ✓ |
| 1.95 ns | 8 7 8 | 13 15 15 | 1.352 ns | ✓ |
| 2.00 ns | 8 7 8 | 13 15 15 | 1.352 ns | ✓ |

- **Tclk,min (θ = 1100) = 1.80 ns → f_max ≈ 556 MHz** (true limit between 556 and 571 MHz).
- Clean boundary: a single failing point, then every point passes. No intermittent passes.
- Failure mode is the same as in the coarse sweep: only x5 is wrong at 1.75 ns, so the X path fails in the last iteration.
- arr_x (1.352 ns) and arr_y (806.7 ps) are identical at every point, as expected.

### 3e. Overall f_max (worst case of the two test angles)

| Test angle | Tclk,min | f_max | arr_x | Overhead (Tclk,min − arr_x) | First failure |
|---|---|---|---|---|---|
| θ = 0100 (+0.5 rad) | 1.70 ns | 588 MHz | 1.196 ns | 0.50 ns | X path (from x3) |
| θ = 1100 (−0.5 rad) | **1.80 ns** | **556 MHz** | **1.352 ns** | 0.45 ns | X path (x5 only) |
| **Design** | **1.80 ns** | **≈ 556 MHz** | **1.352 ns** | | **X path** |

- **The design's f_max at nominal (TT, 1.8 V, 27 °C) is ≈ 556 MHz**, set by θ = 1100.
- **The critical path is data-dependent.** The slower angle has a longer arrival time (1.352 vs 1.196 ns, +13 %), and its Tclk,min is larger by about the same amount (+0.10 ns). This confirms that the X-path arrival time is what limits f_max.
- **The timing overhead is consistent:** 0.45–0.50 ns at both angles. That is the X register's setup requirement plus margin. Compare with REG4 t_setup from Task 2; if Task 2's setup is much smaller, the rest is likely the DFF's minimum clock pulse width (the high phase is only ≈ 0.9 ns at Tclk = 1.8 ns).
- **Caveat for the report:** only two test angles were swept, so 556 MHz is the worst case *among those tested*. Another input could ripple the carry further. A guard-banded figure (e.g. Tclk = 2 ns, 500 MHz) is a safe operating point to quote for the power measurements.

---

## 4. Power and energy (nominal TT / 1.8 V / 27 °C)
Evidence: `06_power_energy/power_theta0100_Tclk10n_100MHz.png` and `power_theta0100_Tclk3p6n_278MHz.png` (θ = 0100, §4a–4c); the `power_theta1100_*` screenshots back §4e. Leakage at θ = 0100 also appears in every `04_fmax_theta0100/` and `08_fmin_sweep/` screenshot.
Window: 0.5·Tclk to 5.5·Tclk (clock edge #1, the LOAD, through edge #5, the last iteration), i.e. one complete computation.

### 4a. At 100 MHz (Tclk = 10 ns)

| Quantity | Value | Expression |
|---|---|---|
| Pavg (average power) | **1.085 mW** | −VDD · mean(I_VDD) over the window |
| E_comp (energy per sin/cos result) | **54.24 pJ** | −VDD · ∫ I_VDD over the window |
| Latency | **50 ns** | 5 · Tclk (1 load + 4 iterations) |
| EDP (energy–delay product) | **2.712 × 10⁻¹⁸ J·s** | E_comp · Latency |
| Energy per clock cycle | 10.85 pJ | E_comp / 5 |

Checks:
- **E_comp ≈ Pavg × 5·Tclk:** 1.085 mW × 50 ns = 54.25 pJ ✓ (matches 54.24 pJ).
- **EDP:** 54.24 pJ × 50 ns = 2.712 × 10⁻¹⁸ J·s ✓.
- Functional values in the same run are correct (x5 = 7, y5 = 4), and the critical-path delays match §2, so the power was measured on a correctly working circuit.
- Effective switched capacitance ≈ E_cycle / VDD² = 10.85 pJ / 3.24 V² ≈ **3.3 pF per cycle**. This includes the clock load of all 14 flip-flops (switched every cycle regardless of data), the NAND-based muxes and shifters, and the 8 × 10 fF output loads.

### 4b. At f_max/2 (≈ 278 MHz, Tclk = 3.6 ns)

| Quantity | 100 MHz (Tclk = 10 ns) | 278 MHz (Tclk = 3.6 ns) | Ratio (278 / 100 MHz) |
|---|---|---|---|
| Pavg | 1.085 mW | **3.009 mW** | 2.77× |
| E_comp | 54.24 pJ | **54.17 pJ** | 0.999× |
| Latency | 50 ns | **18 ns** | 0.36× |
| EDP | 2.712 × 10⁻¹⁸ J·s | **0.975 × 10⁻¹⁸ J·s** | 0.36× |
| Energy per cycle | 10.85 pJ | 10.83 pJ | |

Checks:
- **E_comp ≈ Pavg × 5·Tclk:** 3.009 mW × 18 ns = 54.16 pJ ✓.
- **EDP:** 54.17 pJ × 18 ns = 9.75 × 10⁻¹⁹ J·s ✓ (ADE shows 975z, z = zepto = 10⁻²¹).
- The result is still correct at this clock (x5 = 7, y5 = 4), and the delays are unchanged.

Findings:
- **Power scales linearly with frequency:** Pavg rose 2.77×, almost exactly the clock ratio 10/3.6 = 2.78×. That is the P = α·C·V²·f behaviour of dynamic power.
- **Energy per computation is constant (within 0.13 %):** 54.24 pJ vs 54.17 pJ. Running faster costs power, not energy.
- **So the faster clock is strictly better for EDP** (2.8× lower). At this supply voltage there is no energy penalty for speed, only a higher instantaneous power draw. The real trade-off appears only when VDD changes (Task 5), since energy scales with V².
- **Dynamic power dominates.** The tiny 0.07 pJ (0.13 %) drop in E_comp at the faster clock is *not* leakage: §4c shows leakage accounts for only ≈ 0.3 fJ over the extra 32 ns. The difference is within simulation accuracy, plus slight differences in short-circuit current between runs. Energy per computation should be treated as constant.

### 4c. Leakage (DC operating point)
Evidence: P_leak row in `08_fmin_sweep/*.png` and `04_fmax_theta0100/*.png` (θ = 0100: 8.464 nW)

| Quantity | Value |
|---|---|
| **P_leak** | **8.464 nW** |
| Leakage current (P_leak / VDD) | 4.7 nA |
| P_leak / Pavg at 100 MHz | 7.8 × 10⁻⁶ (≈ 0.0008 %) |
| Leakage energy per computation at 100 MHz | 8.464 nW × 50 ns ≈ 0.42 fJ (vs 54.24 pJ dynamic) |

- **Measured state:** DC operating point at t = 0, i.e. reset asserted (RST_IN = 0), LOAD = 1, CLK = 0, θ = 0100. Leakage depends on which transistors are off in a given state, so this is the leakage for that one state, not an average.
- **Leakage is negligible at gpdk180:** about five orders of magnitude below dynamic power. That is expected at 180 nm (high threshold voltage, thick gate oxide). In 90 nm or 45 nm, leakage would be a far larger share, especially at 125 °C, which Task 5's temperature sweep can show.
- Adding the DC analysis didn't change the tran results (Pavg 1.085 mW, E_comp 54.24 pJ, x5 = 7, y5 = 4), so the setup is consistent.

### 4d. Power and energy summary (θ = 0100, nominal)

| | 100 MHz | 278 MHz (f_max/2) |
|---|---|---|
| Pavg | 1.085 mW | 3.009 mW |
| E_comp | 54.24 pJ | 54.17 pJ |
| Latency | 50 ns | 18 ns |
| EDP | 2.712 × 10⁻¹⁸ J·s | 0.975 × 10⁻¹⁸ J·s |
| P_leak (DC) | 8.464 nW | 8.464 nW |

### 4e. Data dependence: power at θ = 1100
Evidence: `06_power_energy/power_theta1100_Tclk10n_100MHz.png`, `06_power_energy/power_theta1100_Tclk3p6n_278MHz.png`

| | θ = 0100, 100 MHz | θ = 1100, 100 MHz | θ = 1100, 278 MHz |
|---|---|---|---|
| Pavg | 1.085 mW | **1.370 mW** | **3.797 mW** |
| E_comp | 54.24 pJ | **68.48 pJ** | **68.35 pJ** |
| Latency | 50 ns | 50 ns | 18 ns |
| EDP | 2.712 × 10⁻¹⁸ J·s | 3.424 × 10⁻¹⁸ J·s | 1.230 × 10⁻¹⁸ J·s |
| P_leak (DC) | 8.464 nW | 8.427 nW | 8.427 nW |

- Checks: 1.370 mW × 50 ns = 68.5 pJ ✓; 3.797 mW × 18 ns = 68.35 pJ ✓.
- **Energy per result depends on the input data: θ = 1100 costs 26 % more (68.4 vs 54.2 pJ).** For this angle more register bits toggle every iteration: x wraps 0101 → 1000 → 0111 → 1000 (all four bits flip at three of the four iterations), and y goes negative so its sign bits switch too. More switching means more C·V² energy. So 54 pJ is a typical value, and ≈ 68 pJ is the higher figure among the angles tested.
- **Frequency independence holds again:** at θ = 1100, E_comp changes by only 0.2 % between 100 and 278 MHz, and Pavg scales 2.77× (clock ratio 2.78×).
- **Leakage is state-dependent:** P_leak differs slightly between θ inputs (8.427 vs 8.464 nW), because different transistors are off in the DC state. This confirms the note in §4c.

### 4f. Power near f_max (from the fine-sweep runs)

| | θ = 0100, Tclk = 1.70 ns (588 MHz) | θ = 1100, Tclk = 1.80 ns (556 MHz) |
|---|---|---|
| Pavg | 6.033 mW | 7.225 mW |
| E_comp | 51.28 pJ | 65.03 pJ |
| Latency | 8.5 ns | 9.0 ns |
| EDP | 0.436 × 10⁻¹⁸ J·s | 0.585 × 10⁻¹⁸ J·s |

Evidence: the passing screenshots in `04_fmax_theta0100/` and `05_fmax_theta1100/`.
- **Maximum power at f_max is ≈ 6–7 mW**, and the lowest EDP of all runs is reached here.
- E_comp is about 5 % lower here than at slower clocks (51.3 vs 54.2 pJ; 65.0 vs 68.4 pJ). At a period this close to the critical path, the integration window is short and some internal transitions are still settling; this was not investigated further. Treat ≈ 54 pJ (θ = 0100) as the representative value.
---

## 5. Area (schematic level: transistor count and total gate area ΣW·L)
Evidence: `07_area/` (area_count_output.txt; ADE netlist in Schematics/CORDIC_TOP)
Method: the netlist area-count utility flattens the Spectre netlist hierarchy and sums every nmos1/pmos1 instance, with Wn = 1 µm, Wp = 2 µm, Ln = Lp = 180 nm. There is no layout, so ΣW·L (active gate area) is the area metric. Real layout area would be roughly 10–20× larger once contacts, spacing and wiring are included.

### 5a. Leaf cells

| Cell | Built from | Transistors | ΣW·L (µm²) |
|---|---|---|---|
| INV (cmos_inverter) | 1 N + 1 P | 2 | 0.540 |
| NAND2 (nand_gate) | 2 N + 2 P | 4 | 1.080 |
| NOR2 (nor_gate) | 2 N + 2 P, **fixed W = 2 µm** | 4 | 1.440 |
| AND2 | NAND2 + INV | 6 | 1.620 |
| OR2 | NOR2 + INV | 6 | 1.980 |
| XOR2 (xor_updated) | 4 × NAND2 | 16 | 4.320 |
| MUX2 | INV + 3 × NAND2 | 14 | 3.780 |
| DFF (positive-edge, async reset/preset) | 7 P + 6 N + 2 INV | 15 | 3.960 |
| 1-bit full adder (1B_FU) | 2 XOR + 2 AND + 1 OR | 50 | 13.860 |

### 5b. Blocks and full design

| Block | Built from | Transistors | ΣW·L (µm²) | Copies in CORDIC_TOP | Total T | Total ΣW·L (µm²) | Share |
|---|---|---|---|---|---|---|---|
| ADDSUB4 (4bit_sub_add) | 4 FA + 4 XOR | 264 | 72.72 | 3 | **792** | **218.16** | **57.1 %** |
| REG4 | 4 DFF | 60 | 15.84 | 3 | 180 | 47.52 | 13.0 % |
| SHIFT4 (shifter) | 6 MUX2 + 2 INV | 88 | 23.76 | 2 | 176 | 47.52 | 12.7 % |
| MUX2_4 (4bit_MUXbus) | 4 MUX2 | 56 | 15.12 | 3 | 168 | 45.36 | 12.1 % |
| COUNTER2 (Counters) | 2 DFF + 2 NOR + XOR + INV | 56 | 15.66 | 1 | 56 | 15.66 | 4.0 % |
| ATAN_ROM | 4 INV + NAND2 | 12 | 3.24 | 1 | 12 | 3.24 | 0.9 % |
| SUB_XZ inverter | INV | 2 | 0.54 | 1 | 2 | 0.54 | 0.1 % |
| **CORDIC_TOP total** | | | | | **1386** (700 N, 686 P) | **378.0 µm²** | 100 % |

Hand check: 3×264 + 3×60 + 2×88 + 3×56 + 56 + 12 + 2 = 1386 ✓.

### 5c. Observations
- **The three adder/subtractors are 57 % of the design**, consistent with ADDSUB4 also being the largest piece of the critical path (43 % of arr_x). Each 1-bit full adder uses 50 transistors because it is built from NAND-based XORs plus AND/OR gates. A 28-transistor mirror adder would cut ADDSUB4 from 264 to 176 transistors (−33 %) and the whole design to ≈ 1120 (−19 %), and would also shorten the carry path. This is the main area/speed optimisation for the trade-off discussion.
- **Muxing costs another 25 %** (shifters + load muxes = 344 transistors), because every MUX2 is 3 NANDs + INV (14T). A transmission-gate MUX2 is 6T, so the same function would take 147 transistors.
- **The DFF is a 15-transistor single-phase-clock (TSPC-style) flip-flop**, not a static master–slave latch. Its internal nodes hold state as charge between clock edges, so at very low clock frequencies that charge leaks away. This is exactly what the §3 f_min sweep should reveal. Its edge-triggering also explains part of the ≈ 0.45–0.5 ns timing overhead in §3e.
- **The NOR2 cell has fixed 2 µm widths** for all four transistors instead of using Wn/Wp. It's used in the counter and in the full adder's OR gate (on the carry path). Two consequences: its series PMOS pair is relatively weak, which slows the carry's rising edge, and a sweep of Wn/Wp in Tasks 4–6 won't resize it. Worth noting in the report or fixing if the group re-sizes.
- **ATAN_ROM bit 3** is made by an inverter with its input tied to VDD (always 0). Tying the output straight to GND would save 2 transistors. This is negligible but tidy.
- **Design checks confirmed from the netlist:** the X load mux constant is GND VDD GND VDD = 0101 = K ✓; the Y load value is 0000 ✓; ADDSUB carry-in = SUB ✓; X and Z use SUB = NOT z<3>, and Y uses SUB = z<3> ✓ (correct CORDIC rotation directions); the shifter sign-extends via A<3> ✓.

---

## 6. f_min sweep (θ = 0100, Tclk = 100n 1u 10u 100u 1m 10m)
Evidence: `08_fmin_sweep/01_Tclk_100n.png` … `04_Tclk_100u.png`

| Tclk | f | x5, y5 | Pavg | E_comp | E_comp predicted (54.24 pJ + P_leak·5·Tclk) | tcq_y | Result |
|---|---|---|---|---|---|---|---|
| 100 ns | 10 MHz | 7, 4 | 108.7 µW | 54.37 pJ | 54.24 pJ | 176.2 ps | ✓ pass |
| 1 µs | 1 MHz | 7, 4 | 10.92 µW | 54.58 pJ | 54.28 pJ | 175.3 ps | ✓ pass |
| 10 µs | 100 kHz | 7, 4 | 1.094 µW | 54.68 pJ | 54.66 pJ | 173.1 ps | ✓ pass |
| 100 µs | 10 kHz | 7, 4 | 116.6 nW | 58.30 pJ | 58.47 pJ | 168.7 ps | ✓ pass |
| 1 ms | 1 kHz | — | — | — | ≈ 96 pJ | — | not completed (run cancelled, runtime) |
| 10 ms | 100 Hz | — | — | — | ≈ 0.48 nJ | — | not completed (run cancelled, runtime) |

All four completed points give x3–x5 = 7 7 7 and y3–y5 = 3 4 4, with P_leak = 8.464 nW.

- **Measured at Tclk = 100 µs (10 kHz):** Pavg = 116.6 nW, E_comp = 58.3 pJ, Latency = 500 µs, EDP = 29.15 × 10⁻¹⁵ J·s, P_leak = 8.464 nW (`08_fmin_sweep/04_Tclk_100u.png`).
  - **Leakage now shows up in the energy:** E_comp rose from 54.2 pJ (fast clocks) to 58.3 pJ (+4.1 pJ). Leakage over the 500 µs computation is 8.464 nW × 500 µs = 4.23 pJ, which matches the increase almost exactly. This confirms the energy model E_comp ≈ E_dynamic + P_leak × 5·Tclk.
  - Extrapolated: at Tclk = 1 ms, E_comp ≈ 54.2 + 42.3 ≈ 96 pJ (leakage ≈ dynamic); at 10 ms, ≈ 0.48 nJ (leakage dominates). Energy-optimal operation is therefore at fast clocks; below ≈ 1 kHz most of the energy is wasted as leakage.
  - **The energy model holds across the whole sweep:** the predicted column matches the measured E_comp to within 0.3 pJ at every point.
  - **The clock-to-Q delay drifts steadily as the clock slows:** 176.2 → 175.3 → 173.1 → 168.7 ps. The longer each clock phase, the further the flip-flops' floating internal nodes drift before the next edge. This is the retention mechanism starting to show, while the function is still correct.
- **Result: verified functional down to 10 kHz (Tclk = 100 µs), so f_min ≤ 10 kHz.** Lower frequencies were not simulated: the ms-range points needed hours of runtime and were cancelled. Report this as a limitation.
- Why a lower limit is expected: the DFF is a TSPC-style dynamic flip-flop, so Q is held as charge on a floating node during the clock-low phase (Tclk/2). With pA-level leakage on fF-level nodes, retention is estimated at ~1 ms, so failure, if any, should appear around Tclk = 1–10 ms.
- Runtime note: the ms-range points simulate 6–60 ms of circuit time with 100 ps edges and allpub saving, so they take hours. Saving only the needed signals and using errpreset = liberal would shorten them if the group wants to extend this later.
- Suggested report wording: "The design was verified functional from 10 kHz to 556 MHz. Because the flip-flop stores state dynamically, a lower frequency limit is expected; from the measured leakage (≈ 8.5 nW total) the retention time is estimated at ~1 ms, so failure is expected only below ~1 kHz. This was not simulated due to runtime." 

---

## 7. Task 3 summary (gpdk180, TT, VDD = 1.8 V, 27 °C, Wn = 1 µm, Wp = 2 µm, L = 180 nm, 10 fF output loads)

| Metric | Value | Notes |
|---|---|---|
| Function | ✓ correct | θ = 0100 → cos 0111 (0.875), sin 0100 (0.5); matches the bit-accurate model |
| Critical path | X path: REG4(Y) → SHIFT4 → ADDSUB4 → MUX2_4 → REG4(X) | ADDSUB4 43 %, shifter 33 %, clk→Q 15 %, mux 9 % |
| Worst arrival time (arr_x) | 1.352 ns (θ = 1100); 1.196 ns (θ = 0100) | data-dependent carry ripple |
| Tclk,min | **1.80 ns** | worst of the two test angles |
| **f_max** | **≈ 556 MHz** | 588 MHz for θ = 0100 |
| f_min | **≤ 10 kHz** | verified to Tclk = 100 µs; lower not simulated |
| Latency | 5 clock cycles (50 ns @ 100 MHz, 18 ns @ 278 MHz) | 1 load + 4 iterations |
| Throughput | 1 result per 5 cycles (≈ 111 M results/s at f_max) | |
| Avg power @ 100 MHz | 1.085 mW | |
| Avg power @ 278 MHz (f_max/2) | 3.009 mW | scales linearly with f |
| Avg power near f_max | 6.0 mW (θ = 0100, 588 MHz); 7.2 mW (θ = 1100, 556 MHz) | |
| Energy per result | **≈ 54.2 pJ** (θ = 0100); 68.4 pJ (θ = 1100) | data-dependent; constant with frequency at fast clocks; 58.3 pJ at 10 kHz as leakage adds P_leak × 5·Tclk |
| EDP | 2.71 × 10⁻¹⁸ J·s @ 100 MHz; 0.975 × 10⁻¹⁸ J·s @ 278 MHz | faster clock = better EDP at fixed VDD |
| Leakage power | 8.43–8.46 nW (reset state, depends on θ) | ≈ 0.0008 % of dynamic power at 100 MHz |
| Transistor count | **1386** (700 N, 686 P) | ADDSUB4 ×3 = 57 % |
| Gate area ΣW·L | **378 µm²** | schematic-level metric (no layout) |
| Known limitation | x/y overflow at ±1.0 (no guard bit) | e.g. θ = 1100 gives cos = 1000 (−1.0) |
