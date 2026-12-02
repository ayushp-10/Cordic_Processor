# Virtuoso Blocks to Build (Bottom-Up)

Build each block as its own **schematic + symbol** in one library. Verify it with a separate testbench (e.g. `TB_FA`) before using it in the next level.

```
Level 3                      CORDIC_TOP
                                  │
        ┌─────────┬─────────┬─────┴────┬──────────┬───────────┐
Level 2 ADDSUB4   REG4      MUX2_4    SHIFT4     ATAN_ROM    COUNTER2
        │         │         │         │          │           │
Level 1 FA        DFF       MUX2      MUX2       (gates)     DFF + XOR
        │         │         │
Level 0 INV, NAND2, NOR2, AND2, XOR2   (transistor level, no TGs)
```

---

## Level 0: Basic gates (transistor level)

| # | Cell | Transistors | Used in |
|---|---|---|---|
| 1 | **INV** | 2 | MUX2 select inversion, DFF output stage (Q, Qbar) |
| 2 | **NAND2** | 4 | MUX2, FA carry |
| 3 | **NOR2** | 4 | Optional helper logic |
| 4 | **XOR2** | 8–12 | FA sum, add/sub control, counter |
| 5 | **AND2** | 6 (NAND2 + INV) | ATAN_ROM |

> OR2 and XNOR2 are also available in the library but are not required by any block below. **No transmission gates are used anywhere.** Every cell is static CMOS logic except the DFF, which is a dynamic TSPC flip-flop.

## Level 1: Basic cells

| # | Cell | Built from | Purpose |
|---|---|---|---|
| 6 | **MUX2** | 3 NAND2 + 1 INV (14T) | 2:1 selection |
| 7 | **FA** | 2 XOR2 + 3 NAND2 (or 28T mirror adder) | 1-bit addition |
| 8 | **DFF** (`D_FF`) | TSPC: 9 clocked transistors + reset/preset transistors + 2 INV (15T) | 1-bit storage on rising clock edge |

### MUX2 (NAND–NAND form)

```
Sb = NOT S
n0 = NAND(D0, Sb)
n1 = NAND(D1, S)
Y  = NAND(n0, n1)        → Y = S ? D1 : D0
```

### FA (gate level)

```
p    = XOR(A, B)
SUM  = XOR(p, Cin)
COUT = NAND( NAND(A, B), NAND(p, Cin) )
```

### DFF (positive-edge TSPC, asynchronous reset/preset)

True single-phase clock (TSPC) flip-flop: only `clk` is needed (no CLKb), no transmission gates.

```
Pins: D, clk, reset, preset, Q, Qbar, vdd, gnd

Stage 1 (PM0, PM1, NM0):  clk = 0 → X = NOT D      (transparent)
                          clk = 1 → X held
Stage 2 (PM2, NM1, NM2):  clk = 0 → Y precharged to 1
                          clk = 1 → Y = NOT X = D
Stage 3 (PM3, NM3, NM4):  clk = 1 → Z = NOT Y = NOT D
Output (I0, I1 INV):      Q = NOT Z = D,  Qbar = NOT Q
                          → Q captures D on the rising edge of clk

Reset  (PM4, PMOS vdd → Z):  reset  = 0 → Z = 1 → Q = 0   (active-LOW,  async)
Preset (NM5, NMOS Z → gnd):  preset = 1 → Z = 0 → Q = 1   (active-HIGH, async)
```

- Transistor count: 11 (TSPC + reset/preset) + 2 INV × 2 = **15T**
- **Reset is asynchronous and active-low:** Q goes to 0 immediately when `reset` = 0, without waiting for a clock edge. Keep `reset` = vdd for normal operation.
- **Preset is asynchronous and active-high:** tie `preset` to gnd when not used (REG4, COUNTER2).
- **Release reset only while clk = 0.** Reset forces only node Z, not node Y. Releasing it while clk = 1 lets Z return to the stored value, and Q jumps without a clock edge.
- **Dynamic storage:** nodes X, Y, Z hold charge, so the DFF fails at very slow clocks. Keep clock periods in the ns range.
- Transistor sizes use the design variables `Wp`, `Lp`, `Wn`, `Ln`. Define them in ADE for every testbench that contains a DFF.

## Level 2: 4-bit blocks

| #   | Cell         | Built from         | Copies in top | Purpose                              |
| --- | ------------ | ------------------ | ------------- | ------------------------------------ |
| 9   | **ADDSUB4**  | 4 FA + 4 XOR2      | 3 (x, y, z)   | A ± B (SUB → XORs + LSB carry-in)    |
| 10  | **REG4**     | 4 DFF (60T)        | 3 (x, y, z)   | Hold values between iterations       |
| 11  | **MUX2_4**   | 4 MUX2             | 3 (x, y, z)   | Load initial value or feedback       |
| 12  | **SHIFT4**   | 6 MUX2             | 2 (x, y)      | Arithmetic right shift by i (0–3)    |
| 13  | **COUNTER2** | 2 DFF + INV + XOR2 | 1             | Iteration index i = 0…3              |
| 14  | **ATAN_ROM** | 2 INV + 1 AND2     | 1             | arctan(2⁻ⁱ) constant for iteration i |

