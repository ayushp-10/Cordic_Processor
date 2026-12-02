# ATAN_ROM (2X4_ATAN_ROM) — Task 2 Measurement Record

## 1. Test conditions

| Parameter | Value |
|---|---:|
| Technology / PDK | gpdk180 |
| Model section | NN (TT) — confirm against `section=` in the generated netlist |
| Supply voltage, \(V_{DD}\) | 1.8 V |
| Temperature | 27 °C |
| Input period, \(T_p\) | 10 ns |
| Input frequency, \(1/T_p\) | 100 MHz |
| Rise/fall time, \(t_r\) | 100 ps |
| Output load capacitance, \(C_L\) | 5 fF per output bit (`C_B<3:0>`) |
| Design variables | Wp = 3 µm, Wn = 1 µm, Lp = Ln = 180 nm |
| FO4 load | Four `cmos_inverter` inputs on measured output bit `B<1>`; powered from `vdd_ld` |

DUT: `ATAN_ROM` (symbol label `2X4_ATAN_ROM`; pins `S0`, `S1`, `B<3:0>`, `VDD`, `VSS`). Testbench cell: `TB_ATAN_ROM_Task2` (copied from `TB_Shifter_Task2`).

### Function — \(\arctan(2^{-i})\) in Q1.3

| i (S1 S0) | B<3:0> |
|---|---|
| 00 | 0110 |
| 01 | 0100 |
| 10 | 0010 |
| 11 | 0001 |

So \(B_3 = 0\), \(B_2 = \overline{S_1}\), \(B_1 = \overline{S_0}\), \(B_0 = S_1 \cdot S_0\).

## 2. Stimulus

| Source | Type | Setting |
|---|---|---|
| `V_DD` | vdc | VDD on `vdd` (DUT only) |
| `V_LD` | vdc | VDD on `vdd_ld` (FO4 loads only) |
| `V_S0` → `S0` | vpulse | 0 → VDD, Delay = Tp/4, Rise = Fall = tr, Width = Tp/2 − tr, Period = Tp; DC voltage = s0·VDD (DC runs only) |
| `V_S1` → `S1` | vdc | s1·VDD |

Design variables: VDD = 1.8, Tp = 10n, tr = 100p, CL = 5f, s1 = 0/1, s0 = 0 (plus Wp, Lp, Wn, Ln). Transient stop = 60 ns, conservative.

## 3. Case 1 — s1 = 0, S0 toggling (i = 0 ↔ 1)

Expected: S0 0 → 1 gives B: `0110 → 0100`. Only B<1> changes (falls); inverting path.

ADE state: `rom_s1_0`.

| Raw measurement | Value |
|---|---:|
| \(t_{pHL}\) (`tpHL_S0_B1`): S0 rising → B<1> falling | 77.0063 ps |
| \(t_{pLH}\) (`tpLH_S0_B1`): S0 falling → B<1> rising | 81.0335 ps |
| `B2_check` = B<2> at 2·Tp | 1.8 V |
| `B3_check` = B<3> at 2·Tp | 2.46 nV (logic 0) |
| \(P_{avg}\) (window Tp → 3·Tp, `V_DD` only) | 15.0463 µW |

Expressions:

```
tpHL_S0_B1  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/B<1>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
tpLH_S0_B1  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "falling" ?nth1 1 ?wf2 VT("/B<1>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
B2_check    value(VT("/B<2>") 2*VAR("Tp"))
B3_check    value(VT("/B<3>") 2*VAR("Tp"))
Pavg        -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tp") 3*VAR("Tp")))
```

Functional check (waveform `ATAN_ROM_case1_s1_0.png`): S1 held at 0 V; B<1> falls on every S0 rising edge and rises on every S0 falling edge; B<2> stays at 1.8 V; B<3> and B<0> stay at ≈ 0 V (small coupling glitches at S0 edges). B = 0110 ↔ 0100 as expected.

B<1> is a single inverter stage (\(B_1 = \overline{S_0}\)), so this path is the fastest of all Task 2 blocks even with the FO4 load.

## 4. Case 2 — s1 = 1, S0 toggling (i = 2 ↔ 3)

Expected: S0 0 → 1 gives B: `0010 → 0001`. B<1> falls (same inverter) and B<0> rises (AND2 path — NAND2 + INV).

| Raw measurement | Value |
|---|---:|
| `tpLH_S0_B0`: S0 rising → B<0> rising | 98.2705 ps |
| `tpHL_S0_B0`: S0 falling → B<0> falling | 81.8747 ps |
| `B2_check`, `B3_check` | 2.46 nV, 2.46 nV (both logic 0) |
| \(P_{avg}\) (window Tp → 3·Tp, `V_DD` only) | 25.8628 µW |

ADE state: `rom_s1_1`.

