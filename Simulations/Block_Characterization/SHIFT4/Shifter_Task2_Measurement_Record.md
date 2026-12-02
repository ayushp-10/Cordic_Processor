# Shifter (SHIFT4) — Task 2 Measurement Record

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
| Output load capacitance, \(C_L\) | 5 fF per output bit (`C_Y<3:0>`) |
| Design variables | Wp = 3 µm, Wn = 1 µm, Lp = Ln = 180 nm |
| FO4 load | Four `cmos_inverter` inputs on measured output bit `Y<2>`; powered from `vdd_ld` |

DUT: `shifter` (SHIFT4 — 4-bit arithmetic right shifter; pins `A<3:0>`, `S<1:0>`, `Y<3:0>`, `VDD`, `GND`). Testbench cell: `TB_Shifter_Task2` (copied from `TB_MUX2_4_Task2`).

## 2. Stimulus

| Source / label | Type | Setting |
|---|---|---|
| `V_DD` | vdc | VDD on `vdd` (DUT only) |
| `V_LD` | vdc | VDD on `vdd_ld` (FO4 loads only) |
| `A<3:0>` label | constant | `vdd,gnd!,vdd,gnd!` → A = 1010 (−0.75, negative to exercise sign extension) |
| `V_S0` → `S0` → `S<0>` | vpulse | 0 → VDD, Delay = Tp/4, Rise = Fall = tr, Width = Tp/2 − tr, Period = Tp; DC voltage = s0·VDD (DC runs only) |
| `V_S1` → `S1` → `S<1>` | vdc | s1·VDD |

`S<1:0>` label: `S1,S0`. Design variables: VDD = 1.8, Tp = 10n, tr = 100p, CL = 5f, s1 = 0/1, s0 = 0 (plus Wp, Lp, Wn, Ln). Transient stop = 60 ns, conservative.

## 3. Case 1 — s1 = 0, S0 toggling (shift by 0 ↔ 1)

Expected: S0 0 → 1 gives Y: `1010 → 1101`. Y<2> rises, Y<1> falls, Y<0> rises, Y<3> stays 1.

ADE state: `shift_s1_0`.

| Raw measurement | Value |
|---|---:|
| \(t_{pLH}\) (`tpLH_S0_Y2`): S0 rising → Y<2> rising | 284.619 ps |
| \(t_{pHL}\) (`tpHL_S0_Y1`): S0 rising → Y<1> falling | 259.245 ps |
| Extra (`tpHL_S0_Y2`): S0 falling → Y<2> falling | 299.129 ps |
| `Y3_check` = Y<3> at 2·Tp | 1.8 V |
| \(P_{avg}\) (window Tp → 3·Tp, `V_DD` only) | 109.458 µW |

Expressions:

```
tpLH_S0_Y2  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/Y<2>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tpHL_S0_Y1  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/Y<1>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
tpHL_S0_Y2  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "falling" ?nth1 1 ?wf2 VT("/Y<2>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
Y3_check    value(VT("/Y<3>") 2*VAR("Tp"))
Pavg        -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tp") 3*VAR("Tp")))
```

Functional check (waveform `Shifter_case1_s1_0.png`): S1 held at 0 V; on each S0 rising edge Y<2> and Y<0> rise and Y<1> falls (Y = 1010 → 1101), reversing on S0 falling. Y<3> stays at 1.8 V throughout — the sign bit is preserved. (The Y<3> plot axis auto-scales to a range of a few µV, so the small coupling glitches at each S0 edge look large on screen; `Y3_check` = 1.8 V.)

## 4. Case 2 — s1 = 1, S0 toggling (shift by 2 ↔ 3)

Expected: S0 0 → 1 gives Y: `1110 → 1111`. Only Y<0> changes (rises); this path goes through both MUX levels.

| Raw measurement | Value |
|---|---:|
| `tpLH_S0_Y0`: S0 rising → Y<0> rising | 232.121 ps |
| Extra `tpHL_S0_Y0`: S0 falling → Y<0> falling | 240.215 ps |
| `Y3_check` | 1.8 V |
| \(P_{avg}\) (window Tp → 3·Tp, `V_DD` only) | 70.6766 µW |

ADE state: `shift_s1_1`.

```
tpLH_S0_Y0  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/Y<0>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tpHL_S0_Y0  delay(?wf1 VT("/S0") ?value1 VAR("VDD")/2 ?edge1 "falling" ?nth1 1 ?wf2 VT("/Y<0>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
```

Functional check (waveform `Shifter_case2_s1_1.png`): S1 held at 1.8 V; Y<0> rises on every S0 rising edge and falls on every S0 falling edge (Y = 1110 ↔ 1111). Y<3:1> stay at 1.8 V, with sub-millivolt coupling glitches at the S0 edges (plot axes auto-scaled to ±0.4 mV).

