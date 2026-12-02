# Task 5: PVT Analysis, Step by Step (CORDIC_TOP_test)

Related: [Task 5 - PVT Sensitivity](../../Results/05_PVT.md) · [Pending Analysis](../../Results/README.md) · [TestCircuit](../../Schematics/CORDIC_TOP/Testbench.md)

Complete instructions for running the PVT analysis on **CORDIC_TOP_test** only. The ADDSUB4 / REG4 block sweeps come later. They only fill the "tp ADDSUB4" and "tcq REG4" columns, and nothing in the matrix or the signoff depends on them.

> [!important] 📁 Data verification plan: CSV files
> Many values in this note were first **read from screenshots or from the plotted curves**. **All of them have now been checked against the exported CSV files** (2026-11-26), and the exact CSV values have replaced the approximate ones. The CSVs are kept in `Final Project/Evidence/PVT_results/pvtanalysisresultsexport/` (file names prefixed `PVT_RESULTS_`).
>
> | Step | CSV file | Status |
> |---|---|---|
> | 7 | `step7_coarse_1n-6n.csv`, `step7_refine_1p5n-1p8n.csv` | ✅ checked; 1.80n row corrected, 1.55n row replaced with CSV values |
> | 8 | `step8_vdd_sweep.csv` | ✅ checked; 1.98 V row corrected (marker was off the sweep point) |
> | 9 | `step9_Pleak_vs_VDD.csv` | ✅ checked; all values match |
> | 10 | `step10_1p62V_refine.csv`, `step10_1p98V_refine.csv` | ✅ checked; curve readings replaced with CSV values, cut-offs confirmed |
> | 12 | `step12_m40C_refine.csv`, `step12_125C_refine.csv` | ✅ checked; f_max values confirmed (no CSV for the leakage runs) |
> | 16 | `step16_pvt_10n.csv` | ✅ checked; all 45 corners match |
> | 17 | `step17_pvt_fmax.csv` | ✅ checked; Tclk,min recomputed from the CSV, all match |
> | 20 | `step20_fmin_FF_1p98_125C_refine.csv` (wide-sweep CSV not exported) | ✅ refine sweep checked and updated; wide sweep still from the plot |
> | 22 | `step22_signoff_3p5n.csv` (Run A); `step22_signoff_3p5n_theta1100.csv` only if Run B is done later | ✅ Run A checked; all values match |

**This testbench:**

| Item | Name |
|---|---|
| Library / cell | `VLSI_Project` / `CORDIC_TOP_test` |
| DUT instance | `I0` (CORDIC_TOP) |
| Supply source | `V1` (vdc = VDD) |
| Clock source | `V0` (vpulse), net `CLK` |
| Reset / Load sources | `V6` → `RST_IN`, `V7` → `LOAD` (vpwl) |
| θ sources | `V2…V5` → `THETA<3:0>` (vdc = thN*VDD) |
| Outputs | `cos<3:0>`, `sin<3:0>` (lowercase, no load caps) |
| Rise time variable | `Tr` |
| Model file | `/home2/install_old/FOUNDRY/analog/180nm/models/spectre/gpdk.scs` |

**Test angle:** θ = `0100` (th3..th0 = 0 1 0 0). Expected: **x1…x5 = 5 5 7 7 7**, **y1…y5 = 0 5 3 4 4**.

> **Rule for ADE forms:** any form field that uses a variable must wrap it in `VAR("…")` (e.g. Stop Time = `6*VAR("Tclk")`). Schematic properties (`q` on a source) can use plain names (`Tclk/5`).

---

## Phase 1: Prepare the testbench

### Step 1: Make every source follow VDD and Tclk
1. Open `VLSI_Project → CORDIC_TOP_test → schematic`.
2. Select each source, press `q`, and check:

| Source | Net | Must be |
|---|---|---|
| `V1` (vdc) | vdd | DC voltage = `VDD` |
| `V0` (vpulse) | CLK | Voltage 1 = `0`, Voltage 2 = `VDD`, Delay = `Tclk/2`, Rise = Fall = `Tr`, Pulse width = `Tclk/2-Tr`, Period = `Tclk` |
| `V6` (vpwl) | RST_IN | 3 pairs: (`0`, `0`), (`Tclk/5`, `0`), (`Tclk/5+Tr`, `VDD`) |
| `V7` (vpwl) | LOAD | 3 pairs: (`0`, `VDD`), (`Tclk`, `VDD`), (`Tclk+Tr`, `0`) |
| `V2…V5` (vdc) | THETA<3:0> | `th3*VDD` … `th0*VDD` |

3. Replace any fixed `1.8` with `VDD`, and any fixed time (`2n`, `10n`) with the `Tclk` expression.
   - **Why it matters:** with fixed times, at Tclk = 2 ns the reset would release after clock edge #1 and LOAD would stay high for several edges, so every fast-clock result would be wrong.
4. `Shift+X` → **0 errors**.

### Step 2: Open ADE L and set the model section
1. Schematic → **Launch → ADE L** → **Session → Load State** → your original state (e.g. `tb_cordic_30deg`).
2. **Setup → Model Libraries.** The `gpdk.scs` row shows Section `stat`.
   - `stat` is the statistical (Monte Carlo) section. Without Monte Carlo it simulates at mean values, so your Task 1 results are still valid. Keep `stat` for Task 6.
3. **Double-click `stat`** in the Section column → pick (or type) **`NN`** → Enter → **Apply → OK**.
4. Note the other section names the drop-down offers (`FF SS FS SF`). They are case-sensitive.
   - Optional terminal check: `grep -n "section" /home2/install_old/FOUNDRY/analog/180nm/models/spectre/gpdk.scs`

### Step 3: Set nominal conditions
1. Design Variables (double-click to edit):

| Variable | Value |
|---|---|
| `VDD` | `1.8` |
| `Tclk` | `10n` |
| `Tr` | `100p` |
| `th3 th2 th1 th0` | `0` `1` `0` `0` |
| `Wp` / `Wn` / `Lp` / `Ln` | `2u` / `1u` / `180n` / `180n` (unchanged) |

2. **°C box** (top-left of ADE L) or **Setup → Temperature** = `27`.
3. Double-click the **tran** row:
   - **Stop Time** = `6*VAR("Tclk")` (a plain `6*Tclk` gives "String does not represent a numeric value").
   - Accuracy = moderate, Enabled ticked → **OK**.
   - The row should read `0 6*VAR("Tclk") moderate`.
4. **Outputs → Save All…** → *Select signals to output* = `allpub` → OK.
5. **Outputs → To Be Plotted → Select On Schematic** → click the **+ terminal of V1** → `Esc`. (`V1/PLUS` should show Save = yes.)

### Step 4: Add the output expressions

**4.1 Find the internal net names**
1. Navigator → expand `VLSI_Project CORDIC_TOP` → the instance is **`I0`**.
2. Select `I0` → **Edit → Hierarchy → Descend Read**.
3. Click the wire between the X-MUX (MUX2_4) output and the X-register (REG4) D input, and read its name at the bottom of the window. Do the same for Y and Z.
4. `Ctrl+E` to go back up.
5. Below these nets are written `xm`, `ym`, `zm`. **Replace them with your real names.**

**4.2 Bit-decoding outputs (x1…x5, y1…y5)**

**Outputs → Setup…** → type the **Name**, paste the **Expression**, tick **Will be Plotted/Evaluated**, click **Add**.

> These use arithmetic, not `if()`. `if()` returns nothing in a parametric sweep (blank Value column). This version gives ≈ the integer code (e.g. 6.99 for 7) and works in single runs, parametric sweeps and ADE XL.
> To replace existing ones: click the output in the list → paste the new expression → **Change**.

**x1**
```
(8*value(VT("/cos<3>") 1*VAR("Tclk")) + 4*value(VT("/cos<2>") 1*VAR("Tclk")) + 2*value(VT("/cos<1>") 1*VAR("Tclk")) + value(VT("/cos<0>") 1*VAR("Tclk")))/VAR("VDD")
```
**x2**
```
(8*value(VT("/cos<3>") 2*VAR("Tclk")) + 4*value(VT("/cos<2>") 2*VAR("Tclk")) + 2*value(VT("/cos<1>") 2*VAR("Tclk")) + value(VT("/cos<0>") 2*VAR("Tclk")))/VAR("VDD")
```
**x3**
```
(8*value(VT("/cos<3>") 3*VAR("Tclk")) + 4*value(VT("/cos<2>") 3*VAR("Tclk")) + 2*value(VT("/cos<1>") 3*VAR("Tclk")) + value(VT("/cos<0>") 3*VAR("Tclk")))/VAR("VDD")
```
**x4**
```
(8*value(VT("/cos<3>") 4*VAR("Tclk")) + 4*value(VT("/cos<2>") 4*VAR("Tclk")) + 2*value(VT("/cos<1>") 4*VAR("Tclk")) + value(VT("/cos<0>") 4*VAR("Tclk")))/VAR("VDD")
```
**x5**
```
(8*value(VT("/cos<3>") 5*VAR("Tclk")) + 4*value(VT("/cos<2>") 5*VAR("Tclk")) + 2*value(VT("/cos<1>") 5*VAR("Tclk")) + value(VT("/cos<0>") 5*VAR("Tclk")))/VAR("VDD")
```
**y1**
```
(8*value(VT("/sin<3>") 1*VAR("Tclk")) + 4*value(VT("/sin<2>") 1*VAR("Tclk")) + 2*value(VT("/sin<1>") 1*VAR("Tclk")) + value(VT("/sin<0>") 1*VAR("Tclk")))/VAR("VDD")
```
**y2**
```
(8*value(VT("/sin<3>") 2*VAR("Tclk")) + 4*value(VT("/sin<2>") 2*VAR("Tclk")) + 2*value(VT("/sin<1>") 2*VAR("Tclk")) + value(VT("/sin<0>") 2*VAR("Tclk")))/VAR("VDD")
```
**y3**
```
(8*value(VT("/sin<3>") 3*VAR("Tclk")) + 4*value(VT("/sin<2>") 3*VAR("Tclk")) + 2*value(VT("/sin<1>") 3*VAR("Tclk")) + value(VT("/sin<0>") 3*VAR("Tclk")))/VAR("VDD")
```
**y4**
```
(8*value(VT("/sin<3>") 4*VAR("Tclk")) + 4*value(VT("/sin<2>") 4*VAR("Tclk")) + 2*value(VT("/sin<1>") 4*VAR("Tclk")) + value(VT("/sin<0>") 4*VAR("Tclk")))/VAR("VDD")
```
**y5**
```
(8*value(VT("/sin<3>") 5*VAR("Tclk")) + 4*value(VT("/sin<2>") 5*VAR("Tclk")) + 2*value(VT("/sin<1>") 5*VAR("Tclk")) + value(VT("/sin<0>") 5*VAR("Tclk")))/VAR("VDD")
```

**4.3 Power and arrival-time outputs**