All Level 2 blocks are built purely from the Level 1 cells above (no TGs).

**REG4 pins:** `D<3:0>`, `clk`, `rst_n` (active-low, to every DFF `reset`), `Q<3:0>`, `vdd`, `gnd`. Each DFF's `preset` is tied to gnd and `Qbar` is left unconnected (`noConn`).

### SHIFT4 logic (MSB is always the sign bit, so it needs no mux)

```
Level 1 (s0, shift by 1):         Level 2 (s1, shift by 2):
 o3 = b3                           o3 = a3
 o2 = s0 ? b3 : b2                 o2 = s1 ? a3 : a2
 o1 = s0 ? b2 : b1                 o1 = s1 ? a3 : a1
 o0 = s0 ? b1 : b0                 o0 = s1 ? a2 : a0
```

### ATAN_ROM logic (Q1.3 radians)

| i (s1 s0) | Constant | Value |
|---|---|---|
| 0 (00) | 0110 | 0.75 |
| 1 (01) | 0100 | 0.50 |
| 2 (10) | 0010 | 0.25 |
| 3 (11) | 0001 | 0.125 |

```
b3 = GND    b2 = NOT s1    b1 = NOT s0    b0 = s1 AND s0
```

## Level 3: Top level

| # | Cell | Contents |
|---|---|---|
| 15 | **CORDIC_TOP** | 3 × MUX2_4, 3 × REG4, 2 × SHIFT4, 3 × ADDSUB4, 1 × ATAN_ROM, 1 × COUNTER2, 1 × INV, VDD/GND ties |

- **Initial values:** x₀ = K = `0101` (0.625), y₀ = `0000`, z₀ = θ
- **Add/sub control:** SUB_y = MSB(z), SUB_x = SUB_z = NOT MSB(z)
- **Inputs:** θ[3:0], CLK, RST_N (active-low, release while CLK = 0), LOAD
- **Outputs:** cos = x[3:0], sin = y[3:0]

### CORDIC_TOP schematic (using the built Level 2 symbols)

![CORDIC_TOP_schematic.svg](../Schematics/CORDIC_TOP/CORDIC_TOP_schematic.svg)

- Nets are connected **by name** (wire labels), the same way as in Virtuoso: e.g. every stub labelled `x<3:0>` is one net.
- Each loop: `MUX2_4 → REG4 → ADDSUB4 (Result = xn/yn/zn) → back to MUX2_4 A`. The shifted value of the *other* register feeds `ADDSUB4 B`: `ys<3:0>` → x adder, `xs<3:0>` → y adder, `atan<3:0>` → z adder.
- `MUX2_4`: `S = LOAD`. `B` = initial value (`gnd,vdd,gnd,vdd` = K = 0101, `<*4>gnd` = 0, `THETA<3:0>`), `A` = feedback.
- Add/sub control: `SUB_XZ = NOT z<3>` (from `I_INV`) → `SUB` of `I_ADDSUBX` and `I_ADDSUBZ`. `z<3>` → `SUB` of `I_ADDSUBY`.
- `counter` outputs `c0, c1` → `i<0>, i<1>` → `Shifter S<1:0>` and `2X4_ATAN_ROM S0, S1`.
- Each `ADDSUB4` `Cout` → `noConn`. The ROM's `VSS` → `gnd`.

---

## Build and verification checklist

- [x] 1. INV: VTC, delay, power
- [x] 2. NAND2: truth table
- [x] 3. NOR2: truth table
- [x] 4. XOR2: truth table
- [x] 5. AND2: truth table
- [x] 6. MUX2: both select values, all 8 input combinations
- [x] 7. FA: all 8 input combinations
- [x] 8. DFF: captures only on rising edge (holds while CLK high/low), asynchronous active-low reset works (including while CLK = 1), setup time, clock-to-Q
- [x] 9. ADDSUB4: additions and subtractions, including negative results
- [x] 10. REG4: load and hold, reset while CLK high (TB_REG4, verified)
- [x] 11. MUX2_4: both select values
- [x] 12. SHIFT4: shifts 0–3 with negative inputs (sign extension)
- [x] 13. COUNTER2: counts 0 → 3 after reset
- [x] 14. ATAN_ROM: correct constant for each i
- [x] 15. CORDIC_TOP: θ = 30° matches hand calculation

For each block, record: **delay, average power, transistor count**.
