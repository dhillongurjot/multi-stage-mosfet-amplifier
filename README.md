# Multi-Stage MOSFET Amplifier

An open-loop analog voltage amplifier designed to a full specification set on a **single
3.3 V supply**, using only NMOS devices, and verified in SPICE. Four stages: three
cascaded common-source gain stages feeding a common-drain buffer.

Built for ELE 404 (Electronic Circuits I) at Toronto Metropolitan University, Winter 2026.

![Full amplifier schematic](docs/amplifier-schematic.png)

---

## Specification vs. measured

Every requirement was met, most with substantial margin.

| Parameter | Required | **Achieved** | Margin |
|---|---|---|---|
| Supply voltage | 3.3 V | 3.3 V | — |
| Gain (unloaded) | ≥ 60 dB | **62.0 dB** | +2.0 dB |
| Gain reduction under load | ≤ 10 % | **1.60 %** | 6× better |
| Bandwidth | ≥ 500 kHz | **29.5 MHz** | 59× |
| Input resistance | ≥ 100 kΩ | **687.5 kΩ** | 6.9× |
| Output swing | ≥ 1.5 Vpp | **1.99 Vpp** | +0.49 Vpp |
| Power consumption | ≤ 1 mW | **0.92 mW** | 8 % headroom |
| Max branch current | ≤ 200 µA | **40.85 µA** | 4.9× better |
| Load | 10 kΩ ∥ 2 pF | 10 kΩ ∥ 2 pF | — |

![Gain vs frequency](docs/figure-5.png)

*Frequency response. Flat gain across the passband at 62.0 dB, with the −3 dB corner far
beyond the 500 kHz requirement.*

---

## Design

### Why four stages

A single stage cannot reach 60 dB while staying inside the per-stage gain ceiling of 40 dB.
Distributing the requirement across three common-source stages of roughly 20 dB each keeps
every stage in a comfortable, predictable operating region and leaves the overall gain
target reachable without pushing any one device hard.

### Why all NMOS

Consistent device characteristics, biasing and models across every stage. NMOS also offers
higher electron mobility than PMOS, giving more transconductance for the same bias current —
which matters directly when the power budget is 1 mW.

### Transistor sizing

| Stage | Configuration | Sizing | Role |
|---|---|---|---|
| 1–3 | Common-source | **W/L = 10** (identical) | Voltage gain, ~20 dB each |
| 4 | Common-drain buffer | **W/L = 160** | Drives the load; gain ≈ 1 |

The buffer is sized 16× larger deliberately. Its job is to present a low output resistance
so the 10 kΩ load does not pull the gain down — and output resistance falls as
transconductance rises, which is what the larger device buys.

![Third gain stage and output buffer](docs/figure-3.png)

*A representative common-source stage (left) beside the common-drain buffer (right).
Resistor-divider biasing holds the device in saturation; the drain resistor converts
current variation into output voltage.*

### Decisions worth noting

- **RD3 was reduced.** The third stage's drain resistance was lowered deliberately to limit
  gain before the buffer, keeping the signal small enough to avoid clipping and preserve a
  clean output swing.
- **Source bypass capacitors.** Placed across the source resistors in each common-source
  stage: they raise AC gain while leaving the DC bias point untouched.
- **AC coupling between stages.** Blocks DC so each stage biases independently without
  its neighbours shifting its operating point.
- **The buffer is what makes the load spec achievable.** Without it the 10 kΩ ∥ 2 pF load
  loads the final gain stage directly and the ≤ 10 % gain-reduction requirement fails.

---

## Verification approach

Hand analysis first, simulation second, and every disagreement between them treated as a
sign that a biasing assumption was wrong rather than something to tune away.

![Hand calculations](docs/figure-4.png)

*Manual small-signal analysis — operating points, transconductance and per-stage gain —
worked out before simulation and reconciled against it at each iteration.*

---

## Tools

KiCad (schematic capture) · ngspice (DC operating point, AC sweep, transient) ·
NMOS device models supplied with the course

## Notes

- **Project source is not published here.** This repository documents the design; the KiCad
  project remains coursework for an active course. Happy to walk through it in an interview.
- The NMOS process models were provided by the course, not authored here.

© 2026 Gurjot Singh Dhillon. Documentation and figures only.