**Pavg** (average power over one computation, edges #1 → #6)
```
-VAR("VDD")*average(clip(IT("/V1/PLUS") 0.5*VAR("Tclk") 5.5*VAR("Tclk")))
```
**E_comp** (energy per sin/cos result)
```
-VAR("VDD")*integ(clip(IT("/V1/PLUS") 0.5*VAR("Tclk") 5.5*VAR("Tclk")))
```
**arr_x** (clock edge #2 → x register D input)
```
delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 2 ?wf2 VT("/I0/xm<1>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
```
**arr_y**
```
delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 2 ?wf2 VT("/I0/ym<1>") ?value2 VAR("VDD")/2 ?edge2 "rising" ?nth2 1)
```
**arr_z**
```
delay(?wf1 VT("/CLK") ?value1 VAR("VDD")/2 ?edge1 "rising" ?nth1 2 ?wf2 VT("/I0/zm<3>") ?value2 VAR("VDD")/2 ?edge2 "falling" ?nth2 1)
```

Click **OK** when all 15 outputs are added.

### Step 5: Nominal check and save
1. **Simulation → Netlist and Run.**
2. Check the **Value** column:
   - x1…x5 ≈ `5 5 7 7 7`, y1…y5 ≈ `0 5 3 4 4` (within ±0.1).
   - `Pavg` positive (mW range for this design).
   - `E_comp` ≈ `Pavg × 50n` (≈ 54.7 pJ was seen in the sweep).
   - `arr_x` ≈ 1.1 ns, `arr_y` ≈ 0.55 ns (from the first sweep).
3. If a Value is **blank or eval err**:
   - x/y: check `cos`/`sin` spelling and case.
   - Pavg/E_comp: V1 + terminal current isn't saved (Step 3.5).
   - arr_*: wrong `I0`/`xm`/`ym`/`zm` names, or `allpub` not set.
4. **Session → Save State → `cordic_pvt`.**

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-19)
> **Conditions:** CORDIC_TOP_test, gpdk180 section `NN`, VDD = 1.8 V, 27 °C, θ = `0100`, **Tclk = 10 ns (100 MHz)**, Tr = 100p, tran moderate, outputs unloaded.
>
> | Output | Measured | Expected | Match? |
> |---|---|---|---|
> | x1 … x5 | 5, 5.00002, 7, 7.00001, 7.00001 | 5 5 7 7 7 | ✅ |
> | y1 … y5 | 4.35 µ (≈ 0), 5.00001, 3.00001, 4.00002, 4.00001 | 0 5 3 4 4 | ✅ |
> | **Pavg** | **1.09525 mW** | — | info |
> | **E_comp** | **54.7623 pJ** per sin/cos result | ≈ Pavg × 5·Tclk | ✅ (1.09525 mW × 50 ns = 54.76 pJ) |
> | **arr_x** | **1.13023 ns** | — | longest path (x) |
> | **arr_y** | **536.723 ps** | — | info |
> | **arr_z** | **721.048 ps** | — | info |
>
> - All codes are within 0.0001 of the ideal integers at 10 ns, so the circuit is fully settled at 100 MHz.
> - **Critical path = path through x** (arr_x = 1.13 ns > arr_z > arr_y). This agrees with Step 7, where x3/x4/x5 failed first.
> - Measured Tclk,min (Step 7) = 1.60 ns, so about 0.47 ns of the cycle is needed beyond the x arrival time (register setup and TSPC clock-phase timing).

**📷 Evidence: ADE L Outputs pane after the nominal run at Tclk = 10 ns (screenshot, 2026-11-19)**
![step5_nominal_outputs_10n.png](step5_nominal_outputs_10n.png)

### Step 6: Leakage state
1. **Analyses → Choose → dc** → tick **Save DC Operating Point** → OK.
2. Analyses pane: **untick Enable** on `tran`.
3. Outputs pane: untick **Plot** for x1…y5, Pavg, E_comp, arr_*.
4. **Outputs → Setup…** → Name `Pleak`:
   ```
   -VAR("VDD")*IDC("/V1/PLUS")
   ```
5. **Netlist and Run.** Expect pW–nW at 27 °C. Exactly 0 means the wrong current; µW means something is floating or shorted.
6. **Session → Save State → `cordic_leak`.**
7. **Session → Load State → `cordic_pvt`.**

> [!success] 🔬 Measured result: practical observation (simulation run 2026-11-19)
> **Conditions:** state `cordic_leak`, dc analysis with DC operating point (tran disabled), gpdk180 `NN`, VDD = 1.8 V, 27 °C, θ = `0100`.
>
> | Output | Measured |
> |---|---|
> | **Pleak** | **8.46395 nW** |
>
> - Within the expected pW–nW range, so the right current is being read.
> - The DC operating point uses each source's t = 0 value (CLK = 0, RST_IN = 0, LOAD = VDD), so this is the leakage in the reset/load input state.
> - Leakage share at 100 MHz: 8.46 nW / 1.095 mW ≈ **7.7 × 10⁻⁶ (≈ 0.0008 %)** of Pavg, which is negligible at 27 °C.

**📷 Evidence: ADE L Outputs pane after the DC leakage run, `cordic_leak` state (screenshot, 2026-11-19)**
![step6_Pleak_nominal.png](step6_Pleak_nominal.png)

### Step 7: Nominal maximum clock (Tclk,min)
1. Check that `cordic_pvt` is at NN, 1.8 V, 27 °C:
   - **Session → Load State → `cordic_pvt`** (ADE L doesn't show which state is loaded; the bottom-right status bar shows `State: cordic_pvt`).
   - Design Variables: `VDD = 1.8`, `Tclk = 10n`.
   - **Setup → Model Libraries**: Section `NN`.
   - °C box: `27`.
2. In the Outputs pane, tick **Plot** for x1…y5. Untick arr_* (and Pavg/E_comp if you want a cleaner plot).
3. **Tools → Parametric Analysis:**

| Field | Value |
|---|---|
| Variable | `Tclk` |
| Range Type | From/To |
| **From** | `1n` (smaller value first, or you get "Infinite series specified") |
| **To** | `6n` |
| Step Mode | Linear Steps |
| Step Size | `0.25n` |

4. Press the green **Run** button. Wait for **Status: Ready**. Check the plot's title-bar time is new: unticking outputs doesn't change an old plot.
5. Each output plots as a curve against Tclk. Starting at 6n, move left until any of these leaves its ±0.5 band:
   - **x3 = 7, y3 = 3, x4 = 7, y4 = 4, x5 = 7, y5 = 4**
6. The last Tclk where all six are correct is the coarse **Tclk,min**. Note **which output fails first**.
   - Hint from the first sweep: E_comp is flat (≈ 54.7 pJ) down to **2.0n** and falls below that, so expect Tclk,min ≈ 2.0–2.25 ns.
7. **Refine:** From = (value − 0.25n), To = (value + 0.25n), Step `0.05n`.
8. Record **Tclk,min(NN)** and **f_max = 1/Tclk,min**.
9. Close the Parametric window. Set `Tclk = 10n`.

| θ      | Tclk,min (ns) | f_max (MHz) | First output to fail |
| ------ | ------------- | ----------- | -------------------- |
| `0100` | **1.60** 🔬 | **625** 🔬 | x3, x4, x5 (and y4, y5) at 1.55 ns 🔬 |

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-19)
> **Conditions:** CORDIC_TOP_test, gpdk180 section `NN`, VDD = 1.8 V, 27 °C, θ = `0100`, Tr = 100p, outputs unloaded.
> **Method:** ADE L Parametric Analysis on `Tclk`. Coarse sweep 1n → 6n (step 0.25n), then refine sweep 1.5n → 1.8n (step 0.05n). Values read with vertical markers on the x/y code outputs and checked against the CSV export. Pass = every one of x3…y5 within ±0.5 of `7 3 7 4 7 4`.
>
> **Coarse sweep (1n → 6n, step 0.25n)**
> - All outputs flat and correct for Tclk ≥ 1.75n; wrong at 1.5n and below.
> - E_comp flat at ≈ 54.7 pJ for Tclk ≥ 2n (54.68 pJ read at 5n) and drops below that. Pavg rises from ≈ 1.8 mW (6n) to ≈ 7 mW (1n).
> - Self-check: Pavg × 5·Tclk ≈ E_comp, so the power expressions are consistent.
>
> **Refine sweep (1.5n → 1.8n, step 0.05n): marker readings**
>
> | Tclk | x1 | x2 | x3 | x4 | x5 | y1 | y2 | y3 | y4 | y5 | Result |
> |---|---|---|---|---|---|---|---|---|---|---|---|
> | 1.80n | 5.000 | 5.014 | 6.849 | 6.977 | 7.027 | 0.0017 | 4.889 | 2.993 | 4.000 | 4.101 | ✅ pass |
> | 1.75n | 5.000 | 5.051 | 6.838 | 6.981 | 7.059 | 0.0022 | 4.914 | 2.985 | 4.000 | 3.917 | ✅ pass |
> | 1.70n | 5.000 | 5.094 | 6.870 | 6.990 | 7.016 | 0.0017 | 4.956 | 2.977 | 4.001 | 3.908 | ✅ pass |
> | 1.65n | 5.000 | 5.115 | 6.929 | 6.999 | 6.999 | 0.0013 | 4.995 | 2.978 | 4.001 | 3.925 | ✅ pass |
> | **1.60n** | 5.000 | 5.092 | 6.982 | 7.103 | 6.955 | 0.0024 | 5.003 | 3.026 | 4.001 | 3.997 | ✅ **last pass** |
> | 1.55n | 5.000 | 5.052 | 15.009 | 15.000 | 14.999 | 0.0029 | 5.000 | 2.991 | 2.001 | 1.000 | ❌ **first fail** (values from the CSV) |
>
> **Result:** Tclk,min(NN) = **1.60 ns** → **f_max ≈ 625 MHz** (resolution 0.05 ns; the true limit lies between 1.55 and 1.60 ns).
> **Failure mode:** at 1.55 ns, x3, x4, x5 jump to 15 and y4/y5 go wrong while y3 is still correct, so the **x datapath fails first** (already in the iteration after edge #3).
> Note: the plot joins sweep points with straight lines; only values at the 0.05 ns grid points are real simulation results.

**📷 Evidence: simulation screenshots (practical observation, 2026-11-19)**

Coarse sweep, x1…y5 vs Tclk (1n → 6n), markers at 1.75n:
![step7_coarse_1n-6n_markers_at_1p75n.png](step7_coarse_1n-6n_markers_at_1p75n.png)

Coarse sweep, Pavg and E_comp vs Tclk (1n → 6n):
![step7_coarse_Pavg_Ecomp_vs_Tclk.png](step7_coarse_Pavg_Ecomp_vs_Tclk.png)

Refine sweep (1.5n → 1.8n), vertical marker at 1.80n:
![step7_refine_1p80n.png](step7_refine_1p80n.png)

Refine sweep, marker at 1.75n:
![step7_refine_1p75n.png](step7_refine_1p75n.png)

Refine sweep, marker at 1.70n:
![step7_refine_1p70n.png](step7_refine_1p70n.png)

Refine sweep, marker at 1.65n:
![step7_refine_1p65n.png](step7_refine_1p65n.png)

Refine sweep, marker at **1.60n (last passing point = Tclk,min)**:
![step7_refine_1p60n.png](step7_refine_1p60n.png)

> [!summary] ✅ Phase 1 summary: nominal (NN, 1.8 V, 27 °C, θ = `0100`), practical observations 2026-11-19
>
> | Quantity | Value | Step |
> |---|---|---|
> | Functional at 100 MHz | ✅ x = 5 5 7 7 7, y = 0 5 3 4 4 | 5 |
> | Pavg @ 100 MHz | 1.09525 mW | 5 |
> | E_comp (energy per sin/cos) | 54.76 pJ | 5 |
> | Arrival x / y / z | 1.130 ns / 0.537 ns / 0.721 ns | 5 |
> | Pleak | 8.46 nW | 6 |
> | Tclk,min | 1.60 ns | 7 |
> | f_max | ≈ 625 MHz | 7 |
> | First failure | x datapath (x3/x4/x5), then y4/y5, at 1.55 ns | 7 |
>
> CSV exports of the Step 7 sweeps are in `Evidence/PVT_results/pvtanalysisresultsexport/`; the values above have been checked against them.

---

## Phase 2: Voltage sweep (NN, 27 °C)

### Step 8: Power and arrival vs VDD
1. Load `cordic_pvt`, `Tclk = 10n`.
2. **Tools → Parametric Analysis:** Variable `VDD`, From `1.62`, To `1.98`, Linear Steps, Step `0.06` (7 points) → Run.
3. Check x5 ≈ 7 and y5 ≈ 4 at every VDD.
4. Read 1.62 / 1.80 / 1.98 with markers (`m`). **File → Save Image**, and **File → Export → CSV**.

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-19)
> **Conditions:** state `cordic_pvt`, gpdk180 `NN`, 27 °C, θ = `0100`, **Tclk = 10 ns (100 MHz)**. ADE L Parametric Analysis on `VDD`, 1.62 → 1.98 V, step 0.06 V (7 points). Values read with vertical markers; the table uses the exact values from the CSV export (`step8_vdd_sweep.csv`).
>
> | VDD (V) | Pavg | E_comp | arr_x | arr_y | arr_z |
> |---|---|---|---|---|---|
> | 1.62 (−10 %) | 861.167 µW | 43.058 pJ | 1.30334 ns | 606.524 ps | 815.739 ps |
> | 1.80 (nominal) | 1.09525 mW | 54.762 pJ | 1.13023 ns | 536.723 ps | 721.048 ps |
> | 1.98 (+10 %) | 1.36475 mW | 68.238 pJ | 1.01696 ns | 487.551 ps | 655.121 ps |
>
> **Change relative to 1.80 V:**
>
> | Quantity | at 1.62 V | at 1.98 V | Expected (theory) |
> |---|---|---|---|
> | Pavg / E_comp | −21.4 % | +24.6 % | −19 % / +21 % if ∝ VDD² |
> | arr_x (critical path) | +15.3 % | −10.0 % | about ±10–15 % |
> | arr_y | +13.0 % | −9.2 % | about ±10–15 % |
> | arr_z | +13.1 % | −9.1 % | about ±10–15 % |
>
> - **Power rises a little faster than VDD²** (fitted exponent ≈ 2.3). A likely reason is short-circuit current during switching, which also grows with VDD, on top of the CV² switching energy.
> - E_comp changes by exactly the same ratio as Pavg, as it should at a fixed clock (E_comp = Pavg × 5·Tclk).
> - **Delay falls as VDD rises**, and the effect is stronger at low VDD (+15 % vs −10 %), matching t ∝ VDD/(VDD − Vt)^α.
> - The x path stays the longest at every VDD.
> - ✅ Functional check at 1.62 V and Tclk = 10 ns confirmed separately in **Step 10, Part A1** (x = 5 5 7 7 7, y = 0 5 3 4 4). The 1.98 V check follows in Part B1.

**📷 Evidence: VDD sweep with vertical marker at 1.62 V (screenshot, 2026-11-19)**
![step8_vdd_sweep_marker_1p62V.png](step8_vdd_sweep_marker_1p62V.png)

**📷 Evidence: VDD sweep with vertical marker at 1.80 V**
![step8_vdd_sweep_marker_1p80V.png](step8_vdd_sweep_marker_1p80V.png)

**📷 Evidence: VDD sweep with vertical marker at 1.98 V**
![step8_vdd_sweep_marker_1p98V.png](step8_vdd_sweep_marker_1p98V.png)

### Step 9: Leakage vs VDD
1. Load `cordic_leak`.
2. Same VDD sweep → record `Pleak` at 1.62 / 1.80 / 1.98. Save the plot and CSV.

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-19)
> **Conditions:** state `cordic_leak` (dc analysis, DC operating point, tran disabled), gpdk180 `NN`, 27 °C, θ = `0100`. ADE L Parametric Analysis on `VDD`, 1.62 → 1.98 V, step 0.06 V. Values read with vertical markers and confirmed against the CSV export (`step9_Pleak_vs_VDD.csv`).
>
> | VDD (V) | Pleak | Leakage current (Pleak / VDD) | Change in Pleak vs 1.80 V |
> |---|---|---|---|
> | 1.62 (−10 %) | **7.0567 nW** | 4.356 nA | −16.6 % |
> | 1.80 (nominal) | **8.4640 nW** | 4.702 nA | — |
> | 1.98 (+10 %) | **10.0411 nW** | 5.071 nA | +18.6 % |
>
> - The 1.80 V value (8.464 nW) matches the single Step 6 run, so the setup is consistent.
> - **Leakage power rises faster than linearly with VDD**: fitted Pleak ∝ VDD^≈1.75 (exponent 1.73 going down, 1.79 going up).
> - The **leakage current itself also rises** (−7.4 % / +7.9 %, ≈ VDD^0.76). If the off-current were constant, power would rise only in proportion to VDD. The extra rise fits **DIBL**: a higher drain voltage lowers the threshold voltage, so the transistors leak more.
> - The curve bends slightly upward (convex), consistent with the faster-than-linear trend.
> - Leakage stays negligible at 27 °C: about **8 × 10⁻⁶ of Pavg** at 1.62 V (7.06 nW / 0.861 mW) and **7 × 10⁻⁶** at 1.98 V (10.04 nW / 1.365 mW).

