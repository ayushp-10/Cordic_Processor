# REG4 — Task 2 Measurement Record

## 1. Test conditions

| Parameter | Value |
|---|---:|
| Technology / PDK | gpdk180 |
| Model section | NN (TT) — confirm against `section=` in the generated netlist |
| Supply voltage, \(V_{DD}\) | 1.8 V |
| Temperature | 27 °C |
| Clock period, \(T_{clk}\) | 10 ns |
| Clock frequency, \(f_{clk}\) | 100 MHz |
| Rise/fall time, \(t_r\) | 100 ps |
| Output load capacitance, \(C_L\) | 5 fF per output bit (`C_Q<3:0>`) |
| NMOS width, \(W_n\) | 1 µm |
| PMOS width, \(W_p\) | 3 µm |
| NMOS length, \(L_n\) | 180 nm |
| PMOS length, \(L_p\) | 180 nm |
| Nominal setup time used, `tsu` | 2 ns |
| FO4 load | Four inverter inputs on measured output bit `Q<3>`; powered from `vdd_ld` |

DUT: `REG4` — four positive-edge-triggered TSPC D flip-flops (`positve_edge_triggered_DFF`) with active-low reset `rst_n`. Testbench cells: `TB_REG4` (transient/setup/leakage runs) and `TB_common_Task2` (identical circuit, used for the area netlist).

## 2. Stimulus

| Source | Type | Setting |
|---|---|---|
| `V_DD` | vdc | VDD on `vdd` (DUT supply only) |
| `V_LD` | vdc | VDD on `vdd_ld` (FO4 load inverters only) |
| `V_CLK` | vpulse | 0 → VDD, Delay = Tclk/2, Rise = Fall = tr, Width = Tclk/2 − tr, Period = Tclk |
| `V_RST` | vpwl (3 pairs) | (0, 0), (Tclk/5, 0), (Tclk/5 + tr, VDD) — reset released at 2 ns while CLK is low |
| `V_D` | vpwl (5 pairs, drives `<*4>D`) | (0, 0), (2.5·Tclk − tsu, 0), (2.5·Tclk − tsu + tr, VDD), (4.5·Tclk − tsu, VDD), (4.5·Tclk − tsu + tr, 0) |

Clock rising edges occur at 5, 15, 25, 35, 45, 55 ns. D rises `tsu` before edge #3 (25 ns) and falls `tsu` before edge #5 (45 ns), so `Q<3:0>` goes `0000 → 1111` at edge #3 and `1111 → 0000` at edge #5.

Transient analysis: stop = 6·Tclk = 60 ns, accuracy = conservative.

## 3. Raw transient measurements

Measured path: \(CLK \rightarrow Q<3>\) (clock-to-Q).

| Raw measurement | Value |
|---|---:|
| \(t_{pLH}\) (`tcq_LH`): rising `/CLK` edge #3 at 25 ns → `/Q<3>` rising | 157.422 ps |
| \(t_{pHL}\) (`tcq_HL`): rising `/CLK` edge #5 at 45 ns → `/Q<3>` falling | 187.81 ps |
| `Q_after3` = `/Q<3>` at 3·Tclk (30 ns) | 1.8 V |
| \(P_{avg}\) (window Tclk → 6·Tclk, 10–60 ns, `V_DD` only) | 39.0473 µW |

ADE L expressions:

```
tcq_LH    delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 3 ?wf2 VT("/Q<3>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tcq_HL    delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 5 ?wf2 VT("/Q<3>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
Q_after3  value(VT("/Q<3>") 3*VAR("Tclk"))
Q_after5  value(VT("/Q<3>") 5*VAR("Tclk"))
Pavg      -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tclk") 6*VAR("Tclk")))
```

## 4. Calculated transient metrics

\[
t_p = t_{cq}=\frac{t_{cq,LH}+t_{cq,HL}}{2}
\]

\[
PDP=P_{avg}\times t_{cq}
\]

| Metric | CLK → Q<3> |
|---|---:|
| \(t_{pLH}\) (`tcq_LH`) | 157.422 ps |
| \(t_{pHL}\) (`tcq_HL`) | 187.81 ps |
| **\(t_p\) (average \(t_{cq}\))** | **172.616 ps** |
| \(P_{avg}\) @ 100 MHz | 39.0473 µW |
| **PDP** | **6740.189 aJ = 6.740 fJ** |

**Unit clarification:** \(1\,\mu W \cdot 1\,ps = 10^{-18}\,J = 1\,aJ\); divide by 1000 for fJ.

For reference, PDP using each edge separately:
- Using \(t_{cq,LH}\): 39.0473 µW × 157.422 ps = 6146.904 aJ = 6.147 fJ
- Using \(t_{cq,HL}\): 39.0473 µW × 187.81 ps = 7333.473 aJ = 7.333 fJ

## 5. Setup time

Criterion (handout): smallest `tsu` (D 50 % → CLK 50 %) for which \(t_{cq}\) increases by no more than 10 % over nominal **and** Q is still correct.

| Edge | Nominal \(t_{cq}\) | 10 % limit |
|---|---:|---:|
| Rising D (`tcq_LH`) | 157.422 ps | 173.16 ps |
| Falling D (`tcq_HL`) | 187.81 ps | 206.59 ps |

