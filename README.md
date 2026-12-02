# 4-bit CORDIC Processor | 180 nm CMOS

A transistor-level, multiplier-free CORDIC (Coordinate Rotation Digital Computer) processor designed in **Cadence Virtuoso using the gpdk180 CMOS technology**. The processor implements an iterative rotation-mode architecture to approximate sine and cosine using fixed-point shift, addition, and subtraction operations.

The project includes transistor-level schematic design, functional verification against a bit-accurate model, critical-path and power characterization, process-corner analysis, PVT sweeps, and Monte Carlo analysis.

> All performance figures are schematic-level simulation results, not fabricated-silicon measurements or post-layout signoff results.

## Performance Highlights

| Parameter | Result |
| :--- | :--- |
| Technology | 180 nm CMOS (gpdk180) |
| Nominal supply | 1.8 V |
| Architecture | Iterative, non-pipelined |
| Datapath | 4-bit signed Q1.3 |
| Iterations / latency | 4 iterations / 5 clock cycles including LOAD |
| Transistor count | 1,386 |
| Total transistor gate area | 378 µm² (ΣWL) |
| Nominal maximum clock (loaded testbench) | ≈556 MHz |
| Worst tested PVT maximum clock | ≈357 MHz |
| Selected PVT-derated clock | ≈286 MHz (3.5 ns period) |
| Energy per sin/cos pair | 54.2 pJ (nominal, θ = 0.5 rad) |
| Functional verification | 8/8 tested angles match the bit-accurate model |
| PVT verification | 45/45 tested conditions pass at 286 MHz |
| Monte Carlo verification | 300/300 samples pass at 286 MHz |

## Architecture

![CORDIC architecture](Presentation/CORDIC%20Schematic/images/CORDIC_schem_top.svg)

The design reuses a single datapath over four micro-rotations instead of instantiating a separate arithmetic stage for each iteration.

| Building block | Instances | Function |
| :--- | ---: | :--- |
| MUX2_4 | 3 | Select initial values or updated feedback data |
| REG4 | 3 | Store X, Y and Z using TSPC flip-flops |
| SHIFT4 | 2 | Arithmetic right shift of X and Y |
| ADDSUB4 | 3 | Four-bit ripple-carry addition and subtraction |
| ATAN_ROM | 1 | Hardwired lookup table of quantized rotation angles |
| COUNTER2 | 1 | Generate iteration index i = 0 to 3 |

An additional inverter is included in the top-level transistor count. The sign bit of Z controls the arithmetic direction: X and Z subtract when Z is nonnegative, while Y adds; the operations reverse when Z is negative.

[Top-level schematic](CORDIC_TOP_schematic.svg) · [Testbench schematic](TB_CORDIC_schematic.svg) · [Block-level design documentation](Presentation/CORDIC%20Schematic/CORDIC%20Schematic.md)

## CORDIC Algorithm

CORDIC selects micro-rotation angles whose tangents are powers of two. The multiplications can therefore be implemented using arithmetic right shifts.

$$\phi_i = \arctan(2^{-i})$$

The rotation-mode recurrence is:

$$x_{i+1}=x_i-d_i(y_i\gg i)$$

$$y_{i+1}=y_i+d_i(x_i\gg i)$$

$$z_{i+1}=z_i-d_i\phi_i$$

Here, $d_i=+1$ for $z_i\geq0$ and $d_i=-1$ otherwise. Both coordinate updates use the previous register values. The cosine scale factors removed from the rotation equations are compensated by preloading X with the constant K:

$$K_4=\prod_{i=0}^{3}\frac{1}{\sqrt{1+2^{-2i}}}\approx0.6088$$

The hardware quantizes K to 0.625 (`0101`). The input resolution is 0.125 rad (approximately 7.16°), with representable angles from −1 rad to +0.875 rad (−57.30° to +50.13°).

| Iteration | Ideal angle | Quantized ROM value (rad) | ROM code | Shift |
| ---: | ---: | ---: | :---: | :--- |
| 0 | 45.000° | 0.750 | `0110` | 0 bits |
| 1 | 26.565° | 0.500 | `0100` | 1 bit |
| 2 | 14.036° | 0.250 | `0010` | 2 bits |
| 3 | 7.125° | 0.125 | `0001` | 3 bits |

### Example: θ = 0.5 rad (28.65°)

