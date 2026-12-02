# Analysis 1: Trig Output Verification

Related: [Pending Analysis](README.md) · Procedure: Task 1 - Trig Output Verification · Raw data: [GraphicalView](../Simulations/Functional_Verification/GraphicalView.md) · Next: [Analysis 2 - Block Delay Power Area](02_Block_Characterization.md)

## What this analysis is about

This analysis asks one question: **does the transistor-level CORDIC_TOP compute the right sin and cos?** "Right" here means two different things, and the analysis keeps them apart:

1. **Functional correctness:** the circuit gives exactly the same 4-bit codes as a bit-accurate model of the same 4-bit datapath. If it does, the hardware has no bugs.
2. **Numerical accuracy:** how far those 4-bit codes are from the true cos θ and sin θ. This error comes from the design's word length (4 bits, 4 iterations), not from the circuit.

The analysis also measures the **latency**: how many clock cycles one sin/cos result takes.

## What it measures

| Quantity | Meaning |
|---|---|
| x1…x5, y1…y5, z1…z5 | Register contents after clock edges #1 … #5. Edge #1 loads the start values and edges #2–#5 are iterations i = 0…3. Each value is sampled mid-cycle at k·Tclk. |
| cos out, sin out | The final x and y codes after edge #5, read as Q1.3 numbers (1 LSB = 0.125, range −1.0 … +0.875) |
| \|error\| | \|ideal cos/sin − 4-bit result\| |
| Output angle | atan2(sin, cos) of the 4-bit result: the direction the output vector actually points |
| Latency | Clock cycles from LOAD to a valid result |

**Conditions:** TB_CORDIC, gpdk180 NN, VDD = 1.8 V, 27 °C, Tclk = 10 ns, 8 input angles. These are all 3 negative codes and all 5 non-negative codes used in the task.

![TB_CORDIC_sample_points.svg](../Simulations/Functional_Verification/TB_CORDIC_sample_points.svg)

## Results

### Functional correctness: 8 / 8 angles match the model bit for bit

At every sampled edge, the simulated `cos<3:0>` and `sin<3:0>` are identical to the bit-accurate reference model. The model uses 4-bit wrap-around adders, an arithmetic right shift, ROM = 0110/0100/0010/0001 and x₀ = K = 0101. **So the circuit has no functional bugs.** Every block (adders, shifters, muxes, registers, counter, ROM) does what it was designed to do.

### Accuracy table

| θ code | θ (rad) | θ (°) | cos out | true cos | \|err\| cos | sin out | true sin | \|err\| sin | Output angle | Sim = model |
|---|---|---|---|---|---|---|---|---|---|---|
| `0000` | 0.000 | 0.0 | `0111` = 0.875 | 1.000 | 0.125 | `0010` = 0.250 | 0.000 | 0.250 | +15.9° | ✅ |
| `0010` | +0.250 | +14.3 | `0111` = 0.875 | 0.969 | 0.094 | `0100` = 0.500 | 0.247 | 0.253 | +29.7° | ✅ |
| `0100` | +0.500 | +28.6 | `0111` = 0.875 | 0.878 | **0.003** | `0100` = 0.500 | 0.479 | **0.021** | +29.7° | ✅ |
| `0110` | +0.750 | +43.0 | `0100` = 0.500 | 0.732 | 0.232 | `0111` = 0.875 | 0.682 | 0.193 | +60.3° | ✅ |
| `0111` | +0.875 | +50.1 | `0100` = 0.500 | 0.641 | 0.141 | `0111` = 0.875 | 0.768 | 0.107 | +60.3° | ✅ |
| `1110` | −0.250 | −14.3 | `1000` = −1.000 | 0.969 | **1.969** ⚠ | `1100` = −0.500 | −0.247 | 0.253 | −153.4° | ✅ |
| `1100` | −0.500 | −28.6 | `1000` = −1.000 | 0.878 | **1.878** ⚠ | `1111` = −0.125 | −0.479 | 0.354 | −172.9° | ✅ |
| `1010` | −0.750 | −43.0 | `0110` = 0.750 | 0.732 | 0.018 | `1111` = −0.125 | −0.682 | 0.557 | −9.5° | ✅ |

