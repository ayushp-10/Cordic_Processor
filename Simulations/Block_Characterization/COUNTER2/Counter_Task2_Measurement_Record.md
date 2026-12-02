# Counter (COUNTER2) — Task 2 Measurement Record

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
| Output load capacitance, \(C_L\) | 5 fF per output bit (`C_C<1:0>`) |
| Device sizes | Wp = 3 µm, Wn = 1 µm, Lp = Ln = 180 nm |
| Nominal Load setup used, `tsu` | 2 ns |
| FO4 load | Four `cmos_inverter` inputs on measured output bit `C<1>`; powered from `vdd_ld` |

DUT: `Counters` (COUNTER2 — 2-bit synchronous up-counter with synchronous clear; pins `Load`, `clk`, `c0`, `c1`, `VDD`, `gnd`). Testbench cell: `TB_counter_Task2` (copied from `TB_common_Task2`).

### Circuit (from the `Counters` schematic)

- Two TSPC D flip-flops (`positive_edge_triggered_DFF`), reset/preset tied inactive.
- \(D_0 = \overline{c_0 + Load}\) (NOR) → c0 toggles when Load = 0.
- \(D_1 = \overline{Load + \overline{c_0 \oplus c_1}}\) (XOR → INV → NOR) → \(c_1 \leftarrow c_1 \oplus c_0\) when Load = 0.
- **Load is synchronous:** Load = 1 forces both D inputs to 0, so the count clears to 00 on the next rising clock edge. Load therefore has a setup time. There is no asynchronous reset; the initial state is set by the first Load.

## 2. Stimulus

| Source | Type | Setting |
|---|---|---|
| `V_DD` | vdc | VDD on `vdd` (DUT only) |
| `V_LD` | vdc | VDD on `vdd_ld` (FO4 loads only) |
| `V_CLK` → `CLK` | vpulse | 0 → VDD, Delay = Tclk/2, Rise = Fall = tr, Width = Tclk/2 − tr, Period = Tclk |
| `V_LOAD` → `LOAD` | vpwl (5 pairs) | (0, VDD), (Tclk, VDD), (Tclk + tr, 0), (3.5·Tclk − tsu, 0), (3.5·Tclk − tsu + tr, VDD) |

Clock rising edges at 5, 15, 25, 35, 45, 55 ns. Edge #1: Load = 1 → 00. Edges #2, #3: Load = 0 → 01, 10. Load re-asserted `tsu` before edge #4 → captured: 00 (C<1> falls); missed: 11 (C<0> rises).

Transient analysis: stop = 60 ns (6·Tclk), conservative. Design variables: VDD = 1.8, Tclk = 10n, tr = 100p, CL = 5f, tsu = 2n, Wp = 3u, Lp = 180n, Wn = 1u, Ln = 180n. ADE state: `cnt_nom`.

## 3. Raw transient measurements (tsu = 2 ns)

| Raw measurement | Value |
|---|---:|
| `tcq_c0`: CLK edge #2 (15 ns) → C<0> rising | 145.858 ps |
| `tcq_c1`: CLK edge #3 (25 ns) → C<1> rising (through XOR path) | 185.09 ps |
| `tcq_load`: CLK edge #4 (35 ns) → C<1> falling (Load clear) | 207.175 ps |
| `load_ok` = C<1> at 4·Tclk (40 ns) | 5.14 nV ≈ 0 V (Load captured) |
| \(P_{avg}\) (window Tclk → 6·Tclk, `V_DD` only) | 36.6379 µW |

Expressions:

```
tcq_c0    delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 2 ?wf2 VT("/C<0>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tcq_c1    delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 3 ?wf2 VT("/C<1>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tcq_load  delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 4 ?wf2 clip(VT("/C<1>") 3*VAR("Tclk") 6*VAR("Tclk")) ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
load_ok   value(VT("/C<1>") 4*VAR("Tclk"))
Pavg      -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tclk") 6*VAR("Tclk")))
```

`tcq_load` is not in the handout; it is the clock-to-output delay of the Load-clear operation and is used as the reference for the Load setup-time criterion. The `clip()` ignores any C<1> transition caused by the unknown power-up state before 30 ns.

Functional check (waveform `Counter_nom_tsu2n.png`): power-up state C<1:0> = 11; edge #1 (Load = 1) → 00; edge #2 → 01; edge #3 → 10; Load rises at 33 ns; edge #4 → 00 (C<1> falls); count then held at 00 while Load stays high.

## 4. Calculated transient metrics

\[
t_{cq}=\frac{t_{cq,LH}+t_{cq,HL}}{2}\ \text{on the FO4-loaded bit C<1>},\qquad PDP=P_{avg}\times t_{cq}
\]

| Metric | Value |
|---|---:|
| \(t_{cq,LH}\) on C<1> (`tcq_c1`) | 185.09 ps |
| \(t_{cq,HL}\) on C<1> (`tcq_load`) | 207.175 ps |
| **\(t_{cq}\) (average, C<1>)** | **196.133 ps** |
| `tcq_c0` (C<0>, C_L only, no FO4) | 145.858 ps |
| \(P_{avg}\) @ 100 MHz | 36.6379 µW |
| **PDP** (using 196.133 ps) | **7185.9 aJ = 7.186 fJ** |

