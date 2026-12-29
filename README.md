# CMOS Differential Amplifier for Strain-Gauge Bridge Readout

A transistor-level design and simulation project exploring how a low-power CMOS amplifier can read the small voltage difference produced by a strain-gauge bridge.

**Authors:** [Arnold Ackom ODURO](https://github.com/ackom-a-o) and [Hanz OFOSUHENE-SINTIM](https://github.com/HanzSintim)
**Institution:** JUNIA ISEN  
**Original project:** November 2026

**[Read the complete report (PDF, 10 pages)](docs/CMOS_Strain_Gauge_Amplifier_Report.pdf)** · [Final results](#final-results-and-design-assessment) · [Bridge demonstration](#bridge-demonstration)

## The application

A strain gauge changes resistance when its supporting material stretches or compresses. A Wheatstone bridge converts that change into a small differential voltage, as used in load cells for weighing and force measurement.

Our demonstration uses four nominally 350-ohm resistors with 0.8 V excitation. Both bridge midpoints sit at 0.4 V when balanced. Changing one resistance by +/-0.1% produces approximately +/-200 microvolts between the midpoints. The amplifier makes this small difference easier to measure.

The application shaped the design priorities: differential gain, common-mode rejection around a 0.4 V input bias, low quiescent power, and adequate stability with a capacitive load.

## Circuit overview

The circuit follows an eight-transistor, two-stage architecture:

- A PMOS reference mirror supplies the bias currents.
- A PMOS differential pair and NMOS current-mirror load form the first gain stage.
- An NMOS common-source stage with a PMOS active load provides further gain.
- A Miller capacitor shapes the frequency response.

The circuit was designed and evaluated in Cadence Virtuoso with Spectre and the gpdk045 design kit. The amplifier supply is 1.1 V, and the specified output load is 1 pF.

## Signal flow

```mermaid
flowchart LR
    Bridge["Strain-gauge bridge"] -->|"Two midpoint voltages"| Input["Differential input stage"]
    Input --> Gain["Second gain stage"]
    Gain --> Output["Analog output voltage"]
    Bias["Bias current mirror"] -.-> Input
    Bias -.-> Gain
```

The bridge produces two nearly equal midpoint voltages. The differential input stage responds to the small difference between them, and the second stage provides further amplification. The bias current mirror sets the operating currents for both stages.

This signal path connects the sensor application to the amplifier architecture. The sections below examine each circuit block and the simulations used to evaluate it.

## Bias current mirror

### Why the amplifier needs it

The bias network establishes the currents that keep the amplifier stages operating. An ideal 5 µA reference flows through diode-connected PMOS Q8; its gate voltage also biases Q5, which supplies the differential pair, and Q7, which supplies the second stage.

A useful current source changes its output current as little as possible when its output voltage changes. We investigated this behaviour before selecting the bias-device dimensions.

### Standalone mirror comparison

We compared two nominal 1:1 PMOS mirrors with the same width-to-length ratio, `W/L = 5`, using a 5 µA reference. Both devices in each mirror used the dimensions shown below.

| Output voltage | W = 1 µm, L = 0.2 µm | W = 2 µm, L = 0.4 µm |
|---|---:|---:|
| 0.3 V | 5.80946 µA | 5.74548 µA |
| 0.5 V | 5.32111 µA | 5.32964 µA |
| 0.7 V | 4.78991 µA | 4.89015 µA |

These are three saved nominal simulation readings. PMOS current magnitudes are shown to make comparison with the reference straightforward.

Across 0.3–0.7 V, the current changed by **1.01955 µA** for the shorter devices and **0.85533 µA** for the longer devices. Using `r_out ≈ |ΔV / ΔI|` gives interval estimates of **392.33 kΩ** and **467.66 kΩ**, respectively: approximately **19.2% higher output resistance** with the longer devices.

### What we took into the complete circuit

The longer mirror was less sensitive to output-voltage changes across this interval. It also used four times the channel area, and its current at 0.5 V remained **6.59% above the 5 µA reference**. Equal aspect ratios therefore did not guarantee identical current accuracy.

In the assembled amplifier, we increased Q5 and Q8 from **2/0.4 µm to 4/0.8 µm**. Q5's simulator-reported local output resistance increased from **361.562 kΩ to 440.901 kΩ**, about **21.9%**. This separate operating-point measurement supported using longer bias devices to reduce tail-current changes under common-mode input variations.

The shared bias voltage also affects Q7 and the second-stage operating point. The second-stage section below explains how we addressed that interaction.

## Differential input stage

### Turning a voltage difference into a current change

PMOS transistors Q1 and Q2 form the input pair. Q1 receives `V−`, Q2 receives `V+`, and Q5 supplies their shared bias current. A small difference between the gate voltages redistributes current between the two branches. This behaviour is called **current steering**.

The NMOS mirror Q3–Q4 acts as the active load. It combines the branch-current changes at the first-stage output, `VX`, where the drains of Q2 and Q4 meet. That voltage drives the second gain stage.

### Standalone DC sweep

We tested the first stage with its baseline dimensions and bias, holding the input common-mode voltage at **0.4 V** and sweeping `VDIFF = V+ − V−` from **−10 mV to +10 mV**.

Three saved readings near balance were:

| Differential input, VDIFF | First-stage output, VX |
|---:|---:|
| −1 mV | 443.2524 mV |
| 0 mV | 423.3475 mV |
| +1 mV | 403.7649 mV |

The central finite-difference estimate is:

`A1 ≈ (403.7649 − 443.2524) / (1 − (−1)) = −19.74375 V/V`

This corresponds to approximately **25.91 dB in magnitude**. The negative sign shows that VX falls as VDIFF increases for this input convention. At balance, the branch-current magnitudes were approximately **2.27 µA each**.

### Connection to the bridge application

The bridge presents two inputs near 0.4 V with a small differential signal between them. This test shows how the first stage converts that difference into a larger voltage change at VX.

The readings above describe the standalone baseline stage. The later bias changes alter the assembled circuit's operating point; complete-amplifier measurements appear below. The following section follows the signal through Q6 and Q7.

## Second gain stage

### How Q6 and Q7 provide further gain

NMOS Q6 operates as a common-source amplifier, with PMOS Q7 as its active load. The first-stage output, `VX`, drives Q6's gate. As VX rises, Q6 draws more current and the output voltage falls. This stage therefore inverts the signal again.

### Standalone test and saved results

We retained Q8 and the reference branch, disconnected the differential stage, and biased Q6's gate at **423.329 mV**, approximately the baseline first-stage output. The test used a **1 pF output load** and these baseline dimensions:

| Device | Width | Length |
|---|---:|---:|
| Q6, NMOS | 8 µm | 0.4 µm |
| Q7, PMOS | 4 µm | 0.4 µm |

| Measurement | Saved result |
|---|---:|
| DC output | Approximately 720 mV |
| Gain magnitude at 10 Hz | 21.8491 V/V, or 26.79 dB |
| Phase at 10 Hz | 179.9996° |
| Approximate −3 dB bandwidth | 1.318 MHz |

The AC test used a 1 V normalization. Spectre linearizes the circuit around its DC operating point, so this source magnitude reports small-signal gain. The phase confirms a signed low-frequency gain of approximately **−21.85 V/V**.

As a consistency check, `A2 ≈ −gm6 × (ro6 || ro7)`. The baseline operating-point values were `gm6 = 182.477 µS`, `ro6 = 266.686 kΩ` and `ro7 = 217.304 kΩ`. They predict approximately **−21.85 V/V**, in agreement with the saved AC result.

### Interaction with the bias network

Q7 shares its gate bias with Q5 and Q8. Increasing the bias-device lengths changed that shared voltage and reduced the second-stage current. We subsequently increased Q7's width from **4 µm to 5 µm**, keeping its length at **0.4 µm**, to bring the assembled output closer to mid-supply.

The table describes the standalone baseline test. The complete selected circuit and its device dimensions are shown below.

## Complete schematic and device sizing

![Selected eight-transistor CMOS amplifier, with transistor dimensions and testbench connections](assets/amplifier-schematic.svg)

[Open the schematic at full size](assets/amplifier-schematic.svg).

This is a clean redraw of the selected Cadence circuit. The input pair connects to independent sources during characterization and to the bridge midpoints during the application test. Dots mark connected wires; crossings without dots remain separate.

### Reading the connections

- **Q8, Q5 and Q7:** the PMOS reference mirror sets the bias currents. Q8 is diode-connected and carries the ideal 5 µA reference.
- **Q1–Q4:** the PMOS input pair and NMOS mirror load form the first stage. Q1 receives V−, Q2 receives V+, and their amplified signal appears at VX.
- **Q6–Q7:** the second stage takes VX at Q6's gate and produces VOUT.
- **CC and CL:** the 1.2 pF Miller capacitor joins VX to VOUT; the 1 pF load connects VOUT to ground. Compensation and frequency-response measurements are covered below.

The supply is **1.1 V**. PMOS bulk terminals connect to VDD; NMOS bulk terminals connect to VSS = 0 V. Bulk connections are omitted from the symbols for readability.

### Baseline and selected dimensions

Each entry gives **width / length in µm**. Every transistor uses one finger and multiplier one.

| Devices | Type | Baseline W/L | Selected W/L |
|---|---|---:|---:|
| Q1, Q2 | PMOS | 2 / 0.4 | 2 / 0.4 |
| Q3, Q4 | NMOS | 2 / 0.4 | 2 / 0.4 |
| Q5, Q8 | PMOS | 2 / 0.4 | 4 / 0.8 |
| Q6 | NMOS | 8 / 0.4 | 8 / 0.4 |
| Q7 | PMOS | 4 / 0.4 | 5 / 0.4 |

Q5 and Q8 were lengthened to improve the bias source's output resistance. Q7 was widened to readjust the second-stage operating point after the shared bias voltage changed. The input pair and its load mirror retained equal dimensions within each pair.

These choices were evaluated through nominal schematic simulations. The drawing records the selected connections and dimensions; physical layout and matching remain future work.

## Compensation and frequency response

### Why we added a Miller capacitor

Two cascaded gain stages introduce phase shift as frequency increases. In the uncompensated baseline, the estimated phase margin at unity gain was only **5.07°**, which motivated compensation before using negative feedback.

The Miller capacitor, CC, connects VX to VOUT. Its effect increases the effective capacitance at the high-resistance first-stage node, lowering the dominant pole and separating the important pole frequencies. We accepted a lower unity-gain frequency in exchange for a larger phase-margin estimate.

### Comparing the saved AC measurements

All four cases used a **1 pF output load**.

| Circuit | CC | Unity-gain frequency | Phase-margin estimate |
|---|---:|---:|---:|
| Baseline, uncompensated | 0 pF | 89.49 MHz | 5.07° |
| Baseline, compensated | 1.0 pF | 7.677 MHz | 60.20° |
| Resized bias mirror and Q7 | 1.0 pF | 7.801 MHz | 58.41° |
| Selected final design | 1.2 pF | 6.593 MHz | 60.61° |

After resizing the bias devices and Q7, the 1 pF capacitor gave an estimated margin below our 60° target. Increasing CC to **1.2 pF** reduced the unity-gain frequency by approximately **15.5%** and raised the estimate by approximately **2.20°**.

![Original final differential AC magnitude sweep with CC = 1.2 pF and CL = 1 pF](assets/final-ac-magnitude.png)

*Original Cadence magnitude sweep for the selected design. Low-frequency gain is approximately 396 V/V. The crossover and phase readings used for the estimates are summarized in the table.*

### Interpreting the margin

We used `PM_est = 180° + phase(Ad at fu)`, where the open-loop gain magnitude reaches unity at `fu`. For the final design, the phase at **6.59287 MHz** was approximately **−119.39049°**, giving **60.60951°**.

These are estimates from the open-loop voltage-gain response under the negative unity-feedback phase convention. A direct return-ratio measurement would further verify loop stability. The small margin above 60° also makes process, supply, temperature and load checks useful future work.

The chosen crossover remains well above the intended **DC–100 Hz** band for slowly changing loads. Compensation therefore supports the bridge application while retaining ample small-signal speed.

## Common-mode rejection, input range and power

### Separating the bridge signal from shared input changes

The useful signal is the difference between the bridge midpoints. Both inputs also share a voltage near **0.4 V**. We measured differential and common-mode gains at **10 Hz**, around this DC bias, to see how strongly the amplifier responds to each.

The differential AC test used opposite-phase 0.5 V sources, giving a 1 V differential normalization. The common-mode test used equal-phase 1 V sources. These amplitudes normalize the linearized small-signal analysis.

| Measurement at 10 Hz | Baseline | Selected design |
|---|---:|---:|
| Differential gain magnitude | 52.6966 dB | 51.9628 dB |
| Common-mode gain magnitude | −4.78098 dB | −7.3947 dB |
| Common-mode rejection ratio | 57.4776 dB | 59.3575 dB |

Using `CMRR_dB = Ad_dB − Acm_dB`, the selected design improves rejection by approximately **1.88 dB**, with a **0.73 dB** reduction in differential gain. It remains approximately **0.64 dB below our 60 dB target**.

The final linear gains are **396.406 V/V** differential and **0.4268414 V/V** common-mode. At this test point, a 1 mV shared input disturbance would produce approximately **0.427 mV** at the output, equivalent to **1.08 µV** at the differential input. That is about **0.54%** of a 200 µV bridge signal. This example quantifies common-mode error; it does not establish total measurement accuracy.

### Does the bridge bias fit the input range?

We swept both input DC voltages together from **0 to 1.1 V**, keeping `VDIFF = 0`, and measured differential AC gain at 10 Hz. We defined the usable common-mode interval as the connected range containing 0.4 V where gain remains within **±1 dB** of its nominal value.

![Original Cadence common-mode sweep showing linear and decibel differential gain](assets/final-input-common-mode-range.png)

*The orange trace uses the right-hand dB axis. The yellow trace shows linear gain on the left. The cursor marks approximately 51.9626 dB at VCM = 0.4 V.*

The final acceptance band is **50.9626–52.9626 dB**. Approximate cursor boundaries give **0.250–0.633 V**, compared with **0.210–0.570 V** for the baseline under the same criterion. The bridge bias of **0.4 V** sits inside the selected range, approximately 150 mV above its lower boundary and 233 mV below its upper boundary.

### Quiescent amplifier power

At a **1.1 V** supply, the selected circuit consumes approximately **20.56 µW**, including the ideal 5 µA reference branch. This corresponds to approximately **18.69 µA** total supply current and meets our **100 µW** amplifier budget. Baseline power was approximately **21.02 µW**.

This figure covers the amplifier testbench. Bridge excitation, an ADC, a controller and power-conversion losses require their own budget. A physical implementation would also need a practical reference-current circuit. The following demonstration connects these measurements to the bridge.

## Bridge demonstration

### Connecting resistance change to output voltage

We connected the selected amplifier directly to a simulated quarter bridge, with **0.8 V excitation**, a **1.1 V amplifier supply** and a **1 pF output load**. R2–R4 are each 350 Ω; R1 represents the changing strain-gauge resistance:

`R1 = 350 × (1 + dR) Ω`, where `dR = ΔR/R`.

![Complete quarter-bridge and selected eight-transistor amplifier](assets/complete-bridge-and-amplifier.svg)

[Open the complete schematic at full size](assets/complete-bridge-and-amplifier.svg).

*Clean redraw of the simulated circuit. The R1/R2 midpoint drives Q1 (V−), and the R3/R4 midpoint drives Q2 (V+). The bridge and amplifier share ground. Dots mark connected wires; crossings without dots remain separate. PMOS bulks connect to VDD and NMOS bulks to VSS.*

The ideal midpoint voltages are `V− = 0.8/(2 + dR)` and `V+ = 0.4 V`, giving:

`VDIFF = V+ − V− = 0.8 × dR / [2 × (2 + dR)] ≈ 0.2 × dR V`.

Increasing R1 lowers V− and increases the amplifier output. At `dR = +0.001` (**+0.1%**), the input difference is approximately **+199.9 µV**, while both inputs remain near the intended 0.4 V common-mode bias.

### Saved DC sweep

We swept `dR` from **−0.001 to +0.001** in steps of **0.0001**, saving 21 samples. The amplifier operated open-loop throughout this application test.

| Relative resistance change | R1 | Amplifier output |
|---:|---:|---:|
| −0.10% | 349.65 Ω | 459.149 mV |
| 0% | 350.00 Ω | 536.163 mV |
| +0.10% | 350.35 Ω | 617.151 mV |

![Bridge output response and deviation from the endpoint straight line](assets/bridge-response-and-linearity.png)

*Plot of all 21 saved samples. The dashed line joins the two endpoint outputs; the lower panel shows each sample's deviation from that line.*

The sweep produces a **158.001 mV output span**. Relative to balance, the output changes by approximately **−77.01 mV** and **+80.99 mV**. The small-signal prediction, `396.406 × 200 µV ≈ 79.28 mV`, is consistent with this response near balance.

Across the saved samples, the largest deviation from the endpoint straight line is **1.991 mV**, or **1.260% of output span**, at `dR = −0.0001`. This quantifies curvature over the tested interval. Noise, drift, mismatch and calibration would also affect a physical instrument's accuracy.

[Download the original Spectre sweep CSV](data/Bridge_DC_Resistance_Sweep.csv). Its X column is dimensionless `dR`; its Y column is VOUT in volts. The plot displays resistance change as a percentage and output in millivolts.

### What the application demonstrates

A ±0.1% resistance change generates approximately ±200 µV at the bridge output and a readily visible amplifier response. Converting that response into force or weight would require a sensor's mechanical sensitivity, digital conversion and calibration. A precision interface would normally establish a defined closed-loop gain.

The balanced bridge itself consumes `0.8²/350 ≈ 1.829 mW`. Including the **20.56 µW** amplifier gives approximately **1.849 mW**, before other electronics and conversion losses. Bridge excitation therefore dominates this example's power budget.

## Final results and design assessment

The selected design combines longer bias devices, a wider Q7 and 1.2 pF Miller compensation. The following nominal results summarize its performance at a **1.1 V supply**, with **VCM = 0.4 V** and a **1 pF load**, unless the test varies those conditions.

| Measurement | Selected result | Application assessment |
|---|---:|---|
| Differential gain at 10 Hz | 396.406 V/V, 51.96 dB | Above the 40 dB target |
| CMRR at 10 Hz | 59.36 dB | Approximately 0.64 dB below the 60 dB target |
| Gain-based common-mode range | Approximately 0.250–0.633 V | Includes the bridge's 0.4 V bias |
| Gain-based differential input range | Approximately −0.347 to +0.877 mV | Includes the approximately ±0.200 mV bridge signal |
| Corresponding usable output interval | Approximately 0.406–0.892 V | Contains the 0.459–0.617 V bridge sweep |
| Quiescent amplifier power | 20.56 µW, including reference | Below the 100 µW amplifier budget |
| Unity-gain frequency | 6.593 MHz | Well above the intended DC–100 Hz application band |
| Phase-margin estimate | 60.61° | Slightly above the nominal 60° target |
| Unity-follower rising overshoot | Approximately 2.98% | Measured for the 0.400–0.410 V input step |
| Unity-follower 1% settling | Approximately 88 ns | Cursor estimate for the stated step and load |
| Bridge output span | 158.001 mV | For a ±0.1% change in R1 |
| Sampled endpoint nonlinearity | 1.260% of output span | From all 21 saved bridge samples |

The input and output intervals use a **±1 dB local-gain criterion** at fixed common-mode bias. The report explains the numerical derivative and interpolated threshold crossings used to obtain them. The phase margin comes from open-loop voltage gain; a direct return-ratio measurement remains a useful verification step. Follower measurements use a separate negative-feedback testbench, with VOUT connected to Q1 and the input applied to Q2.

### What improved, and what it cost

Compared with the compensated baseline, the selected circuit improves CMRR by approximately **1.88 dB** and moves the nominal open-loop output from **0.7204 V to 0.5362 V**, closer to mid-supply. Amplifier power falls slightly, from **21.02 to 20.56 µW**.

Those changes reduce differential gain by approximately **0.73 dB**, reduce unity-gain frequency from **7.677 to 6.593 MHz**, and increase the measured follower settling time from approximately **78 to 88 ns**. The summed transistor channel-area proxy increases from **9.6 to 14.8 µm²**; physical silicon area would require layout and inclusion of capacitors, routing and other structures.

The main design lesson is that sizing, bias, gain, rejection, headroom and compensation interact. Evaluating the complete circuit showed which trade-offs supported the bridge application and where further improvement was needed.

## Complete project report

[Read or download the final report](docs/CMOS_Strain_Gauge_Amplifier_Report.pdf).

The **10-page report contains 12 figures** and covers application requirements, device sizing, testbench connections, block characterization, complete-amplifier measurements, transient verification and the bridge demonstration. It includes the baseline-to-final comparison, calculation methods, references and limitations.

**Authors:** Arnold Ackom ODURO and Hanz OFOSUHENE-SINTIM, JUNIA ISEN. This repository completes our ten-part publication of the original academic circuit study. The simulation results describe the stated nominal conditions; further work would establish performance across process, supply, temperature and physical implementation.

## Scope and dependencies

This is a nominal schematic-simulation study. Physical layout, fabrication, input-referred noise, random mismatch, and process-corner characterization remain outside the completed work.

Cadence software, gpdk045 models, technology-library files, and virtual-machine images are external dependencies and are excluded from this repository. Reproducing transistor-level simulations requires separately authorized access to the appropriate tools and design kit.