**📷 Evidence: Pleak vs VDD with vertical marker at 1.62 V (screenshot, 2026-11-19)**
![step9_Pleak_vs_VDD_marker_1p62V.png](step9_Pleak_vs_VDD_marker_1p62V.png)

**📷 Evidence: Pleak vs VDD, marker at 1.80 V**
![step9_Pleak_vs_VDD_marker_1p80V.png](step9_Pleak_vs_VDD_marker_1p80V.png)

**📷 Evidence: Pleak vs VDD, marker at 1.98 V**
![step9_Pleak_vs_VDD_marker_1p98V.png](step9_Pleak_vs_VDD_marker_1p98V.png)

### Step 10: f_max vs VDD
1. Load `cordic_pvt`. Set `VDD = 1.62` → run the Step 7 Tclk sweep (+ refine) → record f_max.
2. Repeat with `VDD = 1.98`.
3. Set `VDD = 1.8` again.

🔬 = measured (practical observation 2026-11-19); f_max values from Step 10 confirmed from the CSV exports.

| VDD (V) | f_max (MHz) | P_avg @ 100 MHz (mW) | P_leak (nW) | max arr (ps) |
|---|---|---|---|---|
| 1.62 | 541 🔬 | 0.861 🔬 | 7.06 🔬 | 1303 🔬 |
| 1.80 | 625 🔬 | 1.095 🔬 | 8.46 🔬 | 1130 🔬 |
| 1.98 | 690 🔬 | 1.365 🔬 | 10.04 🔬 | 1017 🔬 |

**Expect:** delay ∓10–15 %, P_avg −19 % / +21 % (∝ VDD²), leakage rising faster than linearly.

#### Part A: VDD = 1.62 V

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-20)
> **Conditions:** state `cordic_pvt` (arithmetic x/y expressions), gpdk180 `NN`, **VDD = 1.62 V**, 27 °C, θ = `0100`, Tr = 100p. Pass = every one of x3…y5 within ±0.5 of `7 3 7 4 7 4`.
>
> **A1: functional check at Tclk = 10 ns (single run)**
>
> | x1 … x5 | y1 … y5 | Result |
> |---|---|---|
> | 5 5 7 7 7 | 0 5 3 4 4 | ✅ correct at 1.62 V |
>
> **A2: coarse Tclk sweep (1n → 2n, step 0.25n)**
> - Pass at 2.0 ns, fail at 1.75 ns. At 1.75 ns (marker at 1.7511n): x3 = 14.97, x4 = 14.96, x5 = 14.96, y3 = 2.988, y4 = 2.009, y5 = 1.013 ❌.
>
> **A3: refine sweep (1.75n → 2.05n, step 0.05n)**
>
> | Tclk | x3 | x4 | x5 | y3 | y4 | y5 | Result | Source |
> |---|---|---|---|---|---|---|---|---|
> | 2.00n | 6.851 | 6.978 | 7.103 | 2.994 | 4.000 | 3.954 | ✅ | marker at 2.0n |
> | 1.95n | 6.838 | 6.983 | 7.067 | 2.986 | 4.000 | 3.922 | ✅ | marker at 1.9506n |
> | 1.90n | 6.862 | 6.992 | 7.025 | 2.978 | 4.001 | 3.906 | ✅ | marker at 1.9003n |
> | **1.85n** | 6.910 | 6.999 | 7.002 | 2.978 | 4.001 | 3.919 | ✅ **last pass** | CSV |
> | 1.80n | 14.931 | 15.214 | 14.960 | 2.981 | 2.001 | 3.000 | ❌ **first fail** | CSV |
> | 1.75n | 15.005 | 15.000 | 14.999 | 2.988 | 2.001 | 1.000 | ❌ | CSV |
>
> x1, x2, y1, y2 stay at 5, 5, 0, 5 throughout (e.g. at 2.0n: 4.99998, 5.033, 1.66 m, 4.897).
>
> **Result:** Tclk,min(1.62 V) = **1.85 ns** → **f_max ≈ 541 MHz** (resolution 0.05 ns; the true limit lies between 1.80 and 1.85 ns).
> - Compared with nominal (1.60 ns / 625 MHz at 1.8 V): Tclk,min **+15.6 %**, f_max **−13.5 %**. This matches the **+15.3 %** increase in arr_x measured at 1.62 V in Step 8.
> - **Failure mode:** same as at 1.8 V. x3/x4/x5 jump to ≈ 15 and y4/y5 go wrong while y3 is still correct, so the **x datapath fails first**.
> - Note: markers at 1.9003n and 1.9506n are a fraction of a picosecond off the sweep points; on the flat (passing) part of the curves this makes no visible difference. All values in the table have been checked against the CSV export (`step10_1p62V_refine.csv`); the 1.85n/1.80n/1.75n rows are taken directly from it.

