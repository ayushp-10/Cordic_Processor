# Analysis 4: Process Corner Analysis

Related: [Pending Analysis](README.md) · Procedure: Task 4 - Corner Analysis · Prev: [Analysis 3 - CORDIC_TOP Performance](03_Full_Chip_Performance.md) · Next: [Analysis 5 - PVT Sensitivity](05_PVT.md)

## What this analysis is about

Manufactured transistors never match the typical model exactly. One wafer may come out with faster or slower NMOS and/or PMOS. **Process corners** are the foundry's bounding cases for this. This analysis checks how the **TSPC flip-flop** and the **complete CORDIC_TOP** behave at all five corners, with VDD (1.8 V) and temperature (27 °C) held fixed:
- How much do speed and power move?
- Does anything stop working?

![Process_corners.svg](../Simulations/Process_Corners/Process_corners.svg)

| Corner | NMOS | PMOS | What to expect |
|---|---|---|---|
| NN | typical | typical | reference |
| FF | fast | fast | fastest, highest power |
| SS | slow | slow | slowest |
| FS | **fast** | **slow** | rising edges slower (weak pull-up) |
| SF | **slow** | **fast** | falling edges slower (weak pull-down) |

FS and SF matter most for the **TSPC flip-flop**. Its stages rely on the PMOS and NMOS of one stage racing each other, so a strong/weak mismatch is where it is most likely to break.

## What it measures

| Block | Metrics |
|---|---|
| TSPC DFF (in `TB_REG4`, bit Q<3>) | tcq_LH, tcq_HL, setup time, P_avg, pass/fail; internal node waveforms at FS / SF |
| CORDIC_TOP (θ = 0100) | max arrival (arr_x), f_max from a Tclk sweep, P_avg and E_comp at 100 MHz, pass/fail |

**Conditions:** gpdk180 sections NN/FF/SS/FS/SF, VDD = 1.8 V, 27 °C, Wn = 1 µm, Wp = 2 µm, L = 180 nm, ADE XL.

## Results

### 1. CORDIC_TOP across corners

| Corner | max arrival (ps) | Tclk,min | **f_max (MHz)** | P_avg @ 100 MHz (µW) | E_comp (pJ) | Functional |
|---|---|---|---|---|---|---|
| FF | 892.6 | 1.4 ns | **714** | 1150 | 57.50 | ✅ |
| NN | 1130 | 1.6 ns | 625 | 1095 | 54.76 | ✅ |
| FS | 1115 | 1.6 ns | 625 | 1121 | 56.04 | ✅ |
| SF | 1193 | 1.8 ns | 556 | 980.4 | 49.02 | ✅ |
| SS | 1487 | 2.1 ns | **476** | 1043 | 52.17 | ✅ |

**Change relative to NN:**

| Corner | arrival | f_max | P_avg |
|---|---|---|---|
| FF | −21.0 % | +14 % | +5.0 % |
| SS | **+31.6 %** | **−24 %** | −4.7 % |
| FS | −1.3 % | 0 % | +2.4 % |
| SF | +5.6 % | −11 % | −10.5 % |

![01_CORDIC_5corners_Tclk10n.png](../Simulations/Process_Corners/01_CORDIC_5corners_Tclk10n.png)

![08_CORDIC_Tclk_refined_1p8n_2p1n.png](../Simulations/Process_Corners/08_CORDIC_Tclk_refined_1p8n_2p1n.png)

*Refined Tclk sweep: SF starts passing at 1.8 ns and SS at 2.1 ns.*

