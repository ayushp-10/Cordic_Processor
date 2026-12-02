# ADDSUB4 — Task 2 Measurement Record

## 1. Test conditions

| Parameter | Value |
|---|---:|
| Technology / PDK | gpdk180 |
| Model section | `stat` (as written in the generated netlist) |
| Supply voltage, \(V_{DD}\) | 1.8 V |
| Temperature | 27 °C |
| Input period, \(T_p\) | 10 ns |
| Input frequency, \(1/T_p\) | 100 MHz |
| Rise/fall time, \(t_r\) | 100 ps |
| Output load capacitance, \(C_L\) | 5 fF per output bit |
| NMOS width, \(W_n\) | 2 µm |
| PMOS width, \(W_p\) | 2 µm |
| NMOS length, \(L_n\) | 180 nm |
| PMOS length, \(L_p\) | 180 nm |
| FO4 load | Four inverter inputs on measured output bit; powered from `vdd_ld` |

The generated netlist identifies the testbench cell as `TB_ADDSUM4`. The project/task document refers to it as `TB_ADDSUB4`.

## 2. Raw transient measurements

Values transcribed from the ADE L measurement results previously supplied.

### Addition mode — B0 to R<3>

Configuration:
- \(A=0111\)
- \(B_3:B_1=000\), with \(B_0\) pulsing from 0 V to 1.8 V
- `SUB = 0`
- Expected transition: \(0111 \leftrightarrow 1000\)
- Measured path: \(B_0 \rightarrow R<3>\)

| Raw measurement | Value |
|---|---:|
| \(t_{pLH}\) | 873.463 ps |
| \(t_{pHL}\) | 958.593 ps |
| \(P_{avg}\) | 234.342 µW |

### Subtraction-control mode — SUB to R<3>

Configuration:
- \(A=0111\)
- \(B=0001\) (B0 held HIGH)
- `SUB` pulsing from 0 V to 1.8 V
- Expected result: SUB = 0 gives `1000`; SUB = 1 gives `0110`
- Measured path: \(SUB \rightarrow R<3>\)
- For this inverting path, SUB rising causes R<3> to fall.

| Raw measurement | Value |
|---|---:|
| \(t_{pLH}\) (SUB falling → R<3> rising) | 928.164 ps |
| \(t_{pHL}\) (SUB rising → R<3> falling) | 442.162 ps |
| \(P_{avg}\) | 515.046 µW |

## 3. Calculated transient metrics

For each path:

\[
t_p=\frac{t_{pLH}+t_{pHL}}{2}
\]

\[
PDP=P_{avg}\times t_p
\]

| Metric | Addition: B0 → R<3> | Subtraction: SUB → R<3> |
|---|---:|---:|
| \(t_{pLH}\) | 873.463 ps | 928.164 ps |
| \(t_{pHL}\) | 958.593 ps | 442.162 ps |
| **\(t_p\)** | **916.028 ps** | **685.163 ps** |
| \(P_{avg}\) | 234.342 µW | 515.046 µW |
| **PDP** | **214663.834 aJ** | **352890.462 aJ** |

**Unit clarification:** \(1\,\mu W \cdot 1\,ps = 10^{-18}J = 1\,aJ\). Therefore the PDP values in the table are in attojoules (aJ), not femtojoules (fJ). Equivalently:
- Addition PDP = approximately 214663.834 aJ.
- Subtraction PDP = approximately 352890.462 aJ.

## 4. Raw leakage measurements

Leakage procedure: DC operating point, transient analysis disabled, with the toggling input held at each of its two logic values. The recorded leakage is:

\[
P_{leak}=-V_{DD}\,I_{DC}("/V_DD/PLUS")
\]

### Addition mode

`SUB` held LOW (`sub = 0`); B0 held at the indicated value for each DC run.

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| B0 = 0 V | 1.61303 nW |
| B0 = 1.8 V | 1.53286 nW |

\[
P_{leak,add}=\frac{1.61303+1.53286}{2}
=\boxed{1.572945\ nW}
\]

### Subtraction mode

B held at `0001`; `V_SUB` held at the indicated value for each DC run.

| DC input state | Raw \(P_{leak}\) |
|---|---:|
| SUB = 0 V | 1.53286 nW |
| SUB = 1.8 V | 1.61844 nW |

\[
P_{leak,sub}=\frac{1.53286+1.61844}{2}
=\boxed{1.575650\ nW}
\]

## 5. Transistor count and area from the Spectre netlist

The generated netlist contains the DUT hierarchy:
- `xor_updated`: four NAND2 gates = 16 MOSFETs.
- `and_gate`: NAND2 + inverter = 6 MOSFETs.
- `or_gate`: NOR2 + inverter = 6 MOSFETs.
- `1B_FU`: two XORs + two ANDs + one OR = \(2(16)+2(6)+6=50\) MOSFETs.
- `4B_FULL_ADDER`: four 1-bit full-adder stages = \(4(50)=200\) MOSFETs.
- `4bit_sub_add`: four full-adder stages plus four conditional-inversion XORs = \(200+4(16)=264\) MOSFETs.

Equivalent gate totals: 12 XOR gates, 8 AND gates and 4 OR gates.

\[
N_{MOS}=12(16)+8(6)+4(6)=\boxed{264}
\]

All DUT MOSFETs use \(W=2\,\mu m\), \(L=0.18\,\mu m\). Thus:

\[
\sum WL=N_{MOS}\times W\times L
\]

\[
\sum WL=264\times2\times0.18
=\boxed{95.04\ \mu m^2}
\]

The four FO4 load inverters are instantiated separately in the testbench, outside the DUT subcircuit hierarchy, and are excluded from the DUT count and area.

## 6. Consolidated results

| ADDSUB4 path / mode | \(t_{pLH}\) (ps) | \(t_{pHL}\) (ps) | \(t_p\) (ps) | \(P_{avg}\) (µW) | \(P_{leak}\) (nW) | PDP (aJ) |
|---|---:|---:|---:|---:|---:|---:|
| Addition: B0 → R<3> | 873.463 | 958.593 | 916.028 | 234.342 | 1.572945 | 214.697 |
| Subtraction: SUB → R<3> | 928.164 | 442.162 | 685.163 | 515.046 | 1.575650 | 352.912 |

| Area metric | Result |
|---|---:|
| DUT transistor count | **264 MOSFETs** |
| DUT \(\sum WL\) | **95.04 µm²** |

## 7. Functional verification

The supplied transient waveforms showed:

- Addition: B0 toggles while SUB remains LOW; output alternates between `0111` and `1000`.
- Subtraction-control test: B0 remains HIGH while SUB toggles; settled output alternates between `1000` and `0110`.
- In the subtraction-control test, R<3> falls when SUB rises, as expected for the measured inverting path.

## 8. Notes and verification status

- Delay and average-power values above are transcribed from the previously supplied ADE L results; the original ADE expression definitions/screenshots should be retained with the project.
- Leakage averages use the two raw DC readings for each mode.
- Transistor count and \(\sum WL\) are derived from the uploaded Spectre netlist hierarchy and the device dimensions recorded in that netlist.
- The uploaded netlist is a subtraction-mode transient netlist (`V_SUB` is pulsed and `V_B0` is held at VDD). The addition-mode waveform was separately supplied and visually verified.
- The project task document's expected build-plan count may differ from the actual netlist count. This record reports the actual hierarchy present in the uploaded netlist.