**📷 Evidence: A1 Outputs pane, VDD = 1.62 V, Tclk = 10 ns (screenshot, 2026-11-20)**
![step10_A1_outputs_1p62V_10n.png](step10_A1_outputs_1p62V_10n.png)

**📷 Evidence: A2 coarse sweep, marker near 2.0n (pass)**
![step10_A2_coarse_1p62V_marker_2n.png](step10_A2_coarse_1p62V_marker_2n.png)

**📷 Evidence: A2 coarse sweep, marker at 1.75n (fail)**
![step10_A2_coarse_1p62V_marker_1p75n.png](step10_A2_coarse_1p62V_marker_1p75n.png)

**📷 Evidence: A3 refine sweep, marker at 2.00n**
![step10_A3_refine_1p62V_marker_2p00n.png](step10_A3_refine_1p62V_marker_2p00n.png)

**📷 Evidence: A3 refine sweep, marker at 1.95n**
![step10_A3_refine_1p62V_marker_1p95n.png](step10_A3_refine_1p62V_marker_1p95n.png)

**📷 Evidence: A3 refine sweep, marker at 1.90n (curves show the pass → fail step between 1.80n and 1.85n)**
![step10_A3_refine_1p62V_marker_1p90n.png](step10_A3_refine_1p62V_marker_1p90n.png)

#### Part B: VDD = 1.98 V

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-20)
> **Conditions:** state `cordic_pvt`, gpdk180 `NN`, **VDD = 1.98 V**, 27 °C, θ = `0100`. Refine sweep only (no coarse sweep): `Tclk` 1.3n → 1.7n, step 0.05n.
>
> **B1: functional check at Tclk = 10 ns:** ⏳ **pending.** The Outputs-pane screenshot sent for B1 shows `VDD = 1.62` in the Design Variables, so it is the Part A1 run, not a 1.98 V run. Redo: set `VDD = 1.98`, `Tclk = 10n` → Netlist and Run → screenshot.
>
> **B2: refine sweep (values from the CSV export `step10_1p98V_refine.csv`)**
>
> | Tclk | x3, x4, x5 | y3 | y4 | y5 | Result |
> |---|---|---|---|---|---|
> | 1.30n – 1.40n | 14.999–15.016 | 2.994–2.997 | 2.001 | 0.999–1.000 | ❌ fail |
> | **1.45n** | 7.006, 7.050, 6.971 | 2.989 | 4.001 | 3.998 | ✅ **last pass** (first passing point going up) |
> | 1.50n – 1.70n | 6.839–7.118 | 2.976–2.997 | 4.000–4.001 | 3.908–4.115 | ✅ pass |
>
> x1, x2, y1, y2 stay at 5, 5, 0, 5 over the whole range.
>
> **Result (confirmed from the CSV):** Tclk,min(1.98 V) = **1.45 ns** → **f_max ≈ 690 MHz** (resolution 0.05 ns; the true limit lies between 1.40 and 1.45 ns).
> - Compared with nominal (1.60 ns / 625 MHz at 1.8 V): Tclk,min **−9.4 %**, f_max **+10.3 %**. This matches the **−10.0 %** change in arr_x measured at 1.98 V in Step 8.
> - **Failure mode:** same as at 1.62 V and 1.8 V. x3/x4/x5 jump to ≈ 15 and y4/y5 go wrong while y3 stays correct, so the **x datapath fails first**.
> - Consistency check on VDD: at 1.62 V everything below 1.85 ns failed, but this sweep passes from 1.45 ns, so this run was not at 1.62 V. The result fits the expected 1.98 V value.
>
> 📁 **Data note:** the first readings were taken from the plot; they have been replaced with the exact values from the exported CSV file of this sweep (`step10_1p98V_refine.csv`).

**📷 Evidence: B2 refine sweep, VDD = 1.98 V, Tclk 1.3n → 1.7n (screenshot, 2026-11-20). The pass → fail step is between 1.40n and 1.45n.**
![step10_B2_refine_1p98V_1p3n-1p7n.png](step10_B2_refine_1p98V_1p3n-1p7n.png)

> [!note] 📁 Data compilation for Step 10
> All Step 10 cut-off values (Parts A and B) have been re-checked against the exported CSV files (`step10_1p62V_refine.csv`, `step10_1p98V_refine.csv`), and values first read from the curves have been replaced by the exact CSV values. The A2 coarse-sweep marker values have no CSV and are left as read.

---

## Phase 3: Temperature sweep (NN, 1.8 V)

### Step 11: Power and arrival vs temperature
1. Load `cordic_pvt`, `Tclk = 10n`.
2. °C box / **Setup → Temperature** = `-40` → **Netlist and Run** → record Pavg, arr_x/y/z, x5, y5.
3. Repeat with `27` and `125`.

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-20)
> **Conditions:** state `cordic_pvt`, gpdk180 `NN`, VDD = 1.8 V, θ = `0100`, **Tclk = 10 ns (100 MHz)**, single transient runs. The temperature is set in the ADE L °C box (visible in the screenshots). The 27 °C row is taken from Step 5.
>
> **Functional check:**
>
> | Temp | x1 … x5 | y1 … y5 | Result |
> |---|---|---|---|
> | −40 °C | 5, 5.00002, 7.00001, 7.00001, 7 | 2.39 µ (≈ 0), 5.00001, 3.00001, 4.00002, 4.00001 | ✅ |
> | 27 °C (Step 5) | 5, 5.00002, 7, 7.00001, 7.00001 | 4.35 µ (≈ 0), 5.00001, 3.00001, 4.00002, 4.00001 | ✅ |
> | 125 °C | 5, 5.00005, 7.00002, 7.00003, 7.00001 | 18.3 µ (≈ 0), 5.00004, 3.00004, 4.00005, 4.00002 | ✅ |
>
> **Power and arrival times:**
>
> | Temp | Pavg | E_comp | arr_x | arr_y | arr_z |
> |---|---|---|---|---|---|
> | −40 °C | 1.00882 mW | 50.441 pJ | 1.00208 ns | 482.943 ps | 651.464 ps |
> | 27 °C (Step 5) | 1.09525 mW | 54.762 pJ | 1.13023 ns | 536.723 ps | 721.048 ps |
> | 125 °C | 1.07533 mW | 53.766 pJ | 1.34195 ns | 616.702 ps | 828.734 ps |
>
> **Change relative to 27 °C:**
>
> | Quantity | at −40 °C | at 125 °C | Expected (theory) |
> |---|---|---|---|
> | arr_x (critical path) | −11.3 % | **+18.7 %** | about +20–30 % from 27 → 125 °C |
> | arr_y | −10.0 % | +14.9 % | same trend |
> | arr_z | −9.6 % | +14.9 % | same trend |
> | Pavg / E_comp | −7.9 % | −1.8 % | dynamic CV² power is roughly temperature-independent |
>
> - The circuit is functionally correct at all three temperatures at 100 MHz.
> - **Delay rises with temperature**: lower carrier mobility at high temperature makes the transistors weaker. The +18.7 % on the critical path is just below the expected 20–30 % range.
> - The x path is the longest at every temperature.
> - **Power changes only a little** with temperature, and not in one direction: it is highest at 27 °C. The CV²·f switching energy does not depend on temperature, so the small differences most likely come from the short-circuit and glitch energy, which depend on how fast the edges switch. This is an interpretation, not separately measured.
> - Leakage vs temperature and f_max vs temperature follow in Step 12.

**📷 Evidence: ADE L window at −40 °C (°C box = −40.0), VDD = 1.8 V, Tclk = 10 ns (screenshot, 2026-11-20)**
![step11_outputs_m40C_10n.png](step11_outputs_m40C_10n.png)

**📷 Evidence: ADE L window at 125 °C (°C box = 125.0), VDD = 1.8 V, Tclk = 10 ns**
![step11_outputs_125C_10n.png](step11_outputs_125C_10n.png)

### Step 12: Leakage and f_max vs temperature
1. Load `cordic_leak` → run at −40, 27, 125 °C → record `Pleak`.
2. Load `cordic_pvt` → temperature `-40` → Step 7 Tclk sweep → f_max. Repeat at `125`.
3. Set the temperature back to `27`.
4. Leakage plot: right-click the Y axis → **Log**.

🔬 = measured (practical observation 2026-11-20). f_max values confirmed from the CSV exports.

| Temp (°C) | f_max (MHz) | P_avg (mW) | P_leak (nW) | max arr (ps) |
|---|---|---|---|---|
| −40 | 690 🔬 | 1.009 🔬 | ⚠ 294 µW (suspect) | 1002 🔬 |
| 27 | 625 🔬 | 1.095 🔬 | 8.46 🔬 | 1130 🔬 |
| 125 | 526 🔬 | 1.075 🔬 | 1116 🔬 | 1342 🔬 |

**Expect:** delay +20–30 % from 27 → 125 °C; leakage 10–100× higher.

> [!success] 🔬 Measured results: practical observation (simulation run 2026-11-20)
> **Conditions:** gpdk180 `NN`, VDD = 1.8 V, θ = `0100`. Temperature set in the ADE L °C box; the status bar in the leakage screenshots shows `T=-40.0 C` / `T=125.0 C` and `State: cordic_leak`.
>
> **Leakage (state `cordic_leak`, dc + DC operating point)**
>
> | Temp | Pleak | vs 27 °C (8.464 nW, Step 6) | Status |
> |---|---|---|---|
> | −40 °C | **294.123 µW** | ≈ 35 000× higher | ⚠ **suspect, not accepted** |
> | 27 °C | 8.464 nW | — | ✅ (Step 6) |
> | 125 °C | **1.11627 µW** (1116 nW) | ≈ 132× higher | ✅ plausible |
>
> - **125 °C:** leakage rises about 132× from 27 °C. That is slightly above the 10–100× rule of thumb but in the expected direction: subthreshold leakage grows roughly exponentially with temperature. At 125 °C it is about 0.1 % of Pavg (1.12 µW / 1.075 mW).
> - ⚠ **−40 °C looks wrong.** Leakage should *fall* when cold, to well below 8 nW, but the run reports 294 µW (about 29 % of Pavg). A likely cause is that the DC operating point at −40 °C settled with a floating dynamic TSPC node at a mid-level voltage, so one gate draws short-circuit (crowbar) current. That would be a DC-solution artifact, not real leakage. **To check:** rerun the −40 °C DC point, then **Results → Print → DC Node Voltages** and look for internal nodes near 0.9 V (VDD/2). Until this is resolved, the −40 °C leakage value is not used.
>
> **f_max (state `cordic_pvt`, refine sweeps only, values from the CSV exports)**
>
> | Temp | Sweep | Fails at | Passes from | Tclk,min | f_max |
> |---|---|---|---|---|---|
> | −40 °C | 1.3n → 1.7n, step 0.05n | 1.30 – 1.40n (x3/x4/x5 ≈ 15, y4 ≈ 2.00, y5 ≈ 1.00) | 1.45n | **1.45 ns** | **690 MHz** |
> | 27 °C | Step 7 | 1.55n | 1.60n | 1.60 ns | 625 MHz |
> | 125 °C | 1.8n → 2.3n, step 0.05n | 1.80 – 1.85n (x3/x4/x5 ≈ 15, y4 ≈ 2.00, y5 ≈ 3.00) | 1.90n | **1.90 ns** | **526 MHz** |
>
> - **125 °C:** Tclk,min **+18.8 %**, f_max **−15.8 %** vs 27 °C. This matches the **+18.7 %** increase in arr_x measured in Step 11.
> - **−40 °C:** Tclk,min **−9.4 %**, f_max **+10.3 %** vs 27 °C. arr_x was −11.3 % in Step 11, so this agrees within the 0.05 ns sweep resolution.
> - **Failure mode:** same as before at both temperatures. x3/x4/x5 jump to ≈ 15 and y4/y5 go wrong while y3 stays correct, so the **x datapath fails first**.
> - Cross-check: −40 °C / 1.8 V gives the same cut-off (1.45 ns) as 27 °C / 1.98 V. The arrival times were also similar in those two runs (arr_x 1.002 ns vs 1.018 ns).
>
> 📁 **Data note:** the f_max values were first read from the plots and have been confirmed against the exported CSV files (`step12_m40C_refine.csv`, `step12_125C_refine.csv`). The leakage values have no CSV; they agree with the Step 16 CSV (C_NN_3, C_NN_5).

