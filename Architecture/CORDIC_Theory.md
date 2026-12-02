# CORDIC Processor: Complete Theory

> [!abstract] Project in one line
> Design a **4-bit fixed-point CORDIC processor** in CMOS using **Cadence Virtuoso** to compute **sin θ** and **cos θ** with only shifts and additions. Then measure its **power, delay and area**, and study how they change under **PVT (Process, Voltage, Temperature)** variation.

---

## Table of Contents

1. [1. Why CORDIC?](#1-why-cordic)
2. [2. Rotation of a Vector](#2-rotation-of-a-vector)
3. [3. From Rotation to CORDIC](#3-from-rotation-to-cordic)
4. [4. The CORDIC Gain and K](#4-the-cordic-gain-and-k)
5. [5. The Complete Algorithm](#5-the-complete-algorithm)
6. [6. Convergence and Range](#6-convergence-and-range)
7. [7. Worked Example (θ = 30°)](#7-worked-example-θ--30)
8. [8. Fixed-Point Number Representation](#8-fixed-point-number-representation)
9. [9. CORDIC Hardware Architecture](#9-cordic-hardware-architecture)
10. [10. CMOS Fundamentals](#10-cmos-fundamentals)
11. [11. Building Blocks](#11-building-blocks)
12. [12. Timing Theory](#12-timing-theory)
13. [13. Performance Metrics](#13-performance-metrics)
14. [14. PVT Analysis](#14-pvt-analysis)
15. [15. Design Trade-offs](#15-design-trade-offs)
16. [16. Error Sources](#16-error-sources)
17. [17. Summary](#17-summary)

---

## 1. Why CORDIC?

**CORDIC** stands for **CO**ordinate **R**otation **DI**gital **C**omputer. Jack Volder introduced it in 1959 for aircraft navigation computers.

Computing $\sin\theta$ and $\cos\theta$ directly needs multiplications (e.g. Taylor series). In hardware, **multipliers are large, slow and power-hungry**. CORDIC replaces them with:

| Operation | Hardware cost |
|---|---|
| Addition / subtraction | Adder (moderate) |
| Multiplication by $2^{-i}$ | **Bit shift** (practically free: just wiring or muxes) |
| Small constant table | Hard-wired bits |

That's why CORDIC is used in calculators, DSP chips, FPGAs, GPS receivers and communication systems (e.g. modulators/demodulators).

---

## 2. Rotation of a Vector

### 2.1 Polar representation

A point $(x, y)$ at distance $r$ from the origin and angle $\alpha$ from the x-axis:

$$
x = r\cos\alpha, \qquad y = r\sin\alpha
$$

### 2.2 Rotating by angle φ

Rotation keeps $r$ the same and adds $\varphi$ to the angle:

$$
x' = r\cos(\alpha+\varphi), \qquad y' = r\sin(\alpha+\varphi)
$$

### 2.3 Expanding with angle-addition identities

$$
\cos(\alpha+\varphi) = \cos\alpha\cos\varphi - \sin\alpha\sin\varphi
$$
$$
\sin(\alpha+\varphi) = \sin\alpha\cos\varphi + \cos\alpha\sin\varphi
$$

Substitute $x = r\cos\alpha$ and $y = r\sin\alpha$:

$$
\boxed{\;x' = x\cos\varphi - y\sin\varphi\;}\qquad
\boxed{\;y' = y\cos\varphi + x\sin\varphi\;}
$$

In matrix form:

$$
\begin{bmatrix} x' \\ y' \end{bmatrix}
=
\begin{bmatrix} \cos\varphi & -\sin\varphi \\ \sin\varphi & \cos\varphi \end{bmatrix}
\begin{bmatrix} x \\ y \end{bmatrix}
$$

### 2.4 The key observation

If we start with the unit vector $(1, 0)$ and rotate it by $\theta$:

$$
(1,0) \xrightarrow{\text{rotate by } \theta} (\cos\theta,\ \sin\theta)
$$

**So rotating a vector gives sin and cos directly.** The rest of the theory is about doing this rotation without multipliers.

---

## 3. From Rotation to CORDIC

### 3.1 Factor out cos φ

Using $\tan\varphi = \sin\varphi / \cos\varphi$:

$$
x' = \cos\varphi\,\big(x - y\tan\varphi\big)
$$
$$
y' = \cos\varphi\,\big(y + x\tan\varphi\big)
$$

### 3.2 Choose special angles: $\tan\varphi_i = 2^{-i}$

We can't pick arbitrary angles, but we **can pick which angles to rotate by**. Choose angles whose tangent is a power of two:

$$
\boxed{\;\varphi_i = \arctan(2^{-i})\;}
$$

| $i$ | $\tan\varphi_i$ | $\varphi_i$ (degrees) | $\varphi_i$ (radians) |
|---|---|---|---|
| 0 | 1 | 45.000° | 0.7854 |
| 1 | 1/2 | 26.565° | 0.4636 |
| 2 | 1/4 | 14.036° | 0.2450 |
| 3 | 1/8 | 7.125° | 0.1244 |
| 4 | 1/16 | 3.576° | 0.0624 |
| 5 | 1/32 | 1.790° | 0.0312 |

Multiplying a binary number by $2^{-i}$ is the same as **shifting it right by $i$ bits**:

$$
y \cdot 2^{-i} \;=\; y \gg i
$$

Example: $0110_2\,(6) \gg 1 = 0011_2\,(3)$.

### 3.3 Direction of rotation: $d_i = \pm 1$

Each step must rotate either **forward** (+) or **backward** (−). For a negative angle:

- $\tan(-\varphi) = -\tan\varphi$, so the sign changes. We write it as $d_i \cdot 2^{-i}$.
- $\cos(-\varphi) = \cos\varphi$, so **the cos factor does not change**. This is important for [4. The CORDIC Gain and K](#4-the-cordic-gain-and-k).

$$
x_{i+1} = \cos\varphi_i\,\big(x_i - d_i\, y_i\, 2^{-i}\big)
$$
$$
y_{i+1} = \cos\varphi_i\,\big(y_i + d_i\, x_i\, 2^{-i}\big)
$$

### 3.4 Drop the cos factor (pseudo-rotation)

Removing $\cos\varphi_i$ leaves only shifts and additions:

$$
\boxed{\;x_{i+1} = x_i - d_i\,(y_i \gg i)\;}
\qquad
\boxed{\;y_{i+1} = y_i + d_i\,(x_i \gg i)\;}
$$

This is called a **pseudo-rotation**. It rotates by the correct angle, but the vector also gets slightly **longer**. That's corrected with $K$ (next section).

### 3.5 The angle accumulator z

A third variable $z$ tracks **how much angle is still left to rotate**:

$$
\boxed{\;z_{i+1} = z_i - d_i\,\arctan(2^{-i})\;}
$$

$$
d_i = \begin{cases} +1 & \text{if } z_i \ge 0 \quad\text{(still need to rotate forward)}\\ -1 & \text{if } z_i < 0 \quad\text{(overshot, rotate back)}\end{cases}
$$

In hardware, $d_i$ is just the **sign bit (MSB) of $z_i$**: MSB = 0 means $d = +1$, MSB = 1 means $d = -1$.

The $\arctan(2^{-i})$ values are **precomputed constants** stored in a small table. They're never calculated in hardware.

---

## 4. The CORDIC Gain and K

### 4.1 Geometric view of the stretch

The pseudo-rotation adds a vector **perpendicular** to the current one, with length $t\cdot r$ (where $t = 2^{-i}$). The old vector, the perpendicular push and the new vector form a **right triangle**, so by Pythagoras:

$$
r_{i+1} = r_i\sqrt{1 + 2^{-2i}}
$$

Equivalently, the dropped factor was $\cos\varphi_i$, and since $\cos(\arctan t) = \frac{1}{\sqrt{1+t^2}}$:

$$
\frac{1}{\cos\varphi_i} = \sqrt{1 + 2^{-2i}}
$$

### 4.2 Total gain A

After $n$ iterations, the vector has grown by:

$$
A_n = \prod_{i=0}^{n-1}\sqrt{1 + 2^{-2i}}
$$

| $i$ | Stretch $\sqrt{1+2^{-2i}}$ | Cumulative $A$ |
|---|---|---|
| 0 | 1.41421 | 1.41421 |
| 1 | 1.11803 | 1.58114 |
| 2 | 1.03078 | 1.62980 |
| 3 | 1.00778 | **1.64248** |
| 4 | 1.00195 | 1.64569 |
| ∞ | → 1 | **1.64676** |

> [!important] Why A is a constant
> Because $\cos(-\varphi) = \cos\varphi$, the stretch **does not depend on the directions $d_i$**. Every input angle gets exactly the same gain. That's what makes the correction possible.

### 4.3 The scaling constant K

$$
\boxed{\;K = \frac{1}{A} \approx \frac{1}{1.64676} \approx 0.60725\;}
$$

For exactly 4 iterations: $K_4 = 1/1.64248 \approx 0.6088$.

### 4.4 Why start with $x_0 = K$

The final vector length should be 1, so that $x_n = \cos\theta$ and $y_n = \sin\theta$. Since we know it will grow by $A$, we **pre-shrink** it:

$$
\text{start length } K \;\xrightarrow{\times A}\; \text{final length } K \cdot A = 1
$$

Multiplying by $K$ at the end would need a multiplier. Loading $K$ as the initial value of the x register costs **nothing**: it's just a constant.

---

## 5. The Complete Algorithm

**Mode:** Rotation mode (computes sin and cos)

**Initialisation:**

$$
x_0 = K \approx 0.607, \qquad y_0 = 0, \qquad z_0 = \theta
$$

**For $i = 0, 1, \dots, n-1$:**

$$
\begin{aligned}
d_i &= \operatorname{sign}(z_i) \\
x_{i+1} &= x_i - d_i\,(y_i \gg i) \\
y_{i+1} &= y_i + d_i\,(x_i \gg i) \\
z_{i+1} &= z_i - d_i\,\arctan(2^{-i})
\end{aligned}
$$

**Result after $n$ iterations:**

$$
x_n \approx \cos\theta, \qquad y_n \approx \sin\theta, \qquad z_n \approx 0
$$

**Pseudocode:**

```text
x = K;  y = 0;  z = theta
for i = 0 to n-1:
    if z >= 0:  d = +1  else:  d = -1
    x_new = x - d * (y >> i)
    y_new = y + d * (x >> i)
    z_new = z - d * atan_table[i]
    x, y, z = x_new, y_new, z_new
cos = x;  sin = y
```

> [!note] Simultaneous update
> $x_{i+1}$ and $y_{i+1}$ must both use the **old** $x_i, y_i$. In hardware this happens naturally: both adders read from the registers, and the registers update together on the clock edge.

> [!info] Other CORDIC mode (for reference)
> **Vectoring mode** drives $y \to 0$ instead of $z \to 0$ (with $d_i = -\operatorname{sign}(y_i)$). It computes the magnitude $\sqrt{x^2+y^2}$ and the angle $\arctan(y/x)$. This project uses **rotation mode**.

---

## 6. Convergence and Range

### 6.1 Why the angles can reach any target

Each angle is **slightly more than half** of the previous one, so for every $i$:

$$
\varphi_i \le \sum_{j=i+1}^{n-1}\varphi_j + \varphi_{n-1}
$$

Whatever error remains after a step can always be corrected by the steps still to come. This is similar to a **binary search** on the angle.

### 6.2 Range of convergence

The largest angle reachable is the sum of all the steps:

$$
\theta_{max} = \sum_{i=0}^{\infty}\arctan(2^{-i}) \approx 1.7433\ \text{rad} \approx 99.88^\circ
$$

So basic CORDIC works for $-99.9^\circ \le \theta \le +99.9^\circ$, usually used as **$-90^\circ$ to $+90^\circ$**. Other angles are folded into this range using symmetry (e.g. $\cos(180^\circ - \theta) = -\cos\theta$).

### 6.3 Resolution

After $n$ iterations, the remaining angle error is at most about the last angle used:

$$
|z_n| \lesssim \arctan(2^{-(n-1)})
$$

For $n = 4$: error up to roughly **7°**. Each extra iteration gives about **one more bit** of accuracy.

---

## 7. Worked Example (θ = 30°)

Start: $x_0 = 0.6073,\; y_0 = 0,\; z_0 = 30^\circ$

| $i$ | $z_i$ | $d_i$ | Rotate | $x_{i+1}$ | $y_{i+1}$ | $z_{i+1}$ |
|---|---|---|---|---|---|---|
| 0 | 30.00° | +1 | +45.00° | $0.6073 - 0 = 0.6073$ | $0 + 0.6073 = 0.6073$ | −15.00° |
| 1 | −15.00° | −1 | −26.57° | $0.6073 + 0.3036 = 0.9109$ | $0.6073 - 0.3036 = 0.3036$ | +11.57° |
| 2 | 11.57° | +1 | +14.04° | $0.9109 - 0.0759 = 0.8350$ | $0.3036 + 0.2277 = 0.5314$ | −2.47° |
| 3 | −2.47° | −1 | −7.13° | $0.8350 + 0.0664 = 0.9014$ | $0.5314 - 0.1044 = 0.4270$ | +4.66° |

**Result:** $\cos 30^\circ \approx 0.901$ (true: 0.866) and $\sin 30^\circ \approx 0.427$ (true: 0.500).

The total angle actually rotated is $45 - 26.57 + 14.04 - 7.13 = 25.34^\circ$, and $\cos 25.34^\circ = 0.904$, $\sin 25.34^\circ = 0.428$. So the algorithm worked correctly. The error comes only from having **just 4 iterations**.

---

## 8. Fixed-Point Number Representation

### 8.1 What fixed-point means

Hardware stores only bits. **Fixed-point** puts the binary point at a fixed, agreed position. The hardware treats numbers as integers, and the designer interprets them as fractions.

### 8.2 The 4-bit format used here (Q1.3 / signed)

```
  bit:   b3     b2    b1    b0
weight: −2⁰  .  2⁻¹   2⁻²   2⁻³
        sign    0.5   0.25  0.125
```

$$
\text{value} = -b_3 + \frac{b_2}{2} + \frac{b_1}{4} + \frac{b_0}{8}
$$

| Binary | Value  | Binary | Value  |
| ------ | ------ | ------ | ------ |
| 0111   | +0.875 | 1111   | −0.125 |
| 0110   | +0.750 | 1110   | −0.250 |
| 0101   | +0.625 | 1100   | −0.500 |
| 0100   | +0.500 | 1010   | −0.750 |
| 0010   | +0.250 | 1001   | −0.875 |
| 0001   | +0.125 | 1000   | −1.000 |
| 0000   | 0      |        |        |

- **Range:** $-1.0$ to $+0.875$
- **Resolution (1 LSB):** $2^{-3} = 0.125$

### 8.3 Two's complement

Negative numbers are stored in **two's complement**: to negate, **invert all bits and add 1**.

$$
-A = \overline{A} + 1
$$

Example: $+0.25 = 0010 \rightarrow$ invert $1101 \rightarrow +1 \rightarrow 1110 = -0.25$

This lets **the same adder do both addition and subtraction**:

$$
A - B = A + \overline{B} + 1
$$

### 8.4 Arithmetic right shift

Shifting a signed number right must **copy the sign bit** into the vacated MSB (*sign extension*), so negative numbers stay negative:

| Value | Bits | $\gg 1$ | Result |
|---|---|---|---|
| +0.5 | 0100 | 0010 | +0.25 ✓ |
| −0.5 | 1100 | **1**110 | −0.25 ✓ |

A *logical* shift (filling with 0) would turn 1100 into 0110 = +0.75, which is wrong.

### 8.5 Quantised constants

| Constant | Exact | Nearest 4-bit | Binary |
|---|---|---|---|
| $K$ | 0.6073 | 0.625 | 0101 |
| $\arctan(2^0)$ | 0.7854 rad | 0.750 | 0110 |
| $\arctan(2^{-1})$ | 0.4636 rad | 0.500 | 0100 |
| $\arctan(2^{-2})$ | 0.2450 rad | 0.250 | 0010 |
| $\arctan(2^{-3})$ | 0.1244 rad | 0.125 | 0001 |

(Here angles are in radians, so the input range is about $\pm 1$ rad ≈ $\pm 57^\circ$. The angle format is a **design choice**. Another common option is to scale angles so that full-scale equals 90° or 180°.)

### 8.6 Limitations of 4 bits

- **Overflow:** $\cos 0^\circ = 1.0$ can't be represented (max is 0.875), and $x$ can grow toward 1 during iterations. Designs often add a **guard bit** internally or limit the input range.
- **Truncation:** each shift drops low bits, which adds rounding error.
- **Coarse output:** only 16 possible output values.

The aim of the project is **circuit design and analysis**, not numerical precision. Accuracy here is deliberately traded for a circuit small enough to build at the transistor level.

---

## 9. CORDIC Hardware Architecture

### 9.1 One iteration's datapath

```
        x_i ───────────────┬──────────────────┐
                           │                  │
                      [ >> i shifter ]        │
                           │                  │
                           ▼                  ▼
  y_i ──► [ ADD/SUB ] ◄── (x_i >> i)    [ ADD/SUB ] ◄── (y_i >> i)
              │  ▲                          │  ▲
              │  d_i                        │  d_i (inverted)
              ▼                             ▼
           y_{i+1}                       x_{i+1}

  z_i ──► [ ADD/SUB ] ◄── atan_table[i]
              │  ▲
              │  d_i
              ▼
           z_{i+1}         d_i = NOT(MSB of z_i)
```

Per iteration, the hardware needs:
- **3 adder/subtractors** (x, y, z)
- **2 shifters** (for x and y)
- **1 constant source** for $\arctan(2^{-i})$
- **Registers** to hold $x, y, z$

### 9.2 Iterative (sequential) architecture

One set of hardware is **reused** over $n$ clock cycles:

```
              ┌────────────────────────────────────────┐
              │                                        │
 x0 = K ──►[MUX]──►[REG x]──►[SHIFT >> i]──►[ADD/SUB]──┘
              ▲        │
           start       └──────────────► cos θ (after n cycles)

 (identical loops for y and z; a counter generates i = 0,1,2,3)
```

- **MUX:** on the first cycle, loads initial values ($K$, 0, θ). After that, feeds back results.
- **Counter:** produces $i$, which selects the shift amount and the atan constant.
- **Latency:** $n$ clock cycles per result.
- **Area:** small (one datapath).

### 9.3 Unrolled (pipelined) architecture

$n$ copies of the datapath, one per iteration:

```
θ ──► [Stage 0] ──► [Stage 1] ──► [Stage 2] ──► [Stage 3] ──► sin, cos
       >>0, 45°      >>1, 26.6°    >>2, 14°      >>3, 7.1°
```

- Shifts are **fixed wiring** (no shifter logic needed).
- Constants are **hard-wired**.
- With pipeline registers between stages: **one new result every clock cycle**.
- **Area:** about $n$ times larger.

| | Iterative | Unrolled |
|---|---|---|
| Area | Small | Large (×n) |
| Throughput | 1 result / n cycles | 1 result / cycle (pipelined) |
| Shifter | Variable (barrel shifter) | Hard-wired |
| Control | Counter + muxes | Minimal |
| Power per op | Similar energy; spread over time | Similar energy; higher peak |

---

## 10. CMOS Fundamentals

### 10.1 MOSFETs as switches

| Transistor | Turns ON when gate is | Good at passing | Connected to |
|---|---|---|---|
| **NMOS** | 1 (high) | Strong 0 | Pull-down (to GND) |
| **PMOS** | 0 (low) | Strong 1 | Pull-up (to VDD) |

A transistor turns on when $|V_{GS}| > |V_{T}|$ (the threshold voltage).

### 10.2 Static CMOS logic

Every static CMOS gate has:
- A **Pull-Up Network (PUN)** of PMOS transistors between VDD and the output
- A **Pull-Down Network (PDN)** of NMOS transistors between the output and GND
- The two networks are **complementary**: series in one is parallel in the other

So exactly one network conducts at any time, and **no static current flows** (ideally zero static power).

### 10.3 The inverter

```
      VDD
       │
     ┌─┴─┐
 ┌──o│ P │
 │   └─┬─┘
 In    ├──── Out
 │   ┌─┴─┐
 └───│ N │
     └─┬─┘
      GND
```

| In | PMOS | NMOS | Out |
|---|---|---|---|
| 0 | ON | OFF | 1 |
| 1 | OFF | ON | 0 |

Key inverter properties:
- **Switching threshold** $V_M$: where $V_{in} = V_{out}$. Ideally $V_{DD}/2$.
- **Noise margins** $NM_H$, $NM_L$: how much noise the input can tolerate.
- **Sizing:** electrons move about 2–3× faster than holes, so PMOS is usually made **2–3× wider** than NMOS for equal rise and fall times.

### 10.4 Basic gates

| Gate | PDN (NMOS) | PUN (PMOS) | Transistors |
|---|---|---|---|
| NAND2 | 2 in series | 2 in parallel | 4 |
| NOR2 | 2 in parallel | 2 in series | 4 |
| XOR2 | (static CMOS) | | 12 (or 6–8 with TG/pass logic) |

NAND is usually preferred over NOR, because NOR has slow series PMOS transistors.

### 10.5 Transmission gate (TG)

An NMOS and a PMOS in **parallel**, driven by complementary control signals:

```
          C
          │
      ┌───┴───┐
 A ───┤ N   P ├─── B
      └───┬───┘
          C̄
```

- NMOS passes a strong 0 and PMOS passes a strong 1, so the **TG passes both levels fully**.
- Used in **multiplexers, XORs and latches**.

---

## 11. Building Blocks

### 11.1 Full adder

Adds three bits: $A$, $B$ and carry-in $C_{in}$.

$$
S = A \oplus B \oplus C_{in}
$$
$$
C_{out} = AB + C_{in}(A \oplus B) = AB + BC_{in} + AC_{in}
$$

| A | B | Cin | Cout | S |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

**Common CMOS implementations:**

| Design | Transistors | Notes |
|---|---|---|
| Static CMOS (gate-level) | ~36–40 | Built from NAND/XOR gates |
| **Mirror adder** | **28** | Classic textbook design, symmetric PUN/PDN, good robustness |
| Transmission-gate adder | ~16–20 | Smaller, but needs buffering |
| Pass-transistor (e.g. 10T) | 10–14 | Smallest, but weak signal levels |

Mirror adder trick: $\overline{C_{out}}$ is computed first, then reused to compute $\overline{S}$:

$$
S = ABC_{in} + \overline{C_{out}}\,(A + B + C_{in})
$$

### 11.2 Ripple-carry adder (4-bit)

Four full adders chained so that each carry-out feeds the next carry-in:

```
 A3 B3       A2 B2       A1 B1       A0 B0
  │  │        │  │        │  │        │  │
 [ FA ]◄─C3─[ FA ]◄─C2─[ FA ]◄─C1─[ FA ]◄─ Cin
  │            │           │           │
  S3           S2          S1          S0
```

- **Simple and small**, but the carry must **ripple** through every stage.
- Worst-case delay: $t_{RCA} \approx (N-1)\,t_{carry} + t_{sum}$
- For 4 bits this is acceptable. For wider adders, faster designs like carry-lookahead or carry-select are used.
- The **carry chain is usually the critical path** of the whole CORDIC.

### 11.3 Adder/subtractor

Uses $A - B = A + \overline{B} + 1$:

```
 B_k ──►[XOR]──► FA input
          ▲
        SUB  (also fed to Cin of the LSB full adder)
```

| SUB | XOR output | Cin | Operation |
|---|---|---|---|
| 0 | $B$ | 0 | $A + B$ |
| 1 | $\overline{B}$ | 1 | $A + \overline{B} + 1 = A - B$ |

In CORDIC, **SUB is driven by $d_i$** (the sign of $z$):
- y path: add when $d = +1$, subtract when $d = -1$
- x path and z path: the opposite

### 11.4 Multiplexer (MUX)

A 2:1 MUX selects one of two inputs:

$$
Y = \overline{S}\cdot A + S\cdot B
$$

**Implementations:**
- **Transmission-gate MUX:** 2 TGs + 1 inverter = **6 transistors**. Small and fast.
- **Static CMOS (AOI-based):** more transistors, but restores signal strength.

**Uses in CORDIC:**
- Load the initial value vs feed back the iteration result
- Inside the barrel shifter
- Selecting the atan constant for iteration $i$

### 11.5 Shifter

**Arithmetic right shift by $i$** with sign extension. For 4 bits and $i \in \{0,1,2,3\}$:

| $i$ | Output bits $(o_3\,o_2\,o_1\,o_0)$ |
|---|---|
| 0 | $b_3\;b_2\;b_1\;b_0$ |
| 1 | $b_3\;b_3\;b_2\;b_1$ |
| 2 | $b_3\;b_3\;b_3\;b_2$ |
| 3 | $b_3\;b_3\;b_3\;b_3$ |

**Barrel shifter:** built from $\log_2 N$ levels of 2:1 muxes. For 4 bits, the shift amount $i = (s_1 s_0)$ needs **2 levels**:
- Level 1: shift by 1 if $s_0 = 1$
- Level 2: shift by 2 if $s_1 = 1$

Total: $2 \times 4 = 8$ muxes.

In an **unrolled** design, each stage has a fixed shift, so the shifter is **just wires** (zero transistors).

### 11.6 Registers (D flip-flops)

A **register** stores a value between clock cycles. Each bit is one **D flip-flop (DFF)**.

**Master–slave DFF**, built from two latches:

```
 D ──►[Latch M]──►[Latch S]──► Q
        (CLK̄)        (CLK)
```

- The master is transparent while CLK = 0; the slave is transparent while CLK = 1.
- Net result: Q takes the value of D **at the rising edge** of CLK.
- Often built from **transmission gates + inverters** (TG-based, around 16–20 transistors).

**Timing parameters:**

| Parameter | Meaning |
|---|---|
| $t_{setup}$ | D must be stable this long **before** the clock edge |
| $t_{hold}$ | D must stay stable this long **after** the clock edge |
| $t_{clk\text{-}q}$ | Delay from the clock edge to Q changing |

### 11.7 Sign detection

$d_i$ comes directly from the MSB of $z_i$, with **no extra logic** (or a single inverter):

$$
d_i = +1 \iff z_i[3] = 0
$$

### 11.8 Iteration counter (control)

A 2-bit counter $(s_1 s_0)$ counts $0 \to 1 \to 2 \to 3$:
- It drives the barrel shifter's select lines
- It selects $\arctan(2^{-i})$ from the constant table
- It signals **done** after the last iteration

---

## 12. Timing Theory

### 12.1 Propagation delay of a gate

Measured between the 50% points of the input and output waveforms:

$$
t_{pHL} = \text{output falling},\quad t_{pLH} = \text{output rising},\quad
t_p = \frac{t_{pHL} + t_{pLH}}{2}
$$

Rise time and fall time ($t_r, t_f$) are usually measured between the 10% and 90% points.

A first-order model: the gate charges a load capacitance $C_L$ with current $I$:

$$
t_p \approx \frac{C_L\, V_{DD}}{2\,I_{on}}, \qquad
I_{on} \propto \frac{W}{L}\,\mu\,(V_{DD} - V_T)^{\alpha}
$$

where $\alpha \approx 1.2$–$2$ (the alpha-power law). So delay:
- **Decreases** with wider transistors (larger $W$)
- **Decreases** with higher $V_{DD}$
- **Increases** with larger load $C_L$ (fan-out, wires)
- **Increases** with higher $V_T$ or lower mobility $\mu$

### 12.2 Critical path and maximum clock frequency

The **critical path** is the slowest register-to-register path. For one CORDIC iteration:

$$
\text{REG} \rightarrow \text{SHIFTER} \rightarrow \text{ADD/SUB (carry chain)} \rightarrow \text{MUX} \rightarrow \text{REG}
$$

The clock period must satisfy:

$$
\boxed{\;T_{clk} \ge t_{clk\text{-}q} + t_{shift} + t_{add} + t_{mux} + t_{setup}\;}
\qquad f_{max} = \frac{1}{T_{clk,min}}
$$

The hold constraint (to avoid races):

$$
t_{clk\text{-}q} + t_{comb,min} \ge t_{hold}
$$

### 12.3 Total latency

$$
\text{Iterative:}\quad t_{result} = n \cdot T_{clk}
\qquad\qquad
\text{Unrolled (no pipeline):}\quad t_{result} \approx n \cdot t_{stage}
$$

---

## 13. Performance Metrics

### 13.1 Power

$$
P_{total} = P_{dynamic} + P_{short\text{-}circuit} + P_{leakage}
$$

**Dynamic (switching) power**, usually dominant:

$$
\boxed{\;P_{dyn} = \alpha\, C_L\, V_{DD}^2\, f\;}
$$

| Symbol | Meaning |
|---|---|
| $\alpha$ | Activity factor (fraction of nodes switching per cycle) |
| $C_L$ | Switched capacitance |
| $V_{DD}$ | Supply voltage (**squared**, so the biggest lever) |
| $f$ | Clock frequency |

**Short-circuit power:** for a moment during an input transition, both the PMOS and NMOS are on. Slow input slopes make this worse.

**Leakage (static) power:** current that flows even when the circuit is idle:

$$
P_{leak} = I_{leak}\cdot V_{DD}
$$

Subthreshold leakage grows **exponentially** as $V_T$ drops or temperature rises.

**In simulation:** measure the average current drawn from VDD over a period of activity:

$$
P_{avg} = V_{DD}\cdot \frac{1}{T}\int_0^T i_{DD}(t)\,dt
$$

### 13.2 Delay

See [12. Timing Theory](#12-timing-theory). Report $t_{pLH}$, $t_{pHL}$ and $t_p$ for each block, plus the critical path and $f_{max}$ for the full datapath.

### 13.3 Area

- **Transistor count:** a quick estimate from the schematic
- **Total gate width** $\sum W$: closer to the real silicon cost
- **Layout area** (µm²): the true measure, if layout is done

**Approximate transistor counts (example):**

| Block | Transistors (approx.) |
|---|---|
| Inverter | 2 |
| NAND2 / NOR2 | 4 |
| TG MUX 2:1 | 6 |
| XOR2 | 8–12 |
| Mirror full adder | 28 |
| 4-bit RCA | 112 |
| 4-bit add/sub (+ 4 XOR) | ~150 |
| TG D flip-flop | ~16–20 |
| 4-bit register | ~64–80 |
| 4-bit barrel shifter (8 MUX) | ~48 |

### 13.4 Combined figures of merit

$$
\text{PDP} = P_{avg}\cdot t_p \quad(\text{energy per operation, J})
$$
$$
\text{EDP} = \text{PDP}\cdot t_p \quad(\text{balances energy and speed})
$$

Lower is better for both. These let you compare designs fairly when one is faster and another uses less power.

---

## 14. PVT Analysis

Manufactured chips don't match the ideal ("typical") simulation. **PVT analysis** checks that the circuit works under all realistic conditions and measures how much performance changes.

### 14.1 Process (P): manufacturing variation

Doping, oxide thickness and channel length vary from wafer to wafer. These variations are modelled as **corners** (NMOS speed listed first, then PMOS):

| Corner | NMOS | PMOS | Effect |
|---|---|---|---|
| **TT** | Typical | Typical | Nominal reference |
| **FF** | Fast | Fast | Fastest, highest power and leakage |
| **SS** | Slow | Slow | Slowest (worst-case delay) |
| **FS** | Fast | Slow | Skewed: falling edges fast, rising slow |
| **SF** | Slow | Fast | Skewed: rising edges fast, falling slow |

Skewed corners (FS/SF) shift the switching threshold $V_M$ and can hurt **noise margins** and **flip-flop timing**.

### 14.2 Voltage (V): supply variation

The supply drifts because of IR drop, regulator tolerance and noise. It's typically tested at **$V_{DD}$ nominal ±10%**.

| $V_{DD}$ | Delay | Dynamic power |
|---|---|---|
| Higher | ↓ faster (more drive current) | ↑ (∝ $V^2$) |
| Lower | ↑ slower | ↓ |

Too low a $V_{DD}$ can cause **functional failure** (flip-flops fail to latch, noise margins collapse).

### 14.3 Temperature (T)

Typical test points: **−40 °C, 27 °C (room), 125 °C**.

As temperature **increases**:
- **Carrier mobility $\mu$ decreases**, which reduces drive current → **slower**
- **Threshold voltage $V_T$ decreases**, which raises current somewhat (the opposite effect)
- **Leakage increases exponentially**, so static power rises sharply

At normal supply voltages the mobility effect dominates, so **hot means slower**.

> [!note] Temperature inversion
> At very **low** supply voltages (close to $V_T$), the $V_T$ effect can dominate instead, and circuits get **faster when hot**. This is worth mentioning if you observe it in simulation.

### 14.4 Worst-case combinations

| Concern | Worst-case condition |
|---|---|
| **Maximum delay (setup timing)** | SS, low $V_{DD}$, high T |
| **Minimum delay (hold timing)** | FF, high $V_{DD}$, low T |
| **Maximum dynamic power** | FF, high $V_{DD}$ |
| **Maximum leakage** | FF, high $V_{DD}$, high T |
| **Functionality / noise margin** | Skewed corners (FS, SF), low $V_{DD}$ |

### 14.5 What a PVT study reports

- Tables or plots of **delay vs corner**, **delay vs $V_{DD}$**, **delay vs temperature**
- The same for **power** (and leakage separately)
- Whether the CORDIC output is **still correct** at every condition
- **Spread:** e.g. "delay varies by X% from FF to SS"

---

## 15. Design Trade-offs

| Decision | Benefit | Cost |
|---|---|---|
| Wider transistors | Faster | More area, more input capacitance and power |
| Higher $V_{DD}$ | Faster, more noise margin | Power ∝ $V^2$, more leakage |
| Lower $V_{DD}$ | Much lower power | Slower, less reliable under PVT |
| Iterative architecture | Small area | n cycles per result |
| Unrolled architecture | High throughput, no shifter | ~n× area |
| More iterations / bits | More accuracy | More area, delay, power |
| Ripple-carry adder | Smallest adder | Slowest (linear carry chain) |
| TG / pass-transistor logic | Fewer transistors | Signal degradation, needs buffers |

The central theme of the project is the **power–speed–area–reliability** trade-off:

```
           Speed
            ▲
           / \
          /   \
         /     \
  Power ◄───────► Area
       (Reliability under PVT)
```

Improving one corner of this triangle usually costs another. The project quantifies these costs for a low-bit-width CORDIC.

---

## 16. Error Sources

| Source | Cause | Reduced by |
|---|---|---|
| **Angle approximation** | Finite iterations; residual $z_n \neq 0$ | More iterations |
| **Quantisation of constants** | $K$ and $\arctan(2^{-i})$ rounded to 4 bits | More bits |
| **Truncation in shifts** | Low bits shifted out and lost | Guard bits, rounding |
| **Overflow** | Values exceeding the 4-bit range | Guard bit, input range limits |
| **Gain mismatch** | Using $K_\infty$ instead of $K_n$ | Using the exact $K_n$ |

For a 4-bit, 4-iteration design, an output error of **about 0.1 or more** is expected and acceptable.

---

## 17. Summary

1. **Rotating $(1, 0)$ by $\theta$ gives $(\cos\theta, \sin\theta)$.**
2. The rotation formula $x' = x\cos\varphi - y\sin\varphi$, $y' = y\cos\varphi + x\sin\varphi$ comes from the angle-addition identities.
3. Factor out $\cos\varphi$ and choose **$\tan\varphi_i = 2^{-i}$**, so multiplication becomes a **bit shift**.
4. Rotate forward or backward ($d_i = \pm 1$) according to the sign of the remaining angle $z$.
5. Dropping $\cos\varphi_i$ makes the vector grow by the constant **$A \approx 1.647$** (independent of $d_i$), so start with **$x_0 = K = 1/A \approx 0.607$**.
6. The hardware needs **adder/subtractors, shifters, multiplexers, registers** and a small **constant table**, all built from CMOS transistors.
7. Performance is measured as **delay** (critical path → $f_{max}$), **power** ($\alpha C V^2 f$ + leakage) and **area** (transistor count / layout).
8. **PVT analysis** checks robustness across process corners (TT/FF/SS/FS/SF), supply voltage (±10%) and temperature (−40 to 125 °C).
9. The results show the **trade-offs between power, speed, area and reliability** in a low-bit-width CORDIC.

---

## Key Equations at a Glance

$$
\begin{aligned}
&\text{CORDIC iteration:} && x_{i+1} = x_i - d_i\,2^{-i}y_i,\quad y_{i+1} = y_i + d_i\,2^{-i}x_i,\quad z_{i+1} = z_i - d_i\arctan 2^{-i}\\
&\text{Direction:} && d_i = \operatorname{sign}(z_i)\\
&\text{Gain:} && A = \prod\sqrt{1+2^{-2i}} \approx 1.6468,\quad K = 1/A \approx 0.6073\\
&\text{Two's complement subtract:} && A - B = A + \overline{B} + 1\\
&\text{Full adder:} && S = A\oplus B\oplus C_{in},\quad C_{out} = AB + C_{in}(A\oplus B)\\
&\text{Clock period:} && T_{clk} \ge t_{clk\text{-}q} + t_{comb} + t_{setup}\\
&\text{Dynamic power:} && P = \alpha C_L V_{DD}^2 f\\
&\text{Figures of merit:} && \text{PDP} = P\cdot t_p,\quad \text{EDP} = P\cdot t_p^2
\end{aligned}
$$