```
tpLH_S0_B0  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/B<0>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tpHL_S0_B0  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "falling" ?nth1 1 ?wf2 VT("/B<0>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
```

Functional check (waveform `ATAN_ROM_case2_s1_1.png`): S1 held at 1.8 V; B<0> rises on every S0 rising edge and falls on every S0 falling edge; B<1> toggles opposite to S0; B<3> and B<2> stay at ≈ 0 V. B = 0010 ↔ 0001 as expected.

The AND2 path (NAND2 + INV, two stages) is slower than the single-inverter B<1> path even though B<0> carries only C_L = 5 fF and no FO4 load. P_avg is higher than case 1 because two output bits (B<1> and B<0>) switch on every S0 edge.

## 5. Calculated transient metrics

\[
t_p=\frac{t_{pLH}+t_{pHL}}{2},\qquad PDP=P_{avg}\times t_p
\]

| Metric | Case 1: S0 → B<1> (INV path) | Case 2: S0 → B<0> (AND2 path) |
|---|---:|---:|
| \(t_{pLH}\) | 81.0335 ps | 98.2705 ps |
| \(t_{pHL}\) | 77.0063 ps | 81.8747 ps |
| **\(t_p\)** | **79.020 ps** | **90.073 ps** |
| \(P_{avg}\) @ 100 MHz | 15.0463 µW | 25.8628 µW |
| **PDP** | **1189.0 aJ = 1.189 fJ** | **2329.5 aJ = 2.330 fJ** |

**Unit clarification:** \(1\,\mu W \cdot 1\,ps = 1\,aJ\); divide by 1000 for fJ.

## 6. Leakage

\[
P_{leak}=-V_{DD}\,I_{DC}("/V\_DD/PLUS")
\]

DC operating point, transient disabled; s1 = 1 held, S0 set with the design variable `s0` (V_S0 DC voltage = s0·VDD), so the AND2 path is measured in both states.

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| s1 = 1, S0 = 0 V (B = 0010) | 85.5202 pW |
| s1 = 1, S0 = 1.8 V (B = 0001) | 72.6288 pW |
| **Average** | **79.075 pW ≈ 0.079 nW** |

\[
P_{leak}=\frac{85.5202+72.6288}{2}=\boxed{79.075\ pW}
\]

## 7. Transistor count and area

Output of the netlist area-count utility on `~/simulation/TB_ATAN_ROM_Task2/spectre/schematic/netlist/input.scs`:

| Cell | NMOS | PMOS | Total | \(\sum WL\) (µm²) |
|---|---:|---:|---:|---:|
| `cmos_inverter` (also the FO4 load cell) | 1 | 1 | 2 | 0.720 |
| `nand_gate` | 2 | 2 | 4 | 1.440 |
| **`ATAN_ROM`** | **6** | **6** | **12** | **4.320** |

Hierarchy (consistent with the counts and area): 4 × INV (8T, 2.88 µm²) + 1 × NAND2 (4T, 1.44 µm²) = **12 MOSFETs, 4.32 µm²**:
- \(B_3\): tie-low inverter (input tied to VDD) → constant 0
- \(B_2 = \overline{S_1}\): inverter
- \(B_1 = \overline{S_0}\): inverter
- \(B_0 = S_1 S_0\): NAND2 + inverter (AND2)

Handout expectation: 2 INV + AND2 = 10 transistors. The netlist has 2 more because B<3> is driven by a tie-low inverter instead of being wired straight to ground.

Hand check (\(W_p\) = 3 µm, \(W_n\) = 1 µm, L = 180 nm):

\[
\sum WL = 6(3)(0.18) + 6(1)(0.18) = 3.24 + 1.08 = \boxed{4.32\ \mu m^2}
\]

The four FO4 load inverters sit outside the DUT hierarchy and are excluded.

## 8. Consolidated results

| ATAN_ROM path | \(t_{pLH}\) (ps) | \(t_{pHL}\) (ps) | \(t_p\) (ps) | \(P_{avg}\) (µW) | \(P_{leak}\) | PDP (fJ) |
|---|---:|---:|---:|---:|---:|---:|
| S0 → B<1> (s1 = 0) | 81.0335 | 77.0063 | 79.020 | 15.0463 | 79.075 pW | 1.189 |
| S0 → B<0> (s1 = 1) | 98.2705 | 81.8747 | 90.073 | 25.8628 | 79.075 pW | 2.330 |

| Area metric | Result |
|---|---:|
| DUT transistor count | **12 MOSFETs** (6 NMOS + 6 PMOS) |
| DUT \(\sum WL\) | **4.32 µm²** |

## 9. Notes

- Transient stop time is 60 ns (6·Tp), as in the other combinational testbenches; measurements use the first S0 edges and the Tp → 3·Tp power window.
