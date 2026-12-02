# CORDIC_TOP: Graphical View of All θ Inputs Tested

Related: [Virtuoso Blocks to Build](../../Architecture/Hardware_Blocks.md) · [TestCircuit](../../Schematics/CORDIC_TOP/Testbench.md) · [CORDIC Project Theory](../../Architecture/CORDIC_Theory.md)

Source data: the `graph_<θ>.csv` transient exports in this folder (TB_CORDIC, `VDD` = 1.8 V, `Tclk` = 10 ns, stop time = 60 ns). The plots are in `graphs/` and are regenerated from the CSVs.

> [!info] How to read the values
> - Every number is **Q1.3 two's complement**: value = −b₃ + b₂/2 + b₁/4 + b₀/8. The range is −1.0 to +0.875 and 1 LSB = 0.125.
> - θ is in **radians** (Q1.3), so the angle in degrees is θ·180/π.
> - Rising edge #1 (5 ns) loads x₀ = K = `0101`, y₀ = `0000`, z₀ = θ. Edges #2–#5 (15, 25, 35, 45 ns) are iterations i = 0…3.
> - The **final result** is read in the **shaded window, 45–55 ns** (after edge #5). After 55 ns the circuit keeps iterating, so the outputs are no longer meaningful.
> - Outputs are sampled 4 ns after each rising edge with a threshold of VDD/2 = 0.9 V.
> - **Output angle** = atan2(sin, cos) of the 4-bit result: the angle the output vector actually points to. Compare it with the input θ.

---

## 1. Summary of all inputs

![cordic_summary.png](graphs/cordic_summary.png)

| θ (bits) | θ (rad) | θ (deg) | cos out (bits) | cos out | true cos θ | sin out (bits) | sin out | true sin θ | Output angle (rad) | Output angle (deg) | Matches bit-accurate model |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `1010` | -0.750 | -42.97° | `0110` | +0.750 | +0.732 | `1111` | -0.125 | -0.682 | -0.165 | -9.46° | ✅ yes |
| `1100` | -0.500 | -28.65° | `1000` | -1.000 | +0.878 | `1111` | -0.125 | -0.479 | -3.017 | -172.87° | ✅ yes |
| `1110` | -0.250 | -14.32° | `1000` | -1.000 | +0.969 | `1100` | -0.500 | -0.247 | -2.678 | -153.43° | ✅ yes |
| `0000` | +0.000 | +0.00° | `0111` | +0.875 | +1.000 | `0010` | +0.250 | +0.000 | +0.278 | +15.95° | ✅ yes |
| `0010` | +0.250 | +14.32° | `0111` | +0.875 | +0.969 | `0100` | +0.500 | +0.247 | +0.519 | +29.74° | ✅ yes |
| `0100` | +0.500 | +28.65° | `0111` | +0.875 | +0.878 | `0100` | +0.500 | +0.479 | +0.519 | +29.74° | ✅ yes |
| `0110` | +0.750 | +42.97° | `0100` | +0.500 | +0.732 | `0111` | +0.875 | +0.682 | +1.052 | +60.26° | ✅ yes |
| `0111` | +0.875 | +50.13° | `0100` | +0.500 | +0.641 | `0111` | +0.875 | +0.768 | +1.052 | +60.26° | ✅ yes |

**Observations**

- **The circuit is functionally correct for every θ.** At all five sampled edges, the simulated `cos<3:0>`/`sin<3:0>` match a bit-accurate reference model of the same 4-bit datapath (4-bit wrap-around adders, arithmetic right shift, ROM constants `0110, 0100, 0010, 0001`).
- **Positive θ (`0000`–`0111`):** the results are within about 1–2 LSB of the true values. The 0.5 rad case (`0100`) gives the result predicted by hand in [TestCircuit](../../Schematics/CORDIC_TOP/Testbench.md): cos = `0111` (0.875), sin = `0100` (0.5).
- **θ = 0 (`0000`) gives sin = +0.25, not 0.** z never reaches exactly 0 with only four quantised rotations (±0.75, ±0.5, ±0.25, ±0.125), so the vector ends at about +16°. This is the angle-approximation and quantisation error from §6.3 and §16 of the theory notes.
- **All negative θ (`1010`, `1100`, `1110`) are wrong because of 4-bit overflow, not a circuit fault.** During the iterations x gets pushed to +1.0, above the +0.875 maximum, and wraps to `1000` (−1.0). For example, at θ = `1110`, i = 1: x = `0101` − (`1011` ≫ 1 = −0.375) = 1.0 → `1000`. The bit-accurate reference model wraps in exactly the same way, so the transistor-level circuit is doing what a 4-bit datapath does.
  - `1100` and `1110` **end** with cos = `1000` (−1.0). For `1100` the overflow happens at the last step (i = 3: x = `0111` − (`1111` ≫ 3) = 1.0).
  - `1010` overflows at i = 1. By the end, cos has recovered to `0110` (+0.75, close to the true +0.732), but the wrong x already fed the y adder, so sin ends at −0.125 instead of −0.682.
  - Fix: add a guard (integer) bit to the x/y datapath, or limit θ to non-negative inputs (theory §8.6). Positive θ never overflows because there x only grows up to 0.875.

---

## 2. Per-input waveforms

Each θ has two plots:
1. **Digital waveforms:** CLK, RST_N, LOAD, the four THETA bits, and every `cos`/`sin` bit, with the decoded bus value written above each clock period.
2. **Decoded values:** `cos` and `sin` as Q1.3 numbers against time. The dashed lines are the ideal cos θ and sin θ. Short spikes at the clock edges are bits switching at slightly different times.

### 2.1 θ = `1010` = -0.750 rad = -42.97°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `1010` | -0.750 | -0.750 | -42.97° |
| **cos output** | `0110` | +0.750 (true +0.732, error +0.018) | | |
| **sin output** | `1111` | -0.125 (true -0.682, error +0.557) | | |
| **Output vector angle** atan2(sin, cos) | | | -0.165 | -9.46° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `1010` | -0.750 | -42.97° |
| #2 | i = 0 | `0101` | +0.625 | `1011` | -0.625 | `0000` | +0.000 | +0.00° |
| #3 | i = 1 | `1000` | -1.000 | `1101` | -0.375 | `1100` | -0.500 | -28.65° |
| #4 | i = 2 | `0111` | +0.875 | `1111` | -0.125 | `1110` | -0.250 | -14.32° |
| #5 | i = 3 | `0110` | +0.750 | `1111` | -0.125 | `1111` | -0.125 | -7.16° |

![cordic_wave_1010.png](graphs/cordic_wave_1010.png)

![cordic_decoded_1010.png](graphs/cordic_decoded_1010.png)

### 2.2 θ = `1100` = -0.500 rad = -28.65°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `1100` | -0.500 | -0.500 | -28.65° |
| **cos output** | `1000` | -1.000 (true +0.878, error -1.878) | | |
| **sin output** | `1111` | -0.125 (true -0.479, error +0.354) | | |
| **Output vector angle** atan2(sin, cos) | | | -3.017 | -172.87° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `1100` | -0.500 | -28.65° |
| #2 | i = 0 | `0101` | +0.625 | `1011` | -0.625 | `0010` | +0.250 | +14.32° |
| #3 | i = 1 | `1000` | -1.000 | `1101` | -0.375 | `1110` | -0.250 | -14.32° |
| #4 | i = 2 | `0111` | +0.875 | `1111` | -0.125 | `0000` | +0.000 | +0.00° |
| #5 | i = 3 | `1000` | -1.000 | `1111` | -0.125 | `1111` | -0.125 | -7.16° |

![cordic_wave_1100.png](graphs/cordic_wave_1100.png)

![cordic_decoded_1100.png](graphs/cordic_decoded_1100.png)

### 2.3 θ = `1110` = -0.250 rad = -14.32°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `1110` | -0.250 | -0.250 | -14.32° |
| **cos output** | `1000` | -1.000 (true +0.969, error -1.969) | | |
| **sin output** | `1100` | -0.500 (true -0.247, error -0.253) | | |
| **Output vector angle** atan2(sin, cos) | | | -2.678 | -153.43° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `1110` | -0.250 | -14.32° |
| #2 | i = 0 | `0101` | +0.625 | `1011` | -0.625 | `0100` | +0.500 | +28.65° |
| #3 | i = 1 | `1000` | -1.000 | `1101` | -0.375 | `0000` | +0.000 | +0.00° |
| #4 | i = 2 | `1001` | -0.875 | `1011` | -0.625 | `1110` | -0.250 | -14.32° |
| #5 | i = 3 | `1000` | -1.000 | `1100` | -0.500 | `1111` | -0.125 | -7.16° |

![cordic_wave_1110.png](graphs/cordic_wave_1110.png)

![cordic_decoded_1110.png](graphs/cordic_decoded_1110.png)

### 2.4 θ = `0000` = +0.000 rad = +0.00°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `0000` | +0.000 | +0.000 | +0.00° |
| **cos output** | `0111` | +0.875 (true +1.000, error -0.125) | | |
| **sin output** | `0010` | +0.250 (true +0.000, error +0.250) | | |
| **Output vector angle** atan2(sin, cos) | | | +0.278 | +15.95° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `0000` | +0.000 | +0.00° |
| #2 | i = 0 | `0101` | +0.625 | `0101` | +0.625 | `1010` | -0.750 | -42.97° |
| #3 | i = 1 | `0111` | +0.875 | `0011` | +0.375 | `1110` | -0.250 | -14.32° |
| #4 | i = 2 | `0111` | +0.875 | `0010` | +0.250 | `0000` | +0.000 | +0.00° |
| #5 | i = 3 | `0111` | +0.875 | `0010` | +0.250 | `1111` | -0.125 | -7.16° |

![cordic_wave_0000.png](graphs/cordic_wave_0000.png)

![cordic_decoded_0000.png](graphs/cordic_decoded_0000.png)

### 2.5 θ = `0010` = +0.250 rad = +14.32°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `0010` | +0.250 | +0.250 | +14.32° |
| **cos output** | `0111` | +0.875 (true +0.969, error -0.094) | | |
| **sin output** | `0100` | +0.500 (true +0.247, error +0.253) | | |
| **Output vector angle** atan2(sin, cos) | | | +0.519 | +29.74° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `0010` | +0.250 | +14.32° |
| #2 | i = 0 | `0101` | +0.625 | `0101` | +0.625 | `1100` | -0.500 | -28.65° |
| #3 | i = 1 | `0111` | +0.875 | `0011` | +0.375 | `0000` | +0.000 | +0.00° |
| #4 | i = 2 | `0111` | +0.875 | `0100` | +0.500 | `1110` | -0.250 | -14.32° |
| #5 | i = 3 | `0111` | +0.875 | `0100` | +0.500 | `1111` | -0.125 | -7.16° |

![cordic_wave_0010.png](graphs/cordic_wave_0010.png)

![cordic_decoded_0010.png](graphs/cordic_decoded_0010.png)

### 2.6 θ = `0100` = +0.500 rad = +28.65°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `0100` | +0.500 | +0.500 | +28.65° |
| **cos output** | `0111` | +0.875 (true +0.878, error -0.003) | | |
| **sin output** | `0100` | +0.500 (true +0.479, error +0.021) | | |
| **Output vector angle** atan2(sin, cos) | | | +0.519 | +29.74° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `0100` | +0.500 | +28.65° |
| #2 | i = 0 | `0101` | +0.625 | `0101` | +0.625 | `1110` | -0.250 | -14.32° |
| #3 | i = 1 | `0111` | +0.875 | `0011` | +0.375 | `0010` | +0.250 | +14.32° |
| #4 | i = 2 | `0111` | +0.875 | `0100` | +0.500 | `0000` | +0.000 | +0.00° |
| #5 | i = 3 | `0111` | +0.875 | `0100` | +0.500 | `1111` | -0.125 | -7.16° |

![cordic_wave_0100.png](graphs/cordic_wave_0100.png)

![cordic_decoded_0100.png](graphs/cordic_decoded_0100.png)

### 2.7 θ = `0110` = +0.750 rad = +42.97°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `0110` | +0.750 | +0.750 | +42.97° |
| **cos output** | `0100` | +0.500 (true +0.732, error -0.232) | | |
| **sin output** | `0111` | +0.875 (true +0.682, error +0.193) | | |
| **Output vector angle** atan2(sin, cos) | | | +1.052 | +60.26° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `0110` | +0.750 | +42.97° |
| #2 | i = 0 | `0101` | +0.625 | `0101` | +0.625 | `0000` | +0.000 | +0.00° |
| #3 | i = 1 | `0011` | +0.375 | `0111` | +0.875 | `1100` | -0.500 | -28.65° |
| #4 | i = 2 | `0100` | +0.500 | `0111` | +0.875 | `1110` | -0.250 | -14.32° |
| #5 | i = 3 | `0100` | +0.500 | `0111` | +0.875 | `1111` | -0.125 | -7.16° |

![cordic_wave_0110.png](graphs/cordic_wave_0110.png)

![cordic_decoded_0110.png](graphs/cordic_decoded_0110.png)

### 2.8 θ = `0111` = +0.875 rad = +50.13°

| | Bits | Value | Angle (rad) | Angle (deg) |
|---|---|---|---|---|
| **Input θ** | `0111` | +0.875 | +0.875 | +50.13° |
| **cos output** | `0100` | +0.500 (true +0.641, error -0.141) | | |
| **sin output** | `0111` | +0.875 (true +0.768, error +0.107) | | |
| **Output vector angle** atan2(sin, cos) | | | +1.052 | +60.26° |

Iteration trace (x and y from simulation, z from the reference model because z is internal):

| After edge | Step | x = cos (bits) | x value | y = sin (bits) | y value | z (bits) | z (rad) | z (deg) |
|---|---|---|---|---|---|---|---|---|
| #1 | load | `0101` | +0.625 | `0000` | +0.000 | `0111` | +0.875 | +50.13° |
| #2 | i = 0 | `0101` | +0.625 | `0101` | +0.625 | `0001` | +0.125 | +7.16° |
| #3 | i = 1 | `0011` | +0.375 | `0111` | +0.875 | `1101` | -0.375 | -21.49° |
| #4 | i = 2 | `0100` | +0.500 | `0111` | +0.875 | `1111` | -0.125 | -7.16° |
| #5 | i = 3 | `0100` | +0.500 | `0111` | +0.875 | `0000` | +0.000 | +0.00° |

![cordic_wave_0111.png](graphs/cordic_wave_0111.png)

![cordic_decoded_0111.png](graphs/cordic_decoded_0111.png)