**📷 Evidence: Pleak at −40 °C, `cordic_leak` state (screenshot, 2026-11-20). ⚠ Suspect value, see note above.**
![step12_Pleak_m40C.png](step12_Pleak_m40C.png)

**📷 Evidence: Pleak at 125 °C, `cordic_leak` state**
![step12_Pleak_125C.png](step12_Pleak_125C.png)

**📷 Evidence: refine sweep at −40 °C, Tclk 1.3n → 1.7n. The pass → fail step is between 1.40n and 1.45n.**
![step12_refine_m40C_1p3n-1p7n.png](step12_refine_m40C_1p3n-1p7n.png)

**📷 Evidence: refine sweep at 125 °C, Tclk 1.8n → 2.3n. The pass → fail step is between 1.85n and 1.90n.**
![step12_refine_125C_1p8n-2p3n.png](step12_refine_125C_1p8n-2p3n.png)

---

## Phase 4: Full 45-point PVT matrix (ADE XL)

### Step 13: Create the ADE XL view with two tests
1. Load `cordic_pvt` in ADE L (`Tclk = 10n`, NN, 27 °C).
2. Schematic → **Launch → ADE XL** → **Create New View** → name `adexl_pvt` → OK.
3. Data View → **Tests** → right-click the first test → **Rename** → `TRAN`. Check its outputs are in **Outputs Setup**.
   - If empty: open the test → **Session → Load State → `cordic_pvt`**.
4. Right-click **Tests → Add Test** → `VLSI_Project / CORDIC_TOP_test / schematic`.
5. In the test editor: **Session → Load State → `cordic_leak`** → close. Rename it `LEAK`.

### Step 14: Corners
**Corners → "Click to add corner"** → *Corners Setup* form.

1. **Add (+)** until there are 5 columns. Double-click the headers → `C_NN C_FF C_SS C_FS C_SF`.
2. **Temperature** row: `-40 27 125` in every column (space-separated).
3. **Add Variable** → `VDD` → `1.62 1.8 1.98` in every column.
4. **Model Files** row: in each column add `gpdk.scs` with the matching **Section**:

| Corner | Section | Temperature | VDD |
|---|---|---|---|
| C_NN | `NN` | `-40 27 125` | `1.62 1.8 1.98` |
| C_FF | `FF` | `-40 27 125` | `1.62 1.8 1.98` |
| C_SS | `SS` | `-40 27 125` | `1.62 1.8 1.98` |
| C_FS | `FS` | `-40 27 125` | `1.62 1.8 1.98` |
| C_SF | `SF` | `-40 27 125` | `1.62 1.8 1.98` |

5. Exactly **one** model row per corner. Delete any extra NN row.
6. **Tests** rows: TRAN and LEAK ticked for every corner.
7. **OK** → 9 sub-corners per corner, **45 total**.
8. In the run summary, **untick Nominal**.

### Step 15: Specs
**Outputs Setup** tab → **Spec** column (TRAN test):

| Output | Spec |
|---|---|
| `x1` | range `4.5` `5.5` |
| `y1` | range `-0.5` `0.5` |
| `x2` | range `4.5` `5.5` |
| `y2` | range `4.5` `5.5` |
| `x3` | range `6.5` `7.5` |
| `y3` | range `2.5` `3.5` |
| `x4` | range `6.5` `7.5` |
| `y4` | range `3.5` `4.5` |
| `x5` | range `6.5` `7.5` |
| `y5` | range `3.5` `4.5` |
| `Pavg`, `E_comp`, `arr_x`, `arr_y`, `arr_z` | `info` |
| `Pleak` (LEAK) | `info` |

### Step 16: Run 1, all 45 points at Tclk = 10 ns
1. Data View → **Global Variables** → add `Tclk` = `10n`.
2. **Run Mode** → **Single Run, Sweeps and Corners**.
3. **Options → Job Setup → Max Jobs** = `4`.
4. Green **Run Simulation** → 90 simulations (45 TRAN + 45 LEAK).
5. **Results → Detail**: everything green.
6. Right-click the table → **Export to CSV** → `pvt_10n.csv` (saved as `Evidence/PVT_results/step16_pvt_10n.csv`).