Y<0> is faster than Y<2> in case 1 even though it passes through both MUX levels, because Y<0> carries only C_L = 5 fF while Y<2> also drives the FO4 load. P_avg is lower than case 1 because only one output bit switches.

## 5. Calculated transient metrics

\[
t_p=\frac{t_{pLH}+t_{pHL}}{2},\qquad PDP=P_{avg}\times t_p
\]

| Metric | Case 1, handout definition (Y<2> rise / Y<1> fall) | Case 1, both edges on FO4 bit Y<2> | Case 2 (Y<0>) |
|---|---:|---:|---:|
| \(t_{pLH}\) | 284.619 ps | 284.619 ps | 232.121 ps |
| \(t_{pHL}\) | 259.245 ps | 299.129 ps | 240.215 ps |
| **\(t_p\)** | **271.932 ps** | **291.874 ps** | **236.168 ps** |
| \(P_{avg}\) @ 100 MHz | 109.458 µW | 109.458 µW | 70.6766 µW |
| **PDP** | **29765.1 aJ = 29.765 fJ** | 31947.9 aJ = 31.948 fJ | **16691.6 aJ = 16.692 fJ** |

**Unit clarification:** \(1\,\mu W \cdot 1\,ps = 1\,aJ\); divide by 1000 for fJ.

## 6. Leakage

\[
P_{leak}=-V_{DD}\,I_{DC}("/V\_DD/PLUS")
\]

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| s1 = 0, S0 = 0 V (Y = 1010) | 628.096 pW |
| s1 = 0, S0 = 1.8 V (Y = 1101) | 537.783 pW |
| **Average** | **582.940 pW ≈ 0.583 nW** |

\[
P_{leak}=\frac{628.096+537.783}{2}=\boxed{582.940\ pW}
\]

S0 was set for the DC runs with the design variable `s0` (V_S0 DC voltage = s0·VDD).

## 7. Transistor count and area

Output of the netlist area-count utility on `~/simulation/TB_Shifter_Task2/spectre/schematic/netlist/input.scs`:

| Cell | NMOS | PMOS | Total | \(\sum WL\) (µm²) |
|---|---:|---:|---:|---:|
| `cmos_inverter` (also the FO4 load cell) | 1 | 1 | 2 | 0.720 |
| `nand_gate` | 2 | 2 | 4 | 1.440 |
| `MUX` (one 2:1 MUX = 3 NAND2 + INV) | 7 | 7 | 14 | 5.040 |
| **`shifter`** | **44** | **44** | **88** | **31.680** |

Handout expectation: 6 × MUX2 (14T) = 84 transistors, 6 × 5.04 = 30.24 µm². The netlist has **4 more transistors and 1.44 µm² more area** than that — exactly one NAND2 (4T, 1.44 µm²) or two inverters (2 × 2T, 2 × 0.72 µm²) outside the six MUXes. _[Identify from the `shifter` schematic and note it here.]_

Hand check (\(W_p\) = 3 µm, \(W_n\) = 1 µm, L = 180 nm):

\[
\sum WL = 44(3)(0.18) + 44(1)(0.18) = 23.76 + 7.92 = \boxed{31.68\ \mu m^2}
\]

The four FO4 load inverters sit outside the DUT hierarchy and are excluded.

## 8. Consolidated results

| Shifter path | \(t_{pLH}\) (ps) | \(t_{pHL}\) (ps) | \(t_p\) (ps) | \(P_{avg}\) (µW) | \(P_{leak}\) | PDP (fJ) |
|---|---:|---:|---:|---:|---:|---:|
| S0 → Y (s1 = 0; Y<2>↑ / Y<1>↓) | 284.619 | 259.245 | 271.932 | 109.458 | 582.940 pW | 29.765 |
| S0 → Y<0> (s1 = 1) | 232.121 | 240.215 | 236.168 | 70.6766 | 582.940 pW | 16.692 |

| Area metric | Result |
|---|---:|
| DUT transistor count | **88 MOSFETs** (44 NMOS + 44 PMOS) |
| DUT \(\sum WL\) | **31.68 µm²** |

## 9. Notes

- Transient stop time is 60 ns (6·Tp) as in the MUX testbench; measurements use the first S0 edges and the Tp → 3·Tp power window.
- The handout's tpLH and tpHL for case 1 are taken on different bits (Y<2> rising, Y<1> falling); only Y<2> carries the FO4 load. The extra measurement `tpHL_S0_Y2` gives both edges on the loaded bit for comparison.