| Clock cycle | Operation | X | Y | Z |
| ---: | :--- | ---: | ---: | ---: |
| 1 | LOAD | 0.625 | 0 | 0.500 |
| 2 | Iteration 0 | 0.625 | 0.625 | −0.250 |
| 3 | Iteration 1 | 0.875 | 0.375 | 0.250 |
| 4 | Iteration 2 | 0.875 | 0.500 | 0 |
| 5 | Iteration 3 | 0.875 | 0.500 | −0.125 |

The final output codes are `0111` (cosine ≈ 0.875) and `0100` (sine ≈ 0.500). These approximate the ideal values 0.8776 and 0.4794, respectively.

## Design Verification and Characterization

### 1. Functional verification

Eight input angles were simulated at nominal conditions (1.8 V, 27°C, 100 MHz). The simulated output codes matched the bit-accurate fixed-point model at every sampled iteration for all eight inputs. This establishes agreement with the implemented arithmetic, including wraparound behavior, rather than exact trigonometric accuracy.

![Functional verification](Evidence/AllInputCheckinCSVFiles/graphs/cordic_summary.png)

### 2. Block-level characterization

| Block | Delay (ps) | Average power (µW) | Transistors |
| :--- | ---: | ---: | ---: |
| ADDSUB4 | 916 | 234.3 | 264 |
| SHIFT4 | 271.9 | 109.5 | 88 |
| MUX2_4 | 202.6 | 88.18 | 56 |
| COUNTER2 | 196.1 | 36.64 | 56 |
| REG4 | 172.6 | 39.05 | 60 |
| ATAN_ROM | 90.1 | 25.86 | 12 |

The table shows representative measured paths at 100 MHz (clock-to-Q for sequential blocks). ADDSUB4 used different sizing and a different model section from the other block tests. Its 234.3 µW figure is for the carry-ripple test; toggling SUB drew 515 µW.

### 3. Full-chip timing, power and area

The X feedback path was the slowest measured datapath. Its arrival delay was 1.196 ns for θ = +0.5 rad, increasing to 1.352 ns for θ = −0.5 rad because of longer carry propagation.

![Critical path](Presentation/Test%20Analysis/images/TA3_critical.svg)

The adder and shifter account for approximately 76% of the measured X-path arrival delay. The three adder-subtractors also account for 57% of the total transistor count.

| Nominal clock frequency | Average power | Energy per result | Latency |
| ---: | ---: | ---: | ---: |
| 100 MHz | 1.09 mW | ≈54.2 pJ | 50 ns |
| ≈278 MHz | 3.01 mW | ≈54.2 pJ | 18 ns |

These power and energy figures correspond to θ = +0.5 rad. With 10 fF loads on each sin/cos output, the shortest passing periods were 1.70 ns and 1.80 ns for the positive and negative test angles, respectively. The conservative nominal result for those two tests is therefore approximately **556 MHz**.

### 4. Process-corner analysis

At 1.8 V and 27°C, the circuit was characterized across five process corners using a separate, unloaded top-level testbench with θ = +0.5 rad.

| Corner | Critical arrival (ps) | Maximum clock (MHz) |
| :---: | ---: | ---: |
| FF | 892.6 | 714 |
| FS | 1115 | 625 |
| NN | 1130 | 625 |
| SF | 1193 | 556 |
| SS | 1487 | 476 |

The nominal frequency differs from the loaded two-angle test because the testbench and input coverage differ.

### 5. PVT sensitivity and operating clock

The PVT matrix combines five process corners, three supply voltages (1.62, 1.80 and 1.98 V), and three temperatures (−40, 27 and 125°C), for 45 combinations.

![PVT frequency matrix](Presentation/Test%20Analysis/images/TA5_heatmap.svg)

The slowest tested point was SS / 1.62 V / 125°C, with a maximum clock of approximately 357 MHz. A 3.5 ns period (286 MHz) was selected to give a 20% frequency margin; all 45 points passed at this clock for θ = +0.5 rad. At the hot, high-voltage FF corner, the lowest tested passing frequency was approximately 0.83 MHz, due to charge retention in dynamic TSPC nodes.

### 6. Monte Carlo analysis

300 statistical simulations were performed using the gpdk180 `stat` model at 1.8 V, 27°C and a 3.5 ns clock period for θ = +0.5 rad.

![Monte Carlo delay histogram](Evidence/Task6_evidence/Histogram_arr_x.png)