![cordic_summary.png](../Simulations/Functional_Verification/graphs/cordic_summary.png)

### What the data says about the circuit

**Positive angles are accurate to about 1–2 LSB.**
- The mean error over the five non-negative angles is cos ≈ 0.12 and sin ≈ 0.17, about 1–1.5 LSB.
- The best case is θ = 0.5 rad (`0100`), with errors of 0.003 and 0.021. That is below half an LSB, so it is as good as 4 bits allow.
- The other angles are worse because only four rotations are available (±0.75, ±0.5, ±0.25, ±0.125 rad). With those coarse steps the residual angle z never reaches exactly 0.

**θ = 0 gives sin = 0.25, not 0.** CORDIC must rotate by ±atan(2⁻ⁱ) in every iteration and cannot skip a step. Starting from z = 0, it rotates +0.75, −0.5, −0.25, +0.125, a net rotation of +0.125 rad (≈ 7°) instead of 0. Rounding x and y to 4 bits along the way then pushes the output vector to about +16°. This is a property of the algorithm at this word length, not a fault.

**All negative angles show x overflow (⚠).**
- During iteration i = 1, x reaches 0.625 + 0.375 = +1.0. That value cannot be stored in Q1.3 (maximum +0.875), so the 4-bit adder wraps it to `1000` = −1.0.
- It only happens for negative θ. An arithmetic right shift of a negative number rounds toward −∞, which makes |x| grow faster. ADDSUB4's carry-out is unused, so nothing detects the overflow.
- For `1110` and `1100` the final cos is −1.0, and the output vector points almost backwards (−153°, −173°).
- For `1010`, x recovers to 0.75 by the last iteration, close to the true 0.732. But the wrong x had already been fed into the y adder, so sin ends at −0.125 instead of −0.682.
- The model wraps in exactly the same way, so **this is a word-length limit of the 4-bit design, not a circuit bug**.
- Possible fixes: one guard bit on x/y (a 5-bit datapath), a smaller x₀ such as `0100`, saturating adders, or limiting the input to θ ≥ 0.

![cordic_wave_0100.png](../Simulations/Functional_Verification/graphs/cordic_wave_0100.png)

![cordic_decoded_0100.png](../Simulations/Functional_Verification/graphs/cordic_decoded_0100.png)

*θ = 0100 is the reference case: the result converges to cos = 0.875 and sin = 0.5. The dashed lines are the ideal values.*

![cordic_decoded_1110.png](../Simulations/Functional_Verification/graphs/cordic_decoded_1110.png)

*θ = 1110: x wraps from +1.0 to −1.0 after iteration 1. This is the overflow described above.*

### Latency

| Item | Value |
|---|---|
| Cycles per result | **5**: 1 LOAD cycle (edge #1) + 4 iterations (edges #2–#5) |
| Latency at 100 MHz | **50 ns**. The result is valid from edge #5 (45 ns) until edge #6 (55 ns). |
| Throughput | 1 result per 5 cycles (f_clk / 5). The design is not pipelined. |
| Caveat | Nothing stops the registers after edge #5. The circuit keeps iterating, so the result must be captured during cycle 5. |

## Key takeaways

- ✅ **The circuit is functionally correct:** 8 / 8 angles match the bit-accurate model at every iteration.
- For θ ≥ 0, the accuracy is about 1–1.5 LSB, which is the realistic limit for 4 bits and 4 iterations.
- ⚠ For θ < 0, x overflows (+1.0 wraps to −1.0). A real design needs a guard bit or saturation.
- One result takes 5 cycles. Later tasks use θ = `0100` (no overflow) as the main test angle and θ = `1100` as the overflow / worst-case data angle.
