# CORDIC Project — Task 2 Readings (Block-Level Delay, Power, Area)

- **Tools:** Cadence Virtuoso 6.1.7 (ADE L, Spectre), `cadence-server.snu.in`
- **Conditions:** `gpdk180`, Section NN (TT), VDD = 1.8 V, T = 27 °C
- **Load (all blocks):** C_L = 5 fF on every output bit + FO4 (4 × `cmos_inverter`, powered from `vdd_ld`) on the measured bit
- **Device sizes (D_FF blocks):** Wp = 3u, Lp = 180n, Wn = 1u, Ln = 180n
- **Last updated:** 20 Nov 2026

---

## 1. Results table (handout §10)

All P_avg values at 100 MHz (1/Tp for combinational blocks, f_clk for REG4 and counter). PDP = P_avg × tp (tcq for REG4 / counter).

| Block | Path measured | tpLH (ps) | tpHL (ps) | tp (ps) | tcq (ps) | tsetup (ps) | P_avg (µW) | P_leak | Count | ΣW·L (µm²) | PDP (fJ) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ADDSUB4 | B0 → R<3> (ripple) | 873.463 | 958.593 | 916.028 | — | — | 234.342 | 1.573 nW | 264 | 95.04 | 214.66 |
| ADDSUB4 | SUB → R<3> | 928.164 | 442.162 | 685.163 | — | — | 515.046 | 1.576 nW | 264 | 95.04 | 352.89 |
| **REG4** | CLK → Q<3> | — | — | — | 172.616 (LH 157.422 / HL 187.81) | 70 | 39.0473 | 535.5 pW | 60 | 20.88 | 6.740 |
| **MUX2_4** (`4bit_MUXbus`) | A → Y<3> | 158.98 | 167.528 | 163.254 | — | — | 63.4349 | 316.3 pW | 56 | 20.16 | 10.356 |
| **MUX2_4** (`4bit_MUXbus`) | S → Y<3> | 199.196 | 205.992 | 202.594 | — | — | 88.1787 | 316.3 pW | 56 | 20.16 | 17.864 |
| **Shifter** | S0 → Y (s1 = 0; Y<2>↑ / Y<1>↓) | 284.619 | 259.245 | 271.932 | — | — | 109.458 | 582.9 pW | 88 | 31.68 | 29.765 |
| **Shifter** | S0 → Y<0> (s1 = 1) | 232.121 | 240.215 | 236.168 | — | — | 70.6766 | 582.9 pW | 88 | 31.68 | 16.692 |
| **counter** (`Counters`) | CLK → c0 / c1 | — | — | — | 196.133 (c0 145.858; c1 LH 185.09 / HL 207.175) | 105 (Load) | 36.6379 | 516.7 pW | 56 | 19.80 | 7.186 |
| **ATAN_ROM** | S0 → B<1> (s1 = 0, INV path) | 81.0335 | 77.0063 | 79.020 | — | — | 15.0463 | 79.1 pW | 12 | 4.32 | 1.189 |
| **ATAN_ROM** | S0 → B<0> (s1 = 1, AND2 path) | 98.2705 | 81.8747 | 90.073 | — | — | 25.8628 | 79.1 pW | 12 | 4.32 | 2.330 |