> [!success] 🔬 Measured results: practical observation (ADE XL run `Interactive.3`, 2026-11-20)
> **Conditions:** view `adexl_pvt`, tests TRAN + LEAK, **45 corners** (5 process × 3 VDD × 3 temperature), Nominal corner off, global `Tclk = 10n` (100 MHz), θ = `0100`. Corner index: `_0…_8` = (1.62 V: −40 / 27 / 125 °C), (1.80 V: …), (1.98 V: …).
>
> **Functional result: 45 / 45 pass.** Every x1…y5 cell is green. Min/Max over all corners: x1…x5 = 5 5 7 7 7 and y2…y5 = 5 3 4 4 exactly; y1 = 0.8 n…38 µ (≈ 0).
>
> **Full table** (values transcribed from the ADE XL Results screenshots below and checked against the CSV export; E_comp in pJ, arr_y and arr_z in ps)
>
> | Corner | Proc | VDD (V) | T (°C) | Func | Pavg | E_comp (pJ) | arr_x | arr_y (ps) | arr_z (ps) | Pleak |
> |---|---|---|---|---|---|---|---|---|---|---|
> | C_NN_0 | NN | 1.62 | −40 | ✅ | 792.3 µW | 39.61 | 1.149 ns | 546.9 | 739.1 | ⚠ 163.6 µW |
> | C_NN_1 | NN | 1.62 | 27 | ✅ | 861.2 µW | 43.06 | 1.303 ns | 606.5 | 815.7 | 7.057 nW |
> | C_NN_2 | NN | 1.62 | 125 | ✅ | 844.9 µW | 42.24 | 1.528 ns | 692.6 | 931 | 980.9 nW |
> | C_NN_3 | NN | 1.80 | −40 | ✅ | 1.009 mW | 50.44 | 1.002 ns | 482.9 | 651.5 | ⚠ 294.1 µW |
> | C_NN_4 | NN | 1.80 | 27 | ✅ | 1.095 mW | 54.76 | 1.130 ns | 536.7 | 721 | 8.464 nW |
> | C_NN_5 | NN | 1.80 | 125 | ✅ | 1.075 mW | 53.77 | 1.342 ns | 616.7 | 828.7 | 1.116 µW |
> | C_NN_6 | NN | 1.98 | −40 | ✅ | 1.258 mW | 62.91 | 904 ps | 438.2 | 591.2 | ⚠ 467.1 µW |
> | C_NN_7 | NN | 1.98 | 27 | ✅ | 1.365 mW | 68.24 | 1.017 ns | 487.6 | 655.1 | 10.04 nW |
> | C_NN_8 | NN | 1.98 | 125 | ✅ | 1.339 mW | 66.94 | 1.209 ns | 561.7 | 755.4 | 1.258 µW |
> | C_FF_0 | FF | 1.62 | −40 | ✅ | 861.7 µW | 43.09 | 893.3 ps | 431.7 | 580.4 | 3.287 nW |
> | C_FF_1 | FF | 1.62 | 27 | ✅ | 897.3 µW | 44.86 | 995.6 ps | 475.6 | 637.6 | 101.6 nW |
> | C_FF_2 | FF | 1.62 | 125 | ✅ | 938.3 µW | 46.91 | 1.168 ns | 541.2 | 725.6 | 4.079 µW |
> | C_FF_3 | FF | 1.80 | −40 | ✅ | 1.104 mW | 55.22 | 801.5 ps | 389 | 523.7 | 4.688 nW |
> | C_FF_4 | FF | 1.80 | 27 | ✅ | 1.150 mW | 57.5 | 892.6 ps | 429.4 | 576.3 | 121.4 nW |
> | C_FF_5 | FF | 1.80 | 125 | ✅ | 1.195 mW | 59.73 | 1.050 ns | 490.9 | 659.1 | 4.919 µW |
> | C_FF_6 | FF | 1.98 | −40 | ✅ | 1.386 mW | 69.28 | 737.4 ps | 358.7 | 484 | 8.842 nW |
> | C_FF_7 | FF | 1.98 | 27 | ✅ | 1.431 mW | 71.56 | 820.6 ps | 396.1 | 532.7 | 143.2 nW |
> | C_FF_8 | FF | 1.98 | 125 | ✅ | 1.489 mW | 74.44 | 964.5 ps | 453.8 | 610.4 | 5.989 µW |
> | C_SS_0 | SS | 1.62 | −40 | ✅ | 767.3 µW | 38.37 | 1.559 ns | 700.3 | 948.9 | ⚠ 67.88 µW |
> | C_SS_1 | SS | 1.62 | 27 | ✅ | 823.2 µW | 41.16 | 1.757 ns | 781.1 | 1054 | ⚠ 51.96 µW |
> | C_SS_2 | SS | 1.62 | 125 | ✅ | 795.6 µW | 39.78 | 2.012 ns | 896.1 | 1208 | 622.1 nW |
> | C_SS_3 | SS | 1.80 | −40 | ✅ | 968.6 µW | 48.43 | 1.294 ns | 603.6 | 815.8 | ⚠ 148.2 µW |
> | C_SS_4 | SS | 1.80 | 27 | ✅ | 1.043 mW | 52.17 | 1.487 ns | 676.4 | 910 | ⚠ 137.8 µW |
> | C_SS_5 | SS | 1.80 | 125 | ✅ | 1.010 mW | 50.51 | 1.743 ns | 781.2 | 1051 | 694.8 nW |
> | C_SS_6 | SS | 1.98 | −40 | ✅ | 1.201 mW | 60.06 | 1.127 ns | 537.8 | 725.4 | ⚠ 264.5 µW |
> | C_SS_7 | SS | 1.98 | 27 | ✅ | 1.299 mW | 64.93 | 1.295 ns | 603.2 | 810.3 | ⚠ 272.1 µW |
> | C_SS_8 | SS | 1.98 | 125 | ✅ | 1.257 mW | 62.86 | 1.547 ns | 699.3 | 939.8 | 768.4 nW |
> | C_FS_0 | FS | 1.62 | −40 | ✅ | 848.5 µW | 42.43 | 1.147 ns | 559.2 | 750.8 | 3.146 nW |
> | C_FS_1 | FS | 1.62 | 27 | ✅ | 881.1 µW | 44.06 | 1.270 ns | 614.5 | 820.8 | 94.81 nW |
> | C_FS_2 | FS | 1.62 | 125 | ✅ | 924.2 µW | 46.21 | 1.464 ns | 694.6 | 924.6 | 3.249 µW |
> | C_FS_3 | FS | 1.80 | −40 | ✅ | 1.080 mW | 53.99 | 1.004 ns | 491.3 | 658.6 | 4.162 nW |
> | C_FS_4 | FS | 1.80 | 27 | ✅ | 1.121 mW | 56.04 | 1.115 ns | 542.3 | 723.9 | 113.3 nW |
> | C_FS_5 | FS | 1.80 | 125 | ✅ | 1.174 mW | 58.71 | 1.291 ns | 617.8 | 822.7 | 3.793 µW |
> | C_FS_6 | FS | 1.98 | −40 | ✅ | 1.348 mW | 67.4 | 906.8 ps | 444.3 | 596.3 | 6.393 nW |
> | C_FS_7 | FS | 1.98 | 27 | ✅ | 1.397 mW | 69.86 | 1.008 ns | 491.5 | 656.8 | 133.7 nW |
> | C_FS_8 | FS | 1.98 | 125 | ✅ | 1.460 mW | 73.0 | 1.170 ns | 562.4 | 749.8 | 4.381 µW |
> | C_SF_0 | SF | 1.62 | −40 | ✅ | 753.6 µW | 37.68 | 1.220 ns | 548.8 | 743.3 | ⚠ 407.1 µW |
> | C_SF_1 | SF | 1.62 | 27 | ✅ | 768.4 µW | 38.42 | 1.367 ns | 613.2 | 830.9 | 7.782 nW |
> | C_SF_2 | SF | 1.62 | 125 | ✅ | 806.7 µW | 40.34 | 1.570 ns | 707.1 | 958.9 | 1.179 µW |
> | C_SF_3 | SF | 1.80 | −40 | ✅ | 958.3 µW | 47.91 | 1.046 ns | 482.6 | 652.8 | ⚠ 324.5 µW |
> | C_SF_4 | SF | 1.80 | 27 | ✅ | 980.4 µW | 49.02 | 1.193 ns | 540.9 | 731.4 | 9.305 nW |
> | C_SF_5 | SF | 1.80 | 125 | ✅ | 1.029 mW | 51.46 | 1.390 ns | 625.8 | 848.1 | 1.349 µW |
> | C_SF_6 | SF | 1.98 | −40 | ✅ | 1.201 mW | 60.05 | 926.5 ps | 437 | 590.9 | ⚠ 514.4 µW |
> | C_SF_7 | SF | 1.98 | 27 | ✅ | 1.228 mW | 61.39 | 1.065 ns | 489.5 | 661.7 | 10.99 nW |
> | C_SF_8 | SF | 1.98 | 125 | ✅ | 1.286 mW | 64.28 | 1.258 ns | 567.6 | 769.4 | 1.528 µW |
>
> **Extremes (match the Min/Max columns in ADE XL):**
>
> | Quantity | Min (corner) | Max (corner) |
> |---|---|---|
> | Pavg | 753.6 µW (SF / 1.62 V / −40 °C) | **1.489 mW (FF / 1.98 V / 125 °C)** |
> | E_comp | 37.68 pJ (SF / 1.62 V / −40 °C) | 74.44 pJ (FF / 1.98 V / 125 °C) |
> | arr_x (critical path) | 737.4 ps (FF / 1.98 V / −40 °C) | **2.012 ns (SS / 1.62 V / 125 °C)** |
> | arr_y | 358.7 ps (FF / 1.98 V / −40 °C) | 896.1 ps (SS / 1.62 V / 125 °C) |
> | arr_z | 484 ps (FF / 1.98 V / −40 °C) | 1.208 ns (SS / 1.62 V / 125 °C) |
> | Pleak (valid values only) | 3.146 nW (FS / 1.62 V / −40 °C) | **5.989 µW (FF / 1.98 V / 125 °C)** |
>
> - **Worst cases are where theory predicts:** slowest = **SS / 1.62 V / 125 °C** (arr_x 2.012 ns, 2.7× the fastest corner); highest power and leakage = **FF / 1.98 V / 125 °C**.
> - **Process corners really switch models:** at 1.8 V / 27 °C, arr_x = 892.6 ps (FF), 1.115 ns (FS), 1.130 ns (NN), 1.193 ns (SF), 1.487 ns (SS).
> - **Consistent with the ADE L runs:** C_NN_1, C_NN_4, C_NN_7 match Step 8 (861.2 µW, 1.095 mW, 1.365 mW); C_NN_3 and C_NN_5 match Step 11; C_NN_4 Pleak = 8.464 nW matches Step 6.
> - The x path is the longest path at every one of the 45 points.
>
> ⚠ **Suspect leakage values (marked ⚠ in the table, not used in conclusions):** 12 values above 10 µW: NN at −40 °C (all 3 VDD), SS at −40 °C and 27 °C (all 3 VDD each), SF at −40 °C (all 3 VDD). Up to 514 µW, i.e. up to ≈ 43 % of Pavg, which cannot be leakage. They are far larger than the 125 °C values of the same corners (0.6–1.5 µW), although leakage must rise with temperature. FF and FS give normal nW values at −40 °C. **Likely cause:** in these corners the DC operating point settles with a floating dynamic (TSPC) node at an intermediate voltage, so a gate conducts from VDD to ground (crowbar current). The affected corners all have nominal-or-slow NMOS (NN, SS, SF); FF and FS (fast NMOS) are unaffected. This is an interpretation; to be checked with Results → Print → DC Node Voltages.
>
> 📁 **Data note:** values above were transcribed from screenshots and have been checked against the ADE XL CSV export (`step16_pvt_10n.csv`): all 45 corners match.

**📷 Evidence: ADE XL Results (Detail), Tclk = 10 ns, corners C_NN_0 … C_FF_4 (screenshot, 2026-11-20)**
![step16_results_10n_part1_NN_FF.png](step16_results_10n_part1_NN_FF.png)

**📷 Evidence: ADE XL Results, corners C_FF_4 … C_FS_5**
![step16_results_10n_part2_FF_SS_FS.png](step16_results_10n_part2_FF_SS_FS.png)

**📷 Evidence: ADE XL Results, corners C_SS_6 … C_SF_8**
![step16_results_10n_part3_FS_SF.png](step16_results_10n_part3_FS_SF.png)

### Step 17: Run 2, f_max at every PVT point
1. **Untick the LEAK test.**
2. Global variable `Tclk` = a list around Tclk,min(NN) from Step 7, e.g.
   ```
   1.2n 1.4n 1.5n 1.6n 1.7n 1.8n 2n 2.25n 2.5n 3n 3.5n 4n 5n 6n 8n 10n
   ```
   (List chosen from the measured Tclk,min(NN) = 1.60 ns in Step 7. FF may go below 1.6n; SS / 1.62 V / 125 °C probably needs 2.5–3.5n.)
3. **Run** (45 × 16 = 720 short simulations). Red cells at small Tclk are expected.
4. Export → `pvt_fmax.csv`.
5. Per PVT point: **f_max = 1 / smallest Tclk where all x/y specs pass**.
6. If SS fails even at 10n, add `12n 15n 20n` and rerun.


> [!success] 🔬 Measured results: practical observation (ADE XL, CSV `Evidence/PVT_results/step17_pvt_fmax.csv`, 2026-11-20)
> **Conditions:** view `adexl_pvt`, test TRAN only (LEAK off), 45 corners, global `Tclk` swept **1.1n → 2.8n in 0.1n steps** (18 values) = 810 simulations. θ = `0100`. A point passes when all of x1…y5 are inside their ±0.5 ranges.
> **Method:** the CSV was parsed point by point. For every corner, Tclk,min = the smallest Tclk at which the corner passes **and** keeps passing for every larger Tclk. f_max = 1 / Tclk,min.
>
> **CSV check:** 18 Tclk points × 45 corners, all present, no missing values. Every corner shows one clean fail → pass step (no pass–fail–pass flicker).
>
> **Tclk,min / f_max (MHz) per PVT point** (resolution 0.1 ns: the true limit lies up to 0.1 ns below each value)
>
> | Proc | VDD (V) | −40 °C | 27 °C | 125 °C |
> |---|---|---|---|---|
> | NN | 1.62 | 1.7 ns / 588 | 1.9 ns / 526 | 2.2 ns / 455 |
> | NN | 1.80 | 1.5 ns / 667 | 1.6 ns / 625 | 1.9 ns / 526 |
> | NN | 1.98 | 1.3 ns / 769 | 1.5 ns / 667 | 1.7 ns / 588 |
> | FF | 1.62 | 1.3 ns / 769 | 1.5 ns / 667 | 1.7 ns / 588 |
> | FF | 1.80 | 1.2 ns / 833 | 1.3 ns / 769 | 1.5 ns / 667 |
> | FF | 1.98 | ≤ 1.1 ns / ≥ 909 | 1.2 ns / 833 | 1.4 ns / 714 |
> | SS | 1.62 | 2.2 ns / 455 | 2.5 ns / 400 | 2.8 ns / 357 |
> | SS | 1.80 | 1.9 ns / 526 | 2.1 ns / 476 | 2.5 ns / 400 |
> | SS | 1.98 | 1.7 ns / 588 | 1.9 ns / 526 | 2.2 ns / 455 |
> | FS | 1.62 | 1.7 ns / 588 | 1.9 ns / 526 | 2.1 ns / 476 |
> | FS | 1.80 | 1.5 ns / 667 | 1.6 ns / 625 | 1.9 ns / 526 |
> | FS | 1.98 | 1.4 ns / 714 | 1.5 ns / 667 | 1.7 ns / 588 |
> | SF | 1.62 | 1.7 ns / 588 | 1.9 ns / 526 | 2.2 ns / 455 |
> | SF | 1.80 | 1.5 ns / 667 | 1.7 ns / 588 | 2.0 ns / 500 |
> | SF | 1.98 | 1.4 ns / 714 | 1.5 ns / 667 | 1.8 ns / 556 |
>
> **Cross-check with the ADE L sweeps (0.05 ns resolution):**
>
> | Point | ADE L (Steps 7, 10, 12) | ADE XL (this run) | Agree? |
> |---|---|---|---|
> | NN / 1.80 V / 27 °C | 1.60 ns | 1.6 ns | ✅ |
> | NN / 1.62 V / 27 °C | 1.85 ns | 1.9 ns (fails 1.8) | ✅ |
> | NN / 1.98 V / 27 °C | 1.45 ns | 1.5 ns (fails 1.4) | ✅ |
> | NN / 1.80 V / −40 °C | 1.45 ns | 1.5 ns (fails 1.4) | ✅ |
> | NN / 1.80 V / 125 °C | 1.90 ns | 1.9 ns | ✅ |
>
> **Worst and best cases:**
> - **Slowest: SS / 1.62 V / 125 °C → Tclk,min = 2.8 ns, f_max ≈ 357 MHz.** It fails at 2.7 ns and passes only at the last sweep point (2.8 ns). It passed at 10 ns in Step 16, so it is correct for all larger Tclk. This is the point that sets the signoff clock.
> - Next slowest: SS / 1.62 V / 27 °C and SS / 1.80 V / 125 °C, both 2.5 ns (400 MHz).
> - **Fastest: FF / 1.98 V / −40 °C** passes at every point, including 1.1 ns, so its true limit is **below 1.1 ns (f_max > 909 MHz)**. This is an edge-of-sweep value, but it does not affect signoff.
> - Spread: f_max ranges from ≈ 357 MHz to > 909 MHz, a factor of about 2.5 across PVT.
> - **Trends:** at every VDD and temperature, FF is fastest and SS is slowest. FS, NN and SF lie in between and within about 0.1–0.2 ns of each other (FS ≤ NN ≤ SF). Higher VDD is faster, and higher temperature is slower, at every process corner.
>
> 📁 **Data note:** values are computed from the exported CSV, so they are exact at the 0.1 ns sweep resolution. A finer sweep around SS / 1.62 V / 125 °C (e.g. 2.6n → 2.9n, step 0.02n) would refine the signoff-limiting value.