### Coarse parametric sweep (`tsu` from −100 ps to ~80 ps, 20 ps steps)

- `tsu` ≤ −40 ps: rising D misses edge #3 and is captured at edge #4 → `tcq_LH` ≈ 10.2 ns, `Q_after3` ≈ 0 V.
- `tsu` ≥ −20 ps: rising D captured at edge #3.
- `tcq_HL` ≈ 10 ns for `tsu` ≤ 40 ps (falling D missed at edge #5, captured at edge #6); recovers by ~60 ps.

### Fine parametric sweep (`tsu` from −40 ps to 100 ps, 5 ps steps)

| Case | Reading | Result |
|---|---|---:|
| Rising D (setup for "1") | −5 ps → `tcq_LH` = 174.13 ps (exceeds 173.16 ps, fail); 0 ps → pass; interpolated crossing ≈ −4 ps | **0 ps** |
| Falling D (setup for "0") | `Q_after5` correct (≈ 0 V) from 45 ps; 70 ps → `tcq_HL` = 206 ps (≤ 206.59 ps, pass); interpolated crossing ≈ 70 ps | **70 ps** |

\[
t_{su,REG4}=\max(0,\ 70)=\boxed{70\ ps}
\]

Falling data is the worst case. Between 45 ps and 70 ps the flip-flop still captures a falling D, but with \(t_{cq,HL}\) degraded by more than 10 %.

## 6. Raw leakage measurements

Leakage procedure: DC operating point, transient analysis disabled. At t = 0 the sources give CLK = 0 and RST_N = 0, so the register is held in reset with the clock low. D was held at each logic value in turn:

\[
P_{leak}=-V_{DD}\,I_{DC}("/V\_DD/PLUS")
\]

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| D = 0000 (`V_D` v1 = 0 V) | 616.782 pW |
| D = 1111 (`V_D` v1 = 1.8 V) | 454.243 pW |

\[
P_{leak}=\frac{616.782+454.243}{2}=\boxed{535.513\ pW}\approx 0.536\ nW
\]

## 7. Transistor count and area from the Spectre netlist

Output of the netlist area-count utility on `~/simulation/TB_common_Task2/spectre/schematic/netlist/input.scs`:

| Cell | NMOS | PMOS | Total | \(\sum WL\) (µm²) |
|---|---:|---:|---:|---:|
| `cmos_inverter` (FO4 load — not part of DUT) | 1 | 1 | 2 | 0.720 |
| `positve_edge_triggered_DFF` | 8 | 7 | 15 | 5.220 |
| **`REG4`** | **32** | **28** | **60** | **20.880** |

Hierarchy: `REG4` = 4 × `positve_edge_triggered_DFF` = 4 × 15 = 60 MOSFETs, matching the handout's expected count (4 × 15T D_FF).

Hand check (all devices at minimum length, \(W_p\) = 3 µm, \(W_n\) = 1 µm):

\[
\sum WL = 28(3)(0.18) + 32(1)(0.18) = 15.12 + 5.76 = \boxed{20.88\ \mu m^2}
\]

The four FO4 load inverters are instantiated separately in the testbench, outside the DUT subcircuit hierarchy, and are excluded from the DUT count and area.

## 8. Consolidated results

| REG4 path | \(t_{cq,LH}\) (ps) | \(t_{cq,HL}\) (ps) | \(t_{cq}\) (ps) | \(t_{su}\) (ps) | \(P_{avg}\) (µW) @ 100 MHz | \(P_{leak}\) (pW) | PDP (fJ) |
|---|---:|---:|---:|---:|---:|---:|---:|
| CLK → Q<3> | 157.422 | 187.81 | 172.616 | 70 | 39.0473 | 535.513 | 6.740 |

| Area metric | Result |
|---|---:|
| DUT transistor count | **60 MOSFETs** (32 NMOS + 28 PMOS) |
| DUT \(\sum WL\) | **20.88 µm²** |

## 9. Functional verification

The transient waveforms showed:

- Reset released at 2 ns with CLK low; `Q<3:0>` = `0000` before edge #3.
- `Q<3:0>` goes `0000 → 1111` on rising CLK edge #3 (25 ns); `Q_after3` = 1.8 V confirms D was captured.
- `Q<3:0>` returns to `1111 → 0000` on rising CLK edge #5 (45 ns).
- No output change on the other clock edges.

## 10. Notes and verification status

- Delay and power values are from ADE L with `tsu` = 2 ns, after aligning the `V_D` transitions to 2.5·Tclk − tsu and 4.5·Tclk − tsu (an earlier misalignment caused the measurement to land one clock period off: −9.84 ns / +10.19 ns).
- An earlier P_avg reading of 89.72 µW predates the stimulus fix and is superseded by 39.0473 µW.
- During the setup sweep, P_avg rises near the failure points (glitching while capture is marginal); the reported P_avg is from the nominal `tsu` = 2 ns run.
- Setup-time values are read at simulated sweep points (5 ps resolution), not from interpolated marker positions.
- A 5 % criterion (165.29 ps / 197.20 ps) was also noted in project notes; the handout's 10 % criterion is used here.
- Transistor count and \(\sum WL\) are from the generated Spectre netlist (the netlist area-count utility, nested-bracket fix applied).