Notes on the table:
- **ADDSUB4:** values from the ADDSUB4 record. Its netlist showed model `section=stat` and W = 2 µm for all devices — check the section is NN before final submission. PDP is in fJ (the record's section 6 listed aJ by mistake). Count is 264 vs the handout's 192 because the XOR is 4 × NAND2 and the full adder uses AND/OR gates.
- **REG4:** tsetup is set by falling D (rising D: 0 ps).
- **Shifter:** 88 transistors vs the handout's 84 — 4 extra transistors (one NAND2 or two inverters) outside the six MUXes.
- **counter:** Load is a synchronous clear (NOR gates in front of D); 56 transistors vs the handout's 48 because of the two NOR2 gates.
- **ATAN_ROM:** 12 transistors vs the handout's 10 — B<3> is driven by a tie-low inverter rather than tied straight to ground. The AND2 path (B<0>) is the slowest bit.
- Per-block details are in each block's own measurement record.

---

## 2. REG4 — complete

### 2.1 Nominal transient (tsu = 2n, f_clk = 100 MHz)

| Output | Value | Notes |
|---|---|---|
| `tcq_LH` (tcq,nom) | 157.422 ps | CLK edge #3 (25 ns) → Q<3> rising |
| `tcq_HL` | 187.81 ps | CLK edge #5 (45 ns) → Q<3> falling |
| tcq (average) | 172.6 ps | (157.42 + 187.81) / 2 |
| `Q_after3` | 1.8 V | D captured at edge #3 |
| `Pavg` | 39.0473 µW | window Tclk → 6·Tclk (10–60 ns), V_DD only |

### 2.2 Setup time (10 % tcq-degradation criterion)

Limits: tcq_LH ≤ 1.1 × 157.42 = **173.16 ps**; tcq_HL ≤ 1.1 × 187.81 = **206.6 ps**

**Coarse sweep** (tsu −100p → ~80p, 20p steps):
- tsu ≤ −40p: Q<3> misses edge #3 and is captured at edge #4 → tcq_LH ≈ 10.2 ns, Q_after3 ≈ 0 V
- tsu ≥ −20p: rising D captured
- tcq_HL ≈ 10 ns for tsu ≤ 40p (falling D missed at edge #5), recovers by ~60p

**Fine sweep** (tsu −40p → 100p, 5p steps):

| Case | Reading | Result |
|---|---|---|
| Rising D (setup for "1") | −5p → tcq_LH = 174.13 ps (fail); 0p → pass; interpolated crossing ≈ −4 ps | **tsu = 0 ps** |
| Falling D (setup for "0") | Q_after5 → 0 V from 45p (functional limit); 70p → tcq_HL = 206 ps (≤ 206.6, pass); crossing ≈ 70 ps | **tsu = 70 ps** |
| **REG4 setup time** | larger of the two | **70 ps (falling D is worst case)** |

Note: P_avg rises during the sweep near the failure points (glitching when capture is marginal); the reported P_avg is from the nominal tsu = 2n run.

### 2.3 Leakage (DC operating point, CLK = 0, RST_N = 0 at t = 0)

| Run | Input | Pleak |
|---|---|---|
| 1 | D = 0000 (`V_D` v1 = 0) | 616.782 pW |
| 2 | D = 1111 (`V_D` v1 = VDD) | 454.243 pW |
| **Average** | | **535.5 pW ≈ 0.54 nW** |

### 2.4 Area (the netlist area-count utility on the testbench netlist)

| Cell | NMOS | PMOS | Total | ΣW·L (µm²) |
|---|---|---|---|---|
| cmos_inverter (FO4 load, not counted) | 1 | 1 | 2 | 0.720 |
| positve_edge_triggered_DFF | 8 | 7 | 15 | 5.220 |
| **REG4** | **32** | **28** | **60** | **20.880** |

Matches the handout's expected 4 × 15T = 60. Hand check per D_FF: 7 × (3u × 180n) + 8 × (1u × 180n) = 3.78 + 1.44 = 5.22 µm².

### 2.5 PDP

| Using | PDP |
|---|---|
| tcq average (172.6 ps) — reported | **6.74 fJ** |
| tcq_LH (157.42 ps) | 6.15 fJ |
| tcq_HL (187.81 ps) | 7.33 fJ |

---

## 3. REG4 testbench configuration (`TB_REG4` / `TB_common_Task2`)

**Sources**
- `V_DD` (vdc): DC = VDD, + on `vdd` (DUT only), − on `gnd!`
- `V_LD` (vdc): DC = VDD, + on `vdd_ld` (FO4 inverters only)
- `V_CLK` (vpulse): 0 → VDD, Delay = Tclk/2, Rise = Fall = tr, Width = Tclk/2 − tr, Period = Tclk
- `V_RST` (vpwl, 3 pairs): (0, 0), (Tclk/5, 0), (Tclk/5 + tr, VDD)
- `V_D` (vpwl, 5 pairs, drives `<*4>D`): (0, 0), (2.5·Tclk − tsu, 0), (2.5·Tclk − tsu + tr, VDD), (4.5·Tclk − tsu, VDD), (4.5·Tclk − tsu + tr, 0)

**ADE L**
- Variables: VDD = 1.8, Tclk = 10n, tr = 100p, CL = 5f, tsu = 2n, Wp = 3u, Lp = 180n, Wn = 1u, Ln = 180n
- tran: stop = 6·Tclk, conservative
- Saved ADE state: `tb_reg4_final`

**Output expressions**
```
tcq_LH    delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 3 ?wf2 VT("/Q<3>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
tcq_HL    delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 5 ?wf2 VT("/Q<3>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
Q_after3  value(VT("/Q<3>") 3*VAR("Tclk"))
Q_after5  value(VT("/Q<3>") 5*VAR("Tclk"))
Pavg      -VAR("VDD")*average(clip(IT("/V_DD/PLUS") VAR("Tclk") 6*VAR("Tclk")))
Pleak     -VAR("VDD")*IDC("/V_DD/PLUS")      (DC runs only — gives nil/error in tran runs)
```

**Area command**
```
```

---

## 4. Issues hit and fixes

1. **tcq off by one clock (−9.84 ns / +10.19 ns):** V_D edges misaligned with `nth1`. Fixed with V_D at 2.5·Tclk − tsu and 4.5·Tclk − tsu, `nth1` = 3 and 5.
2. **Parametric "infinite series" error:** From must be less than To with a positive step (From −100p, To 1n).
3. **Reading the sweep:** a marker placed between sweep points shows a straight-line interpolation, not simulated data. Use a 5p sweep and read only at real sweep points.
5. **`can't handle (-1.8 * nil)` in CIW:** `Pleak` uses `IDC()`, which only exists after a DC run. Untick its Plot box for tran runs.
