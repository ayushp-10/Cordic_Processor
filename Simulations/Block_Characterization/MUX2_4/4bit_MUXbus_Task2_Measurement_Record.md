# 4bit_MUXbus (MUX2_4) — Task 2 Measurement Record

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
| Design variables carried over | Wp = 3 µm, Wn = 1 µm, Lp = Ln = 180 nm |
| FO4 load | Four `cmos_inverter` inputs on measured output bit `Y<3>`; powered from `vdd_ld` |

DUT: `4bit_MUXbus` (the project's MUX2_4 — four 2:1 multiplexers, pins `A<3:0>`, `B<3:0>`, `S`, `Y<3:0>`). Testbench cell: `TB_MUX2_4_Task2` (copied from `TB_common_Task2`; ADE state `base_state`).

## 2. Stimulus

| Source | Type | Run 1 (data path) | Run 2 (select path) |
|---|---|---|---|
| `V_DD` | vdc | VDD on `vdd` (DUT only) | same |
| `V_LD` | vdc | VDD on `vdd_ld` (FO4 loads only) | same |
| `V_DA` → `<*4>DA` → `A<3:0>` | vpulse | 0 → VDD, Delay = Tp/4, Rise = Fall = tr, Width = Tp/2 − tr, Period = Tp | held at VDD (Voltage 1 = Voltage 2 = VDD) |
| `V_DB` → `<*4>DB` → `B<3:0>` | vdc | db·VDD, db = 0 | db = 0 |
| `V_S` → `S` | vdc / vpulse | s·VDD, s = 0 (selects A) | vpulse, same settings as V_DA |

Design variables: VDD = 1.8, Tp = 10n, tr = 100p, CL = 5f, s = 0, db = 0 (plus Wp, Lp, Wn, Ln).

## 3. Run 1 — data path A → Y<3>

Configuration: S = 0 (A selected), B = 0000, DA pulsing → Y<3:0> follows A: `0000 ↔ 1111`.

ADE state: `mux_run1`.

| Raw measurement | Value |
|---|---:|
| \(t_{pLH}\) (`tpLH_A`): DA rising → Y<3> rising | 158.98 ps |
| \(t_{pHL}\) (`tpHL_A`): DA falling → Y<3> falling | 167.528 ps |
| \(P_{avg}\) (window Tp → 3·Tp, `V_DD` only) | 63.4349 µW |

Expressions:

```
tpLH_A  delay(?wf1 VT("/DA") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/Y<3>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tpHL_A  delay(?wf1 VT("/DA") ?value1 VAR("VDD")/2 ?edge1 "falling" ?nth1 1 ?wf2 VT("/Y<3>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
Pavg    -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tp") 3*VAR("Tp")))
```

Functional check (waveform `MUX2_4_run1_A_to_Y.png`): S held at 0 V; all four outputs Y<3:0> follow DA (rising at 2.5, 12.5, 22.5 ns …), non-inverting; Y<3> edges slightly slower than Y<2:0> because of the FO4 load. V_DD current spikes only at DA transitions.

## 4. Run 2 — select path S → Y<3>

Configuration: A = 1111 (DA held at VDD), B = 0000 (db = 0), S pulsing → S = 0 gives Y = 1111, S = 1 gives Y = 0000. S rising → Y<3> falling.

| Raw measurement | Value |
|---|---:|
| \(t_{pLH}\) (`tpLH_S`): S falling → Y<3> rising | 199.196 ps |
| \(t_{pHL}\) (`tpHL_S`): S rising → Y<3> falling | 205.992 ps |
| \(P_{avg}\) (window Tp → 3·Tp, `V_DD` only) | 88.1787 µW |

ADE state: `mux_run2`.

Expressions:

```
tpHL_S  delay(?wf1 VT("/S") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 1 ?wf2 VT("/Y<3>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
tpLH_S  delay(?wf1 VT("/S") ?value1 VAR("VDD")/2 ?edge1 "falling" ?nth1 1 ?wf2 VT("/Y<3>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
Pavg    -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tp") 3*VAR("Tp")))
```

Functional check (waveform `MUX2_4_run2_S_to_Y.png`): DA held at 1.8 V; S pulsing; all four outputs Y<3:0> fall when S rises (B = 0000 selected) and rise when S falls (A = 1111 selected) — inverting path as expected.

The select path is slower than the data path (≈ 203 ps vs ≈ 163 ps) because S passes through the MUX's internal inverter (Sb) before the NAND stage. P_avg is higher (88.2 µW vs 63.4 µW) because each S edge switches the select inverters and both NAND branches in all four MUX2 cells.

## 5. Calculated transient metrics

\[
t_p=\frac{t_{pLH}+t_{pHL}}{2},\qquad PDP=P_{avg}\times t_p
\]

| Metric | Data path: A → Y<3> | Select path: S → Y<3> |
|---|---:|---:|
| \(t_{pLH}\) | 158.98 ps | 199.196 ps |
| \(t_{pHL}\) | 167.528 ps | 205.992 ps |
| **\(t_p\)** | **163.254 ps** | **202.594 ps** |
| \(P_{avg}\) @ 100 MHz | 63.4349 µW | 88.1787 µW |
| **PDP** | **10356.0 aJ = 10.356 fJ** | **17864.5 aJ = 17.864 fJ** |

**Unit clarification:** \(1\,\mu W \cdot 1\,ps = 1\,aJ\); divide by 1000 for fJ.

## 6. Leakage

\[
P_{leak}=-V_{DD}\,I_{DC}("/V\_DD/PLUS")
\]

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| A = 1111, B = 0000, S = 0 V (Y = 1111) | 323.651 pW |
| A = 1111, B = 0000, S = 1.8 V (Y = 0000) | 308.951 pW |
| **Average** | **316.301 pW ≈ 0.316 nW** |

\[
P_{leak}=\frac{323.651+308.951}{2}=\boxed{316.301\ pW}
\]

Note: after converting `V_S` from vdc to vpulse, its *DC voltage* field kept `s*VDD`, which the DC analysis uses instead of Voltage 1. S was therefore switched for the leakage runs with the design variable `s` (0 / 1).

## 7. Transistor count and area

Output of the netlist area-count utility on `~/simulation/TB_MUX2_4_Task2/spectre/schematic/netlist/input.scs`:

| Cell | NMOS | PMOS | Total | \(\sum WL\) (µm²) |
|---|---:|---:|---:|---:|
| `cmos_inverter` (inverter inside MUX, and FO4 load cell) | 1 | 1 | 2 | 0.720 |
| `nand_gate` | 2 | 2 | 4 | 1.440 |
| `MUX` (one 2:1 MUX) | 7 | 7 | 14 | 5.040 |
| **`4bit_MUXbus`** (netlisted as `VLSI_Project_4bit_MUXbus_schematic`) | **28** | **28** | **56** | **20.160** |

Hierarchy: `4bit_MUXbus` = 4 × `MUX`; `MUX` = 3 × `nand_gate` + 1 × `cmos_inverter` = 14 MOSFETs. Total = 56, matching the handout expectation (4 × MUX2 = 56).

Hand check (\(W_p\) = 3 µm, \(W_n\) = 1 µm, L = 180 nm):

\[
\sum WL = 28(3)(0.18) + 28(1)(0.18) = 15.12 + 5.04 = \boxed{20.16\ \mu m^2}
\]

The netlist name differs from the cell name because Spectre subcircuit names cannot start with a digit, so the netlister prefixes the library and view. The four FO4 load inverters sit outside the DUT hierarchy and are excluded.

## 8. Consolidated results

| MUX2_4 path | \(t_{pLH}\) (ps) | \(t_{pHL}\) (ps) | \(t_p\) (ps) | \(P_{avg}\) (µW) | \(P_{leak}\) | PDP (fJ) |
|---|---:|---:|---:|---:|---:|---:|
| Data: A → Y<3> | 158.98 | 167.528 | 163.254 | 63.4349 | 316.301 pW | 10.356 |
| Select: S → Y<3> | 199.196 | 205.992 | 202.594 | 88.1787 | 316.301 pW | 17.864 |

| Area metric | Result |
|---|---:|
| DUT transistor count | **56 MOSFETs** (28 NMOS + 28 PMOS) |
| DUT \(\sum WL\) | **20.16 µm²** |

## 9. Notes

- Both runs were simulated to 60 ns (6·Tp; the ADE L stop-time field would not accept the expression `3*Tp`). Measurements use the first input edges and the Tp → 3·Tp power window, so results are the same as with a 30 ns stop time.
- In CORDIC_TOP, S = LOAD changes only once, so the data path (A → Y) is the one on the critical path; the select path is reported for completeness.
