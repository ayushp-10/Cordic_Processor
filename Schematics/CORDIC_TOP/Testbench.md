# CORDIC_TOP Test Circuit (TB_CORDIC)

Related: [Virtuoso Blocks to Build](../../Architecture/Hardware_Blocks.md)

---

## 1. CORDIC_TOP symbol pins

![CORDIC_TOP_symbol.svg](CORDIC_TOP_symbol.svg)

| Side | Pin | Direction | Width | Meaning |
|---|---|---|---|---|
| **Left** | `THETA<3:0>` | input | 4 | Input angle θ, Q1.3 radians (two's complement) |
| **Left** | `CLK` | input | 1 | Clock (rising-edge) |
| **Left** | `RST_N` | input | 1 | Asynchronous reset, active-low (release while CLK = 0) |
| **Left** | `LOAD` | input | 1 | 1 = load x₀, y₀, z₀ and clear the counter; 0 = iterate |
| **Right** | `x<3:0>` | output | 4 | cos θ (Q1.3) |
| **Right** | `y<3:0>` | output | 4 | sin θ (Q1.3) |
| **Top** | `vdd` | inputOutput | 1 | Supply |
| **Bottom** | `gnd` | inputOutput | 1 | Ground |

> The pin names must match the pin names in the CORDIC_TOP **schematic** exactly (case-sensitive).

### Creating the symbol

1. Open the `CORDIC_TOP` schematic and run **Check and Save** (`Shift+X`). Fix any errors first.
2. **Create → Cellview → From Cellview**. Keep *From View* = `schematic`, *To View* = `symbol`. Click **OK**.
3. In the **Symbol Generation Options** dialog, enter:
   - **Left Pins:** `THETA<3:0> CLK RST_N LOAD`
   - **Right Pins:** `x<3:0> y<3:0>`
   - **Top Pins:** `vdd`
   - **Bottom Pins:** `gnd`
4. Click **OK**, change the centre label to `CORDIC_TOP` if needed, and **Check and Save**.

---

## 2. Test circuit

![TB_CORDIC_schematic.svg](TB_CORDIC_schematic.svg)

### Components (all from `analogLib` except the DUT)

| Instance     | Cell                        | Connections (+ / −)                       | Parameters                                                                                                                 |     |
| ------------ | --------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | --- |
| `I_DUT`      | `CORDIC_TOP` (your library) | see figure                                | none                                                                                                                       |     |
| `V_DD`       | `vdc`                       | `vdd` / gnd                               | DC voltage = `VDD`                                                                                                         |     |
| `V_CLK`      | `vpulse`                    | `CLK` / gnd                               | Voltage 1 = `0`, Voltage 2 = `VDD`, Delay = `Tclk/2`, Rise = `tr`, Fall = `tr`, Pulse width = `Tclk/2-tr`, Period = `Tclk` |     |
| `V_RST`      | `vpwl`                      | `RST_N` / gnd                             | Number of pairs = `3`: (`0`, `0`), (`Tclk/5`, `0`), (`Tclk/5+tr`, `VDD`)                                                   |     |
| `V_LOAD`     | `vpwl`                      | `LOAD` / gnd                              | Number of pairs = `3`: (`0`, `VDD`), (`Tclk`, `VDD`), (`Tclk+tr`, `0`)                                                     |     |
| `V_TH3`      | `vdc`                       | `TH<3>` / gnd                             | DC voltage = `th3*VDD`                                                                                                     |     |
| `V_TH2`      | `vdc`                       | `TH<2>` / gnd                             | DC voltage = `th2*VDD`                                                                                                     |     |
| `V_TH1`      | `vdc`                       | `TH<1>` / gnd                             | DC voltage = `th1*VDD`                                                                                                     |     |
| `V_TH0`      | `vdc`                       | `TH<0>` / gnd                             | DC voltage = `th0*VDD`                                                                                                     |     |
| `C_COS<3:0>` | `cap` (iterated ×4)         | `COS<3:0>` / gnd                          | Capacitance = `CL`                                                                                                         |     |
| `C_SIN<3:0>` | `cap` (iterated ×4)         | `SIN<3:0>` / gnd                          | Capacitance = `CL`                                                                                                         |     |
| —            | `gnd`                       | DUT `gnd` pin and every source − terminal | none                                                                                                                       |     |

### Step-by-step: build the schematic

1. **New cell:** In the Library Manager, **File → New → Cell View**. Cell = `TB_CORDIC`, View = `schematic`.
2. **Place the DUT:** Press `i`, choose your library → `CORDIC_TOP` → `symbol`. Set the instance name to `I_DUT`.
3. **Place the sources:** Press `i`, Library = `analogLib`, and place `vdc` ×5, `vpulse` ×1, `vpwl` ×2, `cap` ×2, and several `gnd` symbols.
4. **Set the parameters:** Select each source, press `q` (Edit Properties), and type the values from the table above. Type the variable names (`VDD`, `Tclk`, `tr`, `CL`, `th3`, …) exactly. ADE will pick them up as design variables.
5. **Iterated caps:** For each cap, press `q` and change *Instance Name* to `C_COS<3:0>` (and `C_SIN<3:0>`). One symbol now stands for 4 capacitors, one per bit.
6. **Wire and label the nets.** Draw short stubs with `w`, then label them with `l`:
   - DUT `THETA<3:0>` stub → `TH<3:0>`. Source + terminals → `TH<3>`, `TH<2>`, `TH<1>`, `TH<0>`. They join the bus by name, so you don't need a ripper.
   - DUT `CLK`, `RST_N`, `LOAD` stubs → `CLK`, `RST_N`, `LOAD`, matching the source + terminal labels.
   - DUT `x<3:0>` stub → `COS<3:0>`. DUT `y<3:0>` stub → `SIN<3:0>`. Cap top terminals get the same labels.
   - DUT `vdd` stub and `V_DD` + terminal → `vdd`.
   - DUT `gnd` pin and every source − terminal → wire directly to an `analogLib` **gnd** symbol.
7. **Check and Save** (`Shift+X`). You should get 0 errors. Warnings about floating nets mean a label is misspelled.

> **Shortcut for θ:** instead of 4 vdc sources, you can label the `THETA<3:0>` stub `gnd!,vdd!,gnd!,gnd!` (= 0100), like the K constant inside CORDIC_TOP. The vdc + variable method is better because you can change θ in ADE without editing the schematic.

---

## 3. ADE setup (design variables and analysis)

1. In the TB_CORDIC schematic: **Launch → ADE L** (or ADE Explorer).
2. **Variables → Copy From Cellview.** This pulls in every variable used in the schematic and in the sub-cells (including `Wp`, `Lp`, `Wn`, `Ln` from the DFFs).
3. Set the values (double-click each variable):

| Variable | Value | Notes |
|---|---|---|
| `VDD` | `1.8` | Use your PDK's nominal supply (e.g. 1.8 for 180 nm, 1.0–1.2 for 45 nm). |
| `Wp`, `Lp`, `Wn`, `Ln` | same as `TB_DFF` | Must match the values the DFF was verified with. |
| `Tclk` | `10n` | Clock period. Keep it in the ns range: the TSPC DFF is dynamic and fails at slow clocks. |
| `tr` | `100p` | Rise/fall time of CLK, RST_N, LOAD |
| `CL` | `10f` | Load on each output bit |
| `th3` | `0` | θ = `0100` = 0.5 rad ≈ 28.6° (closest 4-bit code to 30°) |
| `th2` | `1` | |
| `th1` | `0` | |
| `th0` | `0` | |

4. **Analyses → Choose → tran.** Stop time = `60n` (= 6·Tclk; update it if you change `Tclk`). Accuracy = *moderate* (use *conservative* for final power numbers). Enable the analysis and click **OK**.
5. **Model library:** **Setup → Model Libraries**. Make sure your PDK models are loaded with the right corner section (e.g. `tt`), the same as for your earlier testbenches.
6. **Outputs → To Be Plotted → Select On Schematic.** Click the wires `CLK`, `RST_N`, `LOAD`, `COS<3:0>`, `SIN<3:0>`. Then click the **+ terminal of `V_DD`** (a circle around the pin) to save its current for power. Press `Esc`.
7. Optional, to see internal signals: **Outputs → Save All → Select all node voltages**. Afterwards, open `/I_DUT/z<3:0>` and the counter outputs in the **Results Browser**.
8. **Session → Save State** (e.g. `tb_cordic_30deg`), then **Simulation → Netlist and Run**.

---

## 4. Stimulus timing and expected result

![TB_CORDIC_timing.svg](TB_CORDIC_timing.svg)

> `TH<3:0>` (the THETA input) is **constant** for the whole simulation: it comes from DC sources. The changing angle values are in `z<3:0>`, the **internal** z register inside `I_DUT`. z is loaded with θ at edge #1, and then the residual angle is updated every iteration. To plot it, use `/I_DUT/z<3:0>` in the Results Browser, or whatever you named the REGZ output net in CORDIC_TOP.

| Time | Event |
|---|---|
| 0 – 2 ns | `RST_N` = 0. All registers are cleared to 0000. |
| 2 ns | `RST_N` released while CLK is low (required by the TSPC DFF). |
| 5 ns (edge #1) | `LOAD` = 1 → x = K = `0101`, y = `0000`, z = θ = `0100`, counter → 0 |
| 10 ns | `LOAD` drops to 0, between edges, so it never changes at a clock edge. |
| 15, 25, 35, 45 ns (edges #2–#5) | Iterations i = 0, 1, 2, 3 |
| **45 – 55 ns** | **Read the result: `COS<3:0>` = `0111` (0.875), `SIN<3:0>` = `0100` (0.5)** |
| after 55 ns | The circuit keeps iterating, so the outputs are no longer meaningful. |

Expected register values after each edge (hand calculation):

| After edge | i used | x (cos) | y (sin) | z |
|---|---|---|---|---|
| #1 (load) | — | 0101 | 0000 | 0100 |
| #2 | 0 | 0101 | 0101 | 1110 |
| #3 | 1 | 0111 | 0011 | 0010 |
| #4 | 2 | 0111 | 0100 | 0000 |
| #5 | 3 | 0111 | 0100 | 1111 |

True values: cos 30° = 0.866, sin 30° = 0.5. The 4-bit result is within one LSB (0.125).

### Viewing the outputs as binary

In the waveform window, select `COS<0>` … `COS<3>`, then **right-click → Create Bus**. Set the threshold to `VDD/2` and radix = binary. Do the same for `SIN`.

---

## 5. Measurements (ADE Calculator / Outputs → Setup)

Add these as expressions in **Outputs → Setup**:

| Measurement | Expression |
|---|---|
| Average power (W) | `-VDD * average(clip(IT("/V_DD/PLUS") 5n 55n))` |
| Clock-to-output delay (edge #3, COS<1> rises) | `delay(?wf1 VT("/CLK") ?value1 VDD/2 ?edge1 "rising" ?nth1 3 ?wf2 VT("/COS<1>") ?value2 VDD/2 ?edge2 "rising" ?nth2 1)` |
| Output check | `value(VT("/SIN<2>") 50n)` should be ≈ VDD; `value(VT("/SIN<0>") 50n)` should be ≈ 0 |

- **Maximum clock frequency:** reduce `Tclk` (and the stop time, which is always 6·Tclk) until the values at 4.5·Tclk–5.5·Tclk stop matching the table above. The critical path is REG4 → Shifter → ADDSUB4 → MUX2_4 → REG4 setup.
- **Transistor count:** sum the Level 2 counts: 3 × MUX2_4 + 3 × REG4 + 2 × SHIFT4 + 3 × ADDSUB4 + ATAN_ROM + COUNTER2 + 1 INV.
- **PVT runs:** use the same testbench. Change the model section (`ff`, `ss`, …), `VDD` (±10%), and temperature (**Setup → Temperature**: −40, 27, 125). Record power and delay for each.