**What the data says about the circuit:**
- **All five corners are functional at 100 MHz.** The design is robust to process variation at a relaxed clock.
- **The trend matches theory:** SS is slowest (476 MHz) and FF is fastest (714 MHz) with the most power. The delay spread of −21 % / +32 % is the usual ±20–30 % for 180 nm.
- **SF limits the speed more than FS** (556 vs 625 MHz). The critical path is NMOS-heavy: the adder's NAND pull-down stacks and the TSPC evaluate stacks. Weakening the NMOS (SF) slows it down. Weakening the PMOS (FS) hardly changes anything, and FS behaves almost like NN.
- **Power moves much less than speed** (−10 % … +5 %). E_comp stays at 49–58 pJ in every corner. The switched capacitance is set by the layout and changes little between corners.
- The X path fails first at every corner, as at nominal. For example, at SS / 2 ns the outputs are x5 = 15 and y5 = 3.
- If the chip must work at **every** process corner (VDD and temperature still nominal), the clock is limited by **SS: ≈ 476 MHz**.

### 2. TSPC flip-flop across corners

| Corner | tcq_LH (ps) | tcq_HL (ps) | tsetup (ps) | P_avg (µW) | Pass |
|---|---|---|---|---|---|
| FF | 137.5 | 144.6 | 100 | 108.9 | ✅ |
| NN | 167.4 | 177.3 | 100 | 79.96 | ✅ |
| FS | **188.4** | 163.7 | 100 | 65.69 | ✅ |
| SF | 158.6 | **196.1** | 100 | 79.16 | ✅ |
| SS | 203.0 | 218.9 | 100 | 57.74 | ✅ |

**tsetup** uses the 10 %-tcq rule. With "Q still correct" as the only criterion, the setup time would be 50 ps at NN, FF and SF. The sweep steps are coarse (0 / 20 / 50 / 100 / 200 / 500 ps), so 100 ps is an upper bound.

![10_DFF_tsu_sweep_0_to_200p.png](../Simulations/Process_Corners/10_DFF_tsu_sweep_0_to_200p.png)

**What the data says about the circuit:**
- **FS slows the rising output** (tcq_LH 188 ps, weak PMOS pull-up). **SF slows the falling output** (tcq_HL 196 ps, weak NMOS pull-down). Each skewed corner hurts exactly the edge driven by its weak device.
- The spread from NN is about ±15 %; at SS it is +21–23 %.
- **The setup time stays at about 100 ps in every corner.** At 50 ps, FS and SS no longer capture correctly. FF, NN and SF still capture, but tcq_HL rises to 227 ps, 2.66 ns and 363 ps, so 50 ps is not a valid setup.

### 3. FS / SF internal-node check of the TSPC flip-flop

| Check | Result |
|---|---|
| Y node precharges to VDD with CLK = 0 (risk: weak PMOS, FS) | ✅ reaches ≈ 1.8 V in every corner |
| Y discharges fully with CLK = 1 (risk: weak NMOS, SF) | ✅ reaches 0 V well before CLK falls |
| Glitches on Q | none. Z dips slightly at the CLK edges (normal TSPC race) but stays far above VDD/2 |
| Q correct | ✅ in all corners |

![13_DFF_FS_SF_waveforms_XYZ_Q.png](../Simulations/Process_Corners/13_DFF_FS_SF_waveforms_XYZ_Q.png)

**What it tells us:** in FS and SF the precharge and evaluate phases complete with plenty of margin at 10 ns. The TSPC flip-flop is **not ratio-sensitive enough to fail** in the skewed corners at nominal VDD, and no slower-clock rerun was needed.

## Key takeaways

- ✅ **CORDIC_TOP and its TSPC flip-flop work at all five process corners** at 100 MHz.
- f_max ranges from **476 MHz (SS) to 714 MHz (FF)**. SS sets the process-only speed limit.
- Among the skewed corners, **SF is worse than FS** for the processor (−11 % f_max), because the critical logic is NMOS-dominated.
- Power changes by only about ±10 % across corners, so process mainly affects **speed**, not energy.
- Analysis 5 adds VDD and temperature on top of these corners.

> Note: the NN values here (arr_x 1130 ps, f_max 625 MHz) come from the same testbench as Analysis 5 (`CORDIC_TOP_test`). Analysis 3 used `CORDIC_TOP_test_loaded` with 10 fF output loads and found 1196 ps / 588 MHz at NN. Compare numbers only within the same testbench.