| Metric | Result |
| :--- | :--- |
| Mean critical-path arrival | 1138.1 ps |
| Standard deviation | 75.6 ps |
| Mean + 3σ | ≈1365 ps |
| Mean power | 3.088 mW |
| Mean energy per result | 54.04 pJ |
| Observed functional pass rate | 300/300 (100%) |

The observed pass rate applies to the simulated samples, not a guarantee of manufacturing yield.

## Repository Structure

```text
.
├── README.md
├── CORDIC Project Theory.md       # Algorithm and circuit theory
├── CORDIC_TOP_schematic.svg       # Top-level architecture
├── CORDIC_TOP_symbol.svg          # Top-level symbol
├── TB_CORDIC_schematic.svg        # Functional testbench
├── TB_CORDIC_timing.svg           # Testbench timing
├── Virtuoso Blocks to Build.md    # Block implementation notes
├── TestCircuit.md                # Test circuit notes
├── Analysis/                     # Six completed analysis reports
├── Evidence/
│   ├── AllInputCheckinCSVFiles/   # Functional waveforms and CSVs
│   ├── Task2_results/            # Individual block measurements
│   ├── CORDIC_Task3_Evidence/     # Full-chip timing, power and area
│   ├── Task4_evidence/            # Process corners
│   ├── PVT_results/               # PVT sweeps and exported results
│   └── Task6_evidence/            # Monte Carlo CSVs and histograms
├── Pending Analysis Tasks/        # Test procedures and supporting diagrams
└── Presentation/                 # HTML presentation and supporting assets
```

### Documentation and results

| Report | Evidence |
| :--- | :--- |
| [01 — Trigonometric output verification](Analysis/Analysis%201%20-%20Trig%20Output%20Verification.md) | [Waveforms and CSVs](Evidence/AllInputCheckinCSVFiles/) |
| [02 — Block delay, power and area](Analysis/Analysis%202%20-%20Block%20Delay%20Power%20Area.md) | [Block results](Evidence/Task2_results/) |
| [03 — Full-chip performance](Analysis/Analysis%203%20-%20CORDIC_TOP%20Performance.md) | [Timing and power evidence](Evidence/CORDIC_Task3_Evidence/) |
| [04 — Process corners](Analysis/Analysis%204%20-%20Corner%20Analysis.md) | [Corner evidence](Evidence/Task4_evidence/) |
| [05 — PVT sensitivity](Analysis/Analysis%205%20-%20PVT%20Sensitivity.md) | [PVT results](Evidence/PVT_results/) |
| [06 — Monte Carlo](Analysis/Analysis%206%20-%20Monte%20Carlo.md) | [Statistical evidence](Evidence/Task6_evidence/) |

[Complete theory](CORDIC%20Project%20Theory.md) · [Presentation HTML](Presentation/CORDIC%20Presentation.html) · [Area-counting script](Evidence/CORDIC_Task3_Evidence/07_area/area_count.py)

## Tools and Reproduction

- Cadence Virtuoso, Spectre and ADE XL for transistor-level simulation and characterization.
- gpdk180 device models (requires access to the appropriate PDK and Cadence licenses).
- Python for fixed-point reference calculations and netlist-based transistor counting.

The repository contains design documentation, schematics as SVGs, simulation evidence, and exported data. It is not a complete portable Cadence design library. To reproduce the simulations, recreate or import the cells in a licensed Cadence environment, then follow the test procedures and conditions in the analysis reports. Open the HTML presentation locally in a browser with its accompanying asset folders intact.

## Limitations and Future Improvements

- Four-bit fixed-point arithmetic limits angular and output precision. The tested negative inputs exhibit intermediate X overflow due to arithmetic-shift truncation and wraparound addition.
- The result must be captured after the fifth clock edge; the processor does not automatically stop iterating.
- TSPC dynamic storage limits low-frequency operation and prevents indefinite clock stoppage while retaining data.
- The longer-carry negative input was not swept across all PVT conditions or Monte Carlo samples; the statistical setup does not document the seed, sampling method, or mismatch settings.
- Some DC leakage measurements were flagged as simulation artifacts and excluded from conclusions.
- The reported 378 µm² is the sum of transistor gate areas, not physical layout area. No post-layout extraction or fabricated-silicon validation is claimed.

Future work includes guard bits or saturation arithmetic, higher precision, faster carry logic, and physical layout with DRC/LVS and extracted simulation.

