# Multi-stage MOSFET amplifier

Three common-source stages provide voltage gain from a single 3.3 V supply. A fourth NMOS transistor drives a 10 kΩ load in parallel with 2 pF. At 10.9 kHz, connecting the load reduced the simulated gain by 0.16 dB.

![Four-stage amplifier with a 50 Ω source and a 10 kΩ load](docs/figure-2.png)

[KiCad schematic](hardware/amplifier.kicad_sch) · [Full sheet](docs/amplifier-schematic.png) · [Hand calculations](docs/figure-4.png)

## Design

Q1 and Q2 use 47 kΩ drain resistors. Q3 uses 39 kΩ to reduce the gain at the last common-source stage. Each stage has a 3 kΩ source resistor for DC bias and a 100 µF bypass capacitor for AC gain. The 1 µF coupling capacitors let each stage set its own gate bias.

Q4 is a source follower. Its gate draws little current from Q3, so the 10 kΩ load has little effect on the gain of the preceding stages. The load connects directly to the source of Q4 and draws DC current as well as signal current.

![Q3 and the Q4 source follower with its output load](docs/figure-3.png)

## Simulation results

The values below, except the calculated input resistance, come from an ngspice 44.2 run using the KiCad netlist and course NMOS model. The transient run reproduced the output excursion in the original project report.

| Quantity | Design target | Result |
| --- | --- | --- |
| Unloaded gain at 10.9 kHz | ≥ 60 dB | 62.05 dB |
| Loaded gain at 10.9 kHz | ≤ 10% loss in voltage gain | 61.89 dB (1.8% loss) |
| Loaded upper −3 dB frequency | ≥ 500 kHz bandwidth | 29.2 MHz |
| Input bias resistance | ≥ 100 kΩ | 687.5 kΩ (2.2 MΩ ∥ 1 MΩ) |
| Loaded DC supply power | ≤ 1 mW | 0.917 mW (3.3 V × 278 µA) |
| Output excursion at 1 kHz | ≥ 1.5 Vpp | 1.99 Vpp |

At the 1.275 V output bias point, the 10 kΩ load draws about 127 µA and the 33 kΩ source resistor draws another 39 µA. Q4 therefore carries about 166 µA at idle, below the 200 µA branch limit.

![Loaded frequency response with the cursor at 10.9 kHz](docs/loaded.png)

<details>
<summary>Unloaded gain and upper cutoff plots from the original report</summary>

![Unloaded output gain](docs/figure-5.png)

![High-frequency roll-off with the cursor near 29 MHz](docs/bandwidth.png)

</details>

### Output swing

The original 1 kHz test used a 2 mV peak-to-peak input. The output ranged from 145 mV to 2.14 V. The lower trough flattens, so this plot establishes the voltage excursion only. A distortion limit would be needed to specify the usable linear swing.

![Transient waveform with cursors at the output minimum and maximum](docs/transient.png)

## Running the simulation

1. Open [amplifier.kicad_pro](hardware/amplifier.kicad_pro) in KiCad 10. The schematic can be inspected without the device model.
2. For simulation, place the course-supplied model at `hardware/models/nmos_t.txt`. It must define the `nmos_3p3` subcircuit. The model is excluded from version control.
3. In the schematic editor, open the simulator and enable PSpice compatibility. Run a DC operating point analysis with the load connected. Check `Vout4` and the current through `Vdd1`.
4. For frequency response, use the existing 1 V AC input and sweep from 0.1 Hz to 1 GHz at 200 points per decade. Plot the magnitude of `Vout4` in dB. For the unloaded comparison, disconnect both `RL1` and `CL1` in a working copy.
5. For the transient test, restore the load and set `Vin1` to a sine wave with zero offset, 1 mV peak amplitude and a frequency of 1 kHz. Plot `Vout4` over several cycles.

The plots are simulation captures from the ELE404 project at Toronto Metropolitan University.
