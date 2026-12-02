# Analysis 2: Block-Level Delay, Power and Area

Related: [Pending Analysis](README.md) · Procedure: Task 2 - Block Delay Power Area · Prev: [Analysis 1 - Trig Output Verification](01_Functional_Verification.md) · Next: [Analysis 3 - CORDIC_TOP Performance](03_Full_Chip_Performance.md)

## What this analysis is about

CORDIC_TOP is built from six Level-2 blocks: **ADDSUB4, REG4, MUX2_4, SHIFT4, COUNTER2 and ATAN_ROM**. This analysis characterises each block on its own at nominal conditions, before they are combined. It shows:
- which block is slow, power-hungry or large, and so which one will limit the whole processor (Analysis 3);
- reference numbers to compare against the in-circuit measurements later.

## What it measures

![Delay_definitions.svg](../Simulations/Block_Characterization/Delay_definitions.svg)

| Metric | Meaning |
|---|---|
| **tpLH / tpHL** | Input 50 % crossing → output 50 % crossing, for a rising / falling output |
| **tp** | (tpLH + tpHL) / 2, the average propagation delay of a combinational block |
| **tcq** | CLK 50 % → Q 50 % (clock-to-Q) for the sequential blocks (REG4, counter) |
| **tsetup** | The smallest time D must be stable before the clock edge. The criterion is that Q is still correct **and** tcq stays within 10 % of its nominal value. |
| **P_avg** | Average power from the VDD current over the switching window, at 100 MHz |
| **P_leak** | Static power at a DC operating point, with the inputs held constant (average of two input states) |
| **#T, ΣW·L** | Transistor count and total gate area from the netlist (hierarchical device count) |
| **PDP** | P_avg × delay: the energy per switching event, in fJ |

**Conditions:** gpdk180 NN, VDD = 1.8 V, 27 °C, 100 MHz, tr = 100 ps, 5 fF on every output bit plus an FO4 inverter on the measured bit, Wp = 3 µm / Wn = 1 µm / L = 180 nm. ADDSUB4 is the exception, see the caveat at the end.

## Results

| Block | Path | tp (ps) | tcq (ps) | tsetup (ps) | P_avg (µW) | P_leak (nW) | #T | ΣW·L (µm²) | PDP (fJ) |
|---|---|---|---|---|---|---|---|---|---|
| **ADDSUB4** | B0 → R<3> (carry ripple) | **916.0** | — | — | 234.3 | 1.573 | **264** | **95.04** | **214.7** |
| ADDSUB4 | SUB → R<3> | 685.2 | — | — | 515.0 | 1.576 | 264 | 95.04 | 352.9 |
| REG4 | CLK → Q<3> | — | 172.6 | 70 | 39.05 | 0.536 | 60 | 20.88 | 6.74 |
| MUX2_4 | A → Y (data) | 163.3 | — | — | 63.43 | 0.316 | 56 | 20.16 | 10.36 |
| MUX2_4 | S → Y (select) | 202.6 | — | — | 88.18 | 0.316 | 56 | 20.16 | 17.86 |
| SHIFT4 | S0 → Y (s1 = 0) | 271.9 | — | — | 109.5 | 0.583 | 88 | 31.68 | 29.77 |
| SHIFT4 | S0 → Y<0> (s1 = 1) | 236.2 | — | — | 70.68 | 0.583 | 88 | 31.68 | 16.69 |
| COUNTER2 | CLK → C<1> | — | 196.1 | 105 (Load) | 36.64 | 0.517 | 56 | 19.80 | 7.19 |
| ATAN_ROM | S0 → B<1> (INV) | 79.0 | — | — | 15.05 | 0.079 | 12 | 4.32 | 1.19 |
| ATAN_ROM | S0 → B<0> (AND2) | 90.1 | — | — | 25.86 | 0.079 | 12 | 4.32 | 2.33 |

![Task2_Summary.png](../Simulations/Block_Characterization/Task2_Summary.png)

## What the data says about the circuit

### ADDSUB4 is the bottleneck in every metric