### Step 18: Fill in the matrix
f_max (Step 17) and P_avg (Step 16) for all 45 points:

🔬 P = Pavg in **mW** at 100 MHz, measured in Step 16 (practical observation 2026-11-20). f_max (MHz) from Step 17 (CSV, 0.1 ns resolution).

| Process | VDD | −40 °C f_max / P | 27 °C f_max / P | 125 °C f_max / P |
|---|---|---|---|---|
| NN | 1.62 | 588 / 0.792 | 526 / 0.861 | 455 / 0.845 |
| NN | 1.80 | 667 / 1.009 | 625 / 1.095 | 526 / 1.075 |
| NN | 1.98 | 769 / 1.258 | 667 / 1.365 | 588 / 1.339 |
| FF | 1.62 | 769 / 0.862 | 667 / 0.897 | 588 / 0.938 |
| FF | 1.80 | 833 / 1.104 | 769 / 1.150 | 667 / 1.195 |
| FF | 1.98 | ≥ 909 / 1.386 | 833 / 1.431 | 714 / 1.489 |
| SS | 1.62 | 455 / 0.767 | 400 / 0.823 | 357 / 0.796 |
| SS | 1.80 | 526 / 0.969 | 476 / 1.043 | 400 / 1.010 |
| SS | 1.98 | 588 / 1.201 | 526 / 1.299 | 455 / 1.257 |
| FS | 1.62 | 588 / 0.849 | 526 / 0.881 | 476 / 0.924 |
| FS | 1.80 | 667 / 1.080 | 625 / 1.121 | 526 / 1.174 |
| FS | 1.98 | 714 / 1.348 | 667 / 1.397 | 588 / 1.460 |
| SF | 1.62 | 588 / 0.754 | 526 / 0.768 | 455 / 0.807 |
| SF | 1.80 | 667 / 0.958 | 588 / 0.980 | 500 / 1.029 |
| SF | 1.98 | 714 / 1.201 | 667 / 1.228 | 556 / 1.286 |

---

## Phase 5: Worst cases

### Step 19: Read the extremes

| Worst case | Expected point | Record |
|---|---|---|
| Slowest | SS / 1.62 V / 125 °C | f_max |
| Highest power and leakage | FF / 1.98 V / 125 °C | P_avg, P_leak |
| Ratio-sensitive | FS and SF at 1.62 V | pass/fail at 10 ns |

- If the slowest point is somewhere else, report the one you actually found.
- If FS/SF fails: set that corner in ADE L (Section, VDD, temperature), rerun at `Tclk = 20n`. If it passes, pulse width was the limit, not logic. Record both.

> [!success] 🔬 Result: practical observation (from Steps 16–17, 2026-11-20)
>
> | Worst case | Found at | Value |
> |---|---|---|
> | Slowest | **SS / 1.62 V / 125 °C** (as expected) | Tclk,min 2.8 ns → f_max ≈ 357 MHz; arr_x 2.012 ns |
> | Highest power and leakage | **FF / 1.98 V / 125 °C** (as expected) | Pavg 1.489 mW @ 100 MHz; Pleak 5.989 µW (highest valid value) |
> | Ratio-sensitive | FS and SF at 1.62 V | ✅ all 6 points pass at 10 ns, so the 20 ns rerun was not needed |

### Step 20: f_min at the leakage worst case
1. ADE L, load `cordic_pvt`. Section `FF`, `VDD = 1.98`, temperature `125`.
2. **Parametric Analysis:** `Tclk`, From `100n`, To `10m`, **Step Mode = Decade**, 3 steps per decade → Run (slow).
3. **f_min** = slowest Tclk at which x1…x5 and y1…y5 are all still correct.
4. Reset to NN, 1.8 V, 27 °C.

> [!success] 🔬 Measured results: practical observation (ADE L, 2026-11-20)
> **Conditions:** state `cordic_pvt` with **Section `FF`, VDD = 1.98 V, 125 °C** (leakage worst case), θ = `0100`, stop time `6*Tclk`. Wide-sweep values read from the plotted curves (approximate, no markers); refine-sweep values from the CSV export.
>
> **Wide sweep:** `Tclk` 10n → 10m, Decade, 3 steps/decade (19 points), X axis switched to log. Runtime > 2 h, almost all spent on the ms-range points (6 × 10 ms = 60 ms simulated).
>
> | Tclk | Outputs | Result |
> |---|---|---|
> | 10 ns … 1 µs | x = 5 5 7 7 7, y = 0 5 3 4 4 | ✅ |
> | 2.15 µs | x3 ≈ 1.5, y2 ≈ 0.5, y3 ≈ 12, y4 ≈ 0, y5 ≈ 0 | ❌ first fail |
> | 4.64 µs | more bits wrong | ❌ |
> | ≥ 10 µs | all codes ≈ 0 (every stored bit has leaked to 0) | ❌ |
>
> **Refine sweep:** `Tclk` 1.0u → 2.2u, Linear, step 0.2u (7 points)
>
> | Tclk | x3 / x4 / x5 | y2 | y3 | y4 | y5 | Result |
> |---|---|---|---|---|---|---|
> | 1.0 µs | 7 / 7 / 7 | 5 | 3 | 4 | 4 | ✅ |
> | **1.2 µs** | 7 / 7 / 7 | 5 | 3 | 4 | 4 | ✅ **last pass** |
> | 1.4 µs | 7 / 7 / 6.560 | **3.406** | 2.813 | 4 | 4 | ❌ **first fail** (y2 out of range) |
> | 1.6 µs | 0.482 / 12.000 / ≈ 0 | 1.358 | 0.842 | 4 | 8.000 | ❌ |
> | 1.8 – 2.2 µs | codes wrong or ≈ 0 | 1.03–1.17 | 12.000 | ≈ 0 → 8 | 0.06–0.27 | ❌ |
>
> **Result:** at FF / 1.98 V / 125 °C the last passing period is **1.2 µs → f_min ≈ 833 kHz** (resolution 0.2 µs; the true limit lies between 1.2 and 1.4 µs, i.e. f_min between ≈ 714 kHz and 833 kHz).
> - **Mechanism:** the TSPC flip-flops are dynamic. Their stored value is charge on internal nodes, which leaks away during a long clock phase. Above about 1.2 µs per cycle (≈ 0.6 µs per clock phase) enough charge is lost that bits flip. Above about 10 µs every stored bit has decayed to 0.
> - **First output to fail:** y2 drops first (3.406 at 1.4 µs), while x5 and y3 are only beginning to drift. So at long clock periods the failure starts in the y datapath, unlike the fast-clock limit where the x datapath fails first.
> - **Margin:** f_min (≈ 0.83 MHz) is about **340× below** the planned signoff clock (≈ 286 MHz), so the operating window is safe.
> - **Design consequence:** the CORDIC cannot be clocked very slowly, and its clock cannot be stopped or gated, without losing data. This is a known limitation of dynamic (TSPC) flip-flops; a static flip-flop would remove it at the cost of area and power.
>
> 📁 **Data note:** the refine-sweep values have been checked against the exported CSV file `step20_fmin_FF_1p98_125C_refine.csv` (1.0 → 2.2 µs). The wide sweep (10 ns → 10 ms) was not exported to CSV, so its values remain readings from the plot.

**📷 Evidence: wide sweep 10 ns → 10 ms (log X axis), FF / 1.98 V / 125 °C (screenshot, 2026-11-20)**
![step20_fmin_wide_FF_1p98V_125C_log.png](step20_fmin_wide_FF_1p98V_125C_log.png)

**📷 Evidence: refine sweep 1.0 → 2.2 µs (step 0.2 µs). All codes are correct at 1.0 and 1.2 µs and break from 1.4 µs.**
![step20_fmin_refine_FF_1p98V_125C_1u-2p2u.png](step20_fmin_refine_FF_1p98V_125C_1u-2p2u.png)

---

## Phase 6: Signoff clock

### Step 21: Choose it
1. **f_slowest** = lowest f_max of all 45 points.
2. **f_signoff ≈ 0.85 × f_slowest**, rounded **down** to a round period (e.g. 5 ns → 200 MHz).
3. Check **f_signoff > f_min** (Step 20).

> [!success] 🔬 Signoff choice: worked out from the measured results (2026-11-20)
>
> | Quantity | Value | Source |
> |---|---|---|
> | Slowest PVT point | **SS / 1.62 V / 125 °C** | Step 17 (CSV) |
> | Tclk,min at that point | 2.8 ns (fails at 2.7 ns) | Step 17 (CSV, 0.1 ns resolution) |
> | f_slowest | 1 / 2.8 ns ≈ **357 MHz** | |
> | Margin | 15 % | design rule in this note |
> | Highest allowed signoff f | 0.85 × 357 ≈ **304 MHz** → Tclk ≥ 3.29 ns | |
> | **Chosen signoff clock** | **Tclk = 3.5 ns → f ≈ 286 MHz** | rounded to a round period |
> | Actual margin | f: 286 / 357 = 80 % of f_slowest (**20 % margin**); period: 3.5 / 2.8 = 1.25 (**+0.7 ns slack**) | |
> | f_min (worst, FF / 1.98 V / 125 °C) | ≈ 0.83 MHz | Step 20 |
> | Check f_signoff > f_min | 286 MHz ≫ 0.83 MHz ✅ (about 340×) | |
>
> - 3.5 ns was chosen rather than 3.3 ns (303 MHz), which would only just meet the 15 % rule. The rounder period gives extra margin for the 0.1 ns uncertainty in the Step 17 sweep.
> - The nominal corner (NN / 1.8 V / 27 °C) has Tclk,min = 1.6 ns, so at 3.5 ns typical parts have more than 2× timing slack. The signoff clock is set entirely by the SS / low-VDD / hot corner.
> - **Operating window across all 45 PVT points:** about 0.83 MHz ≤ f ≤ 357 MHz; recommended clock **286 MHz**. Confirmed in Step 22.