Same method as REG4 (average of rising and falling clock-to-Q on the FO4-loaded bit). For reference: average of the handout's two outputs (`tcq_c0`, `tcq_c1`) = 165.474 ps → PDP = 6.063 fJ.

**Unit clarification:** \(1\,\mu W \cdot 1\,ps = 1\,aJ\); divide by 1000 for fJ.

## 5. Load setup time

Criterion: smallest `tsu` (LOAD 50 % → CLK 50 %) for which `load_ok` ≈ 0 V (Load captured at edge #4) and `tcq_load` ≤ 1.1 × 207.175 = **227.89 ps**.

| Sweep | Reading | Result |
|---|---|---:|
| Coarse (−100 ps → 1 ns, 20 ps steps) | `load_ok` = 1.8 V at 60 ps (Load missed, count 10 → 11, `tcq_load` ≈ 10.2 ns); `load_ok` ≈ 15 nV at 80 ps (captured); `tcq_load` = 233.96 ps at 100 ps (above limit) | functional limit 60–80 ps |
| Fine (80 ps → 200 ps, 5 ps steps) | `tcq_load` crosses 227.89 ps at ≈ 102.6 ps (interpolated); 100 ps fails (233.96 ps), 105 ps passes; `load_ok` ≈ 5 nV for all points ≥ 80 ps | **105 ps** |
| **Load setup time** | smallest swept tsu meeting both criteria | **105 ps** |

`tcq_c0` and `tcq_c1` are unchanged across the sweep (variations ~10⁻⁶ ps, numerical noise), as expected — tsu only moves the Load edge before clock edge #4. P_avg rises near the failure point (marginal capture); the reported P_avg is from the nominal tsu = 2 ns run.

The Load setup time (105 ps) is longer than the REG4 D setup time (70 ps) because Load passes through the NOR gate in front of each D_FF before reaching D.

## 6. Leakage

\[
P_{leak}=-V_{DD}\,I_{DC}("/V\_DD/PLUS")
\]

DC operating point, transient disabled, CLK = 0 at t = 0. The counter has no reset, so the DC solver settles on whichever internal state it finds.

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| LOAD = 1.8 V (`V_LOAD` v1 = VDD) | 512.424 pW |
| LOAD = 0 V (`V_LOAD` v1 = 0) | 521.058 pW |
| **Average** | **516.741 pW ≈ 0.517 nW** |

\[
P_{leak}=\frac{512.424+521.058}{2}=\boxed{516.741\ pW}
\]

## 7. Transistor count and area

Output of the netlist area-count utility on `~/simulation/TB_counter_Task2/spectre/schematic/netlist/input.scs`:

| Cell | NMOS | PMOS | Total | \(\sum WL\) (µm²) |
|---|---:|---:|---:|---:|
| `cmos_inverter` (also the FO4 load cell) | 1 | 1 | 2 | 0.720 |
| `nor_gate` | 2 | 2 | 4 | 1.440 |
| `nand_gate` (inside the XOR) | 2 | 2 | 4 | 1.440 |
| `xor_updated` (4 × NAND2) | 8 | 8 | 16 | 5.760 |
| `positve_edge_triggered_DFF` | 8 | 7 | 15 | 5.220 |
| **`Counters`** | **29** | **27** | **56** | **19.800** |

Hierarchy: 2 × D_FF (30T, 10.44 µm²) + 1 × XOR (16T, 5.76 µm²) + 2 × NOR2 (8T, 2.88 µm²) + 1 × INV (2T, 0.72 µm²) = **56 MOSFETs, 19.80 µm²**.

Handout expectation: 2 × D_FF + INV + XOR2 = 32 + N_XOR = 48 for a 16T XOR. The netlist has 8 more transistors because this design implements the synchronous Load clear with two NOR2 gates in front of the D inputs.

Hand check (\(W_p\) = 3 µm, \(W_n\) = 1 µm, L = 180 nm):

\[
\sum WL = 27(3)(0.18) + 29(1)(0.18) = 14.58 + 5.22 = \boxed{19.80\ \mu m^2}
\]

The four FO4 load inverters sit outside the DUT hierarchy and are excluded.

## 8. Consolidated results

| Counter path | \(t_{cq,c0}\) (ps) | \(t_{cq,c1}\) LH / HL (ps) | \(t_{cq}\) (ps) | \(t_{su,Load}\) (ps) | \(P_{avg}\) (µW) @ 100 MHz | \(P_{leak}\) | PDP (fJ) |
|---|---:|---:|---:|---:|---:|---:|---:|
| CLK → c0 / c1 | 145.858 | 185.09 / 207.175 | 196.133 | 105 | 36.6379 | 516.741 pW | 7.186 |

| Area metric | Result |
|---|---:|
| DUT transistor count | **56 MOSFETs** (29 NMOS + 27 PMOS) |
| DUT \(\sum WL\) | **19.80 µm²** |

## 9. Notes

- The counter has no reset input; its power-up state in simulation was 11. The first Load (edge #1) initialises it to 00, so the measurements from edge #2 onward are independent of the power-up state.
