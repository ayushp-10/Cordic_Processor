# CORDIC Processor — 180 nm CMOS

**Developed by Ayush**

A transistor-level, 4-bit fixed-point CORDIC (Coordinate Rotation Digital Computer) processor designed in Cadence Virtuoso using the gpdk180 CMOS technology. The iterative datapath approximates sine and cosine without hardware multipliers, using arithmetic shifts, add/subtract operations and a hardwired arctangent ROM.

![CORDIC datapath](Architecture/CORDIC_datapath.svg)

## Design specifications

| Parameter | Value |
|---|---|
| Technology | 180 nm CMOS (gpdk180) |
| Design and simulation | Cadence Virtuoso / Spectre / ADE |
| Nominal supply | 1.8 V |
| Number format | Signed Q1.3, 4 bits |
| Algorithm | Rotation-mode CORDIC, four iterations |
| Architecture | Iterative, non-pipelined |
| Latency | 5 clock cycles (load + four iterations) |
| Transistor count | 1,386 |
| Estimated active gate area | 378 µm² (ΣW·L, not physical layout area) |

## Hardware architecture

The X, Y and Z registers are initialized to 0.625, 0 and the input angle. In each iteration, the sign of Z selects the rotation direction, the shifters implement multiplication by powers of two, and the adder/subtractors update the three registers. The counter selects the shift amount and arctangent constant.

| Block | Function |
|---|---|
| [MUX2_4](Schematics/MUX2_4/) | Select initialization or feedback |
| [REG4](Schematics/REG4/) | Four-bit TSPC register |
| [SHIFT4](Schematics/SHIFT4/) | Arithmetic right shift |
| [ADDSUB4](Schematics/ADDSUB4/) | Four-bit ripple-carry addition/subtraction |
| [ATAN_ROM](Schematics/ATAN_ROM/) | Hardwired quantized arctangent constants |
| [COUNTER2](Schematics/COUNTER2/) | Two-bit iteration counter |
| [CORDIC_TOP](Schematics/CORDIC_TOP/) | Integrated processor, symbol and testbench |

![Top-level schematic](Schematics/CORDIC_TOP/CORDIC_TOP_schematic.svg)

## Simulation results

| Metric | Recorded result |
|---|---|
| Full-chip maximum clock (10 fF output loads) | ≈ 556 MHz across the two tested inputs |
| Nominal average power at 100 MHz (θ = 0100) | 1.085 mW |
| Energy per result (θ = 0100, 100 MHz) | 54.24 pJ |
| Nominal critical path (θ = 0100, loaded) | 1.196 ns |
| Process corner maximum clock range (corner testbench) | 476–714 MHz |
| Worst-case maximum clock across 45 PVT points | 357 MHz |
| Verified PVT signoff clock | ≈ 286 MHz (3.5 ns) |
| Monte Carlo functional yield | 300/300 (100%, θ = 0100, signoff clock) |

The full-chip and corner/PVT tests use different output loading conditions; their nominal clock limits are therefore reported separately. Results are schematic-level simulations, not silicon measurements or post-layout signoff.

## Verification and characterization

| Analysis | Evidence | Findings |
|---|---|---|
| Functional verification | [Waveforms and CSVs](Simulations/Functional_Verification/) | [Analysis](Results/01_Functional_Verification.md) |
| Block characterization | [Delay, power and area](Simulations/Block_Characterization/) | [Analysis](Results/02_Block_Characterization.md) |
| Full-chip performance | [Timing, power and area](Simulations/Full_Chip_Performance/) | [Analysis](Results/03_Full_Chip_Performance.md) |
| Process corners | [NN, FF, SS, FS, SF](Simulations/Process_Corners/) | [Analysis](Results/04_Process_Corners.md) |
| PVT | [45-point sweep and signoff](Simulations/PVT/) | [Analysis](Results/05_PVT.md) |
| Monte Carlo | [300 samples and histograms](Simulations/Monte_Carlo/) | [Analysis](Results/06_Monte_Carlo.md) |

![Functional verification summary](Simulations/Functional_Verification/graphs/cordic_summary.png)

## Repository structure

```text
CORDIC-Processor-180nm-CMOS/
├── README.md
├── Architecture/
├── Schematics/
│   ├── MUX2_4/
│   ├── REG4/
│   ├── SHIFT4/
│   ├── ADDSUB4/
│   ├── ATAN_ROM/
│   ├── COUNTER2/
│   └── CORDIC_TOP/
├── Simulations/
│   ├── Functional_Verification/
│   ├── Block_Characterization/
│   ├── Full_Chip_Performance/
│   ├── Process_Corners/
│   ├── PVT/
│   └── Monte_Carlo/
└── Results/
```

## Design documentation and limitations

- [CORDIC theory](Architecture/CORDIC_Theory.md), [hardware hierarchy](Architecture/Hardware_Blocks.md) and [testbench documentation](Schematics/CORDIC_TOP/Testbench.md).
- The original archive provides schematic exports, block diagrams, testbench diagrams, a Spectre netlist and simulation evidence. It does not contain native editable Cadence library cellviews or PDK model files. The netlist retains its original external model include; a locally licensed gpdk180 model path is needed to run it.
- Q1.3 quantization and arithmetic wraparound cause significant errors for some angles. Functional agreement with the bit-accurate reference does not mean ideal trigonometric accuracy.
- Results must be captured after the fourth iteration; the counter and datapath continue cycling. Dynamic TSPC storage also imposes a minimum operating frequency.
- Python source, presentation files and speaker scripts are not included in this repository.