### Step 22: Verify in ADE XL
1. Global `Tclk` = the signoff value only. Re-tick LEAK.
2. Run → **45/45 pass** → export `pvt_signoff.csv`.
3. **Negative angle:** add global variables `th3 = 1`, `th2 = 1`, `th1 = 0`, `th0 = 0` (θ = 1100) and change the specs:

| Output | Expected | Spec |
|---|---|---|
| `x1`, `y1` | 5, 0 | `4.5 5.5`, `-0.5 0.5` |
| `x2`, `y2` | 5, 11 | `4.5 5.5`, `10.5 11.5` |
| `x3`, `y3` | 8, 13 | `7.5 8.5`, `12.5 13.5` |
| `x4`, `y4` | 7, 15 | `6.5 7.5`, `14.5 15.5` |
| `x5`, `y5` | 8, 15 | `7.5 8.5`, `14.5 15.5` |

4. Run all 45 → all pass.
5. Delete the `th` global variables and restore the θ = 0100 specs.

> [!success] 🔬 Run A result: practical observation (ADE XL run `Interactive.6`, 2026-11-20)
> **Conditions:** view `adexl_pvt`, tests TRAN + LEAK, 45 corners, global **`Tclk = 3.5n` (≈ 286 MHz, the signoff clock)**, θ = `0100` (th3 th2 th1 th0 = 0 1 0 0), specs unchanged from Step 15.
>
> **Functional result: 45 / 45 pass ✅.** Every x1…y5 cell is green. Min / Max over all 45 corners:
>
> | Output | Min | Max | Expected |
> |---|---|---|---|
> | x1 | 5 | 5 | 5 |
> | x2 | 4.999 | 5 | 5 |
> | x3 | 6.999 | 7 | 7 |
> | x4 | 7 | 7 | 7 |
> | x5 | 7 | 7.001 | 7 |
> | y1 | 0.82 n | 104 µ | 0 |
> | y2 | 4.998 | 5 | 5 |
> | y3 | 3 | 3 | 3 |
> | y4 | 4 | 4 | 4 |
> | y5 | 3.997 | 4 | 4 |
>
> All codes are within 0.003 of the ideal integers, **even at the slowest corner** (SS / 1.62 V / 125 °C: x3 = 6.999, y2 = 4.998, y5 = 3.997). So every output has fully settled before it is sampled; there is no marginal pass.
>
> **Timing:** arr_x max = 2.015 ns (SS / 1.62 V / 125 °C), i.e. 1.49 ns of the 3.5 ns cycle left as slack on the critical path. Arrival times are the same as in Step 16 (they do not depend on Tclk).
>
> **Power at the signoff clock (Pavg in mW at 286 MHz):**
>
> | Proc | VDD (V) | −40 °C | 27 °C | 125 °C |
> |---|---|---|---|---|
> | NN | 1.62 | 2.262 | 2.457 | 2.422 |
> | NN | 1.80 | 2.877 | 3.124 | 3.083 |
> | NN | 1.98 | 3.593 | 3.897 | 3.833 |
> | FF | 1.62 | 2.461 | 2.561 | 2.681 |
> | FF | 1.80 | 3.153 | 3.284 | 3.410 |
> | FF | 1.98 | 3.958 | 4.089 | 4.247 |
> | SS | 1.62 | 2.193 | 2.364 | 2.304 |
> | SS | 1.80 | 2.763 | 2.985 | 2.906 |
> | SS | 1.98 | 3.426 | 3.712 | 3.605 |
> | FS | 1.62 | 2.424 | 2.516 | 2.638 |
> | FS | 1.80 | 3.083 | 3.200 | 3.349 |
> | FS | 1.98 | 3.850 | 3.986 | 4.165 |
> | SF | 1.62 | 2.152 | 2.194 | 2.302 |
> | SF | 1.80 | 2.735 | 2.798 | 2.938 |
> | SF | 1.98 | 3.429 | 3.503 | 3.666 |
>
> - Range: **2.152 mW** (SF / 1.62 V / −40 °C) to **4.247 mW** (FF / 1.98 V / 125 °C). Nominal (NN / 1.8 V / 27 °C): **3.124 mW**.
> - **E_comp is unchanged** from Step 16 (e.g. nominal 54.67 pJ at 3.5 ns vs 54.76 pJ at 10 ns), so the energy per sin/cos result does not depend on the clock. Pavg scales with frequency: 3.124 / 1.095 = 2.85 ≈ 10 ns / 3.5 ns = 2.86 ✅.
> - Pleak is identical to Step 16 (the DC run does not depend on Tclk), including the same 12 ⚠ suspect values at NN/SS/SF cold corners.
>
> 📁 **Data note:** values transcribed from the screenshots below and checked against the CSV export `step22_signoff_3p5n.csv`: all values match.

> [!note] Run B (θ = 1100 at 3.5 ns): not performed
> The negative-angle signoff check was skipped by choice at the end of this session (2026-11-20). θ = 1100 was verified functionally at nominal conditions in Task 1, but not across PVT at the signoff clock. If needed later: set `th3 = 1`, change the specs as in the table above, untick LEAK, run, and export `step22_signoff_3p5n_theta1100.csv`.

**📷 Evidence: ADE XL Results, Tclk = 3.5 ns, θ = 0100, corners C_NN_0 … C_FF_4 (screenshot, 2026-11-20)**
![step22_signoff_3p5n_part1_NN_FF.png](step22_signoff_3p5n_part1_NN_FF.png)

**📷 Evidence: ADE XL Results, Tclk = 3.5 ns, corners C_FF_4 … C_FS_5**
![step22_signoff_3p5n_part2_FF_SS_FS.png](step22_signoff_3p5n_part2_FF_SS_FS.png)

**📷 Evidence: ADE XL Results, Tclk = 3.5 ns, corners C_SS_6 … C_SF_8**
![step22_signoff_3p5n_part3_FS_SF.png](step22_signoff_3p5n_part3_FS_SF.png)

| Item | Value |
|---|---|
| f_slowest (PVT point) | ≈ 357 MHz (Tclk,min 2.8 ns) at SS / 1.62 V / 125 °C 🔬 |
| Margin used | 15 % |
| **Signoff f / Tclk** | **≈ 286 MHz / 3.5 ns** (20 % actual margin) |
| f_min (FF / 1.98 V / 125 °C) | ≈ 833 kHz (Tclk 1.2 µs) 🔬 |
| 45/45 pass, θ = 0100 | ✅ **45 / 45 pass** at 3.5 ns 🔬 (Pavg 2.15–4.25 mW) |
| 45/45 pass, θ = 1100 | not performed (optional; see Run B note) |


---

## ✅ Task 5 summary: CORDIC_TOP PVT results (practical observations, 2026-11-19/20)

| Result | Value | Where |
|---|---|---|
| Nominal (NN / 1.8 V / 27 °C) f_max | **625 MHz** (Tclk,min 1.60 ns) | Step 7 |
| Nominal Pavg / E_comp @ 100 MHz | 1.095 mW / 54.76 pJ per result | Step 5 |
| Nominal leakage | 8.46 nW | Step 6 |
| VDD ±10 % effect (NN, 27 °C) | f_max 541 → 625 → 690 MHz; Pavg −21 % / +25 % | Steps 8–10 |
| Temperature effect (NN, 1.8 V) | f_max 690 (−40 °C) → 625 → 526 MHz (125 °C); leakage ×132 at 125 °C | Steps 11–12 |
| Functional at 100 MHz, all 45 PVT points | ✅ 45 / 45 | Step 16 |
| **Slowest PVT point** | SS / 1.62 V / 125 °C → **f_max ≈ 357 MHz** | Step 17 |
| Fastest PVT point | FF / 1.98 V / −40 °C → f_max > 909 MHz | Step 17 |
| Highest power / leakage | FF / 1.98 V / 125 °C: 1.489 mW @ 100 MHz, 5.99 µW leakage | Step 16 |
| **f_min (dynamic TSPC limit)** | FF / 1.98 V / 125 °C → **≈ 0.83 MHz** (fails at 1.4 µs) | Step 20 |
| **Signoff clock** | **Tclk = 3.5 ns ≈ 286 MHz** (20 % margin to f_slowest) | Step 21 |
| Signoff verification, θ = 0100 | ✅ **45 / 45 pass** at 3.5 ns; Pavg 2.15–4.25 mW | Step 22 |
| Signoff verification, θ = 1100 | not performed | Step 22 |

**Open items:**
- ⚠ 12 suspect leakage values (NN/SF at −40 °C, SS at −40 °C and 27 °C): probably a DC operating-point artifact; check with DC node voltages.
- 📁 ✅ Screenshot/curve-read values re-checked against the CSV exports (see the table at the top of this note). Still without CSV: Step 10 A2 coarse sweep, Step 20 wide sweep.
- Optional: θ = 1100 signoff run; finer sweep of the SS / 1.62 V / 125 °C limit (2.6 → 2.9 ns); ADDSUB4 / REG4 block-level sweeps.
---

## Plots for the report
- P_avg vs VDD (Step 8)
- arrival time and f_max vs VDD (Steps 8, 10)
- P_leak vs VDD (Step 9)
- f_max and arrival time vs temperature (Steps 11, 12)
- P_leak vs temperature, log scale (Step 12)
- 45-point matrix (Step 18)

**Report notes:** Task 1 used model section `stat` (nominal values); Task 5 uses `NN`. Outputs `cos/sin` are unloaded (no CL caps).

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| "String does not represent a numeric value" | Variable in an ADE form field: wrap it in `VAR("…")` |
| "Infinite series specified for linear step range" | From > To with a positive step: put the smaller value in **From** |
| x/y Value blank after a parametric run | Old `if()` expressions: replace with the arithmetic ones (Step 4.2) |
| Plot didn't change after unticking outputs | You must rerun; check the title-bar time is new |
| eval err on x/y | `cos`/`sin` spelling or case |
| eval err on Pavg / E_comp | V1 + terminal current not saved |
| eval err on `/I0/...` | Internal nets not saved (**Save All → allpub**) or wrong instance/net names |
| "section not found" | Case mismatch: use exactly what the Section drop-down shows |
| Netlist error about duplicate models | Two model rows active in a corner: keep one |
| Everything fails at small Tclk, even at FF | V6/V7 times are fixed instead of following Tclk (Step 1) |
| x/y correct even at very small Tclk | Stop time isn't `6*VAR("Tclk")` |
| Temperature seems ignored in ADE XL | The corner value overrides ADE L's |
| Simulations run one at a time | Max Jobs is still 1 |