- Its carry-ripple delay is **916 ps, about 3.4× the next slowest block** (Shifter, 272 ps). It also has the highest power, the largest area and the largest PDP.
- The delay comes from the ripple structure: a change on B0 has to pass through all four full-adder carry stages to reach R<3>. Each full adder is built from 2 XOR + 2 AND + 1 OR, which is deep logic.
- Toggling SUB costs **2.2× more power** than toggling B0 (515 vs 234 µW). One SUB edge flips all four conditional-inversion XORs and the carry-in together.
- **Area:** 264 T. That is more than the 192–240 T estimate, because the full adder uses 50 T instead of a NAND-based or mirror adder.

![addition_ripple_waveform.png](../Simulations/Block_Characterization/ADDSUB4/addition_ripple_waveform.png)

*ADDSUB4, Run 1: R<3:0> toggles 0111 ↔ 1000, so the carry ripples through all four bits.*

### The sequential blocks (TSPC flip-flops) are fast, with a small setup time

**REG4:**
- tcq is 157 ps rising and 188 ps falling, 172.6 ps on average.
- The setup time is **70 ps** and is set by a falling D. For a rising D it is effectively 0 ps.
- A TSPC flip-flop's first stage is transparent while CLK is low, so D only has to pass one gate before the edge. That is why the setup time is so small.

![REG4_parametricAnalysis.png](../Simulations/Block_Characterization/REG4/REG4_parametricAnalysis.png)

*REG4 setup sweep: tcq rises sharply and then the capture fails once tsu drops below the setup time.*

**COUNTER2:**
- tcq is 196 ps. The counter has the same flip-flops plus XOR/NOR logic in front of them.
- Load is a **synchronous** clear: D = NOR(…, Load). So Load has its own setup time of **105 ps**. That is longer than REG4's 70 ps because Load first passes through the NOR gate in front of each flip-flop.

![Counter_Load_tsu_sweep_zoomed.png](../Simulations/Block_Characterization/COUNTER2/Counter_Load_tsu_sweep_zoomed.png)

### The muxing blocks are medium-speed

- **MUX2_4:** the select path is 24 % slower than the data path (203 vs 163 ps), because S passes through an extra internal inverter. In CORDIC_TOP only the data path is on the critical path.
- **SHIFT4** (272 ps) is two MUX levels deep, so it is the second slowest block. It will also be the second largest piece of the in-circuit critical path.

### ATAN_ROM is negligible

It needs 79–90 ps, 15–26 µW and 12 T. Its slowest bit is B<0> (AND2 = NAND + INV, two stages) rather than the FO4-loaded inverter bit.

![ATAN_ROM_case2_s1_1.png](../Simulations/Block_Characterization/ATAN_ROM/ATAN_ROM_case2_s1_1.png)

### Leakage is negligible everywhere

All blocks leak between **79 pW and 1.6 nW**. That is the expected pW–nW level for 180 nm at 27 °C, about 10⁻⁵ of dynamic power. ADDSUB4 leaks the most because it has the most transistors.

### Area ranking# Is GPT Astra going to replace electrical engineers?

ADDSUB4 (264 T, 95 µm²) ≫ SHIFT4 (88 T) > REG4 (60 T) > MUX2_4 = COUNTER2 (56 T) > ATAN_ROM (12 T).

Netlist vs. plan:
- REG4 and MUX2_4 match the build plan exactly.
- The counter has +8 T for the two NOR gates of the synchronous Load clear.
- The ROM has +2 T: B<3> is driven by a tie-low inverter instead of being tied to ground directly.

## Key takeaways

- **Delay ranking:** ADDSUB4 916 ps ≫ SHIFT4 272 ps > MUX2_4 163–203 ps ≈ COUNTER2 tcq 196 ps > REG4 tcq 173 ps > ATAN_ROM 90 ps.
- **Expected critical path:** REG4 tcq → SHIFT4 → ADDSUB4 → MUX2_4 → REG4 setup = 173 + 272 + 916 + 163 + 70 ≈ **1.59 ns** if every block hits its worst case. Analysis 3 checks this in the full circuit.
- ADDSUB4 is the obvious optimisation target for speed, power and area (for example a 28 T mirror adder or a faster carry scheme).
- ⚠ **Caveat:** ADDSUB4 was simulated with Wp = Wn = 2 µm and model section `stat`. All other blocks used Wp = 3 µm / Wn = 1 µm with section NN. Its numbers are representative but not strictly comparable with the others.
