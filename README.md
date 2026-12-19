# ADS8688A ADC Module

English | [日本語](README.ja.md)

Compact 8-channel, 16-bit ADC module based on the Texas Instruments
[ADS8688A](https://www.ti.com/product/ADS8688A) (ADS8688AIDBTR, TSSOP-38).

The module moves the relatively sensitive and repetitive circuitry around the
ADS8688A — analog input filtering, reference decoupling, and power
filtering/decoupling — onto a small reusable PCB, so that carrier boards
(Teensy, Raspberry Pi, custom MCU boards, ...) do not need to redesign the ADC
front end each time. It mounts to a carrier PCB via castellated (half-hole)
edge pads.

<p align="center">
  <img src="images/3d_top.png" width="45%" alt="Top side (3D)">
  <img src="images/3d_bottom.png" width="45%" alt="Bottom side (3D)">
</p>

<p align="center">
  <img src="images/pattern_top.png" width="45%" alt="Top layer">
  <img src="images/pattern_bottom.png" width="45%" alt="Bottom layer">
</p>

*Layout images (top / bottom, the bottom seen from below) with the GND copper
pours hidden for clarity — on the actual board, both layers are flooded with
GND (the bottom layer is an essentially continuous ground plane).*

This is **v1.1**, redrawn in KiCad 10. The outline, castellation positions,
pinout and bottom GND pads are the same as v1.0, so a carrier footprint made
for v1.0 still fits. See [Changes from v1.0](#changes-from-v10).

> **Note:** This design targets the ADS8688**A**, but the older ADS8688 can
> also be fitted: the relevant difference is pin 35, which is `ALARM` on the
> ADS8688A and DNC on the ADS8688. With an ADS8688 mounted, the module works
> normally except that the `ALARM` output is non-functional.

## Features

- Texas Instruments ADS8688A: 8 channels, 16-bit, up to 500 kSPS aggregate,
  SPI interface, programmable input ranges, internal 4.096 V reference
- Ground-sense analog inputs — each channel has its own `AIN_xP` / `AIN_xGND`
  pair, tolerant of small differences between sensor ground and ADC ground
- On-board RC input filter on every channel (1 kΩ + 1 kΩ + 10 nF differential)
- On-board reference decoupling (internal-reference operation)
- On-board AVDD/DVDD decoupling and ferrite-bead filtering of the analog supply
- On-board SDO source-series termination (22 Ω)
- On-board 10 kΩ pull-up on `RST/PD`, so the pin may be left open
- Powered from carrier-board 5 V (analog) and 3.3 V (digital / I/O level)
- 20.32 mm × 17.78 mm, two-layer PCB, 0.8 mm thick, ENIG
- 16 castellated pads per edge (analog edge + digital/power edge)
- Four exposed GND pads on the bottom side, soldered to the carrier by reflow

---

# Using the Module

This section covers what you need to integrate the finished module into a
carrier board. For register-level programming, refer to the
[ADS8688A datasheet](https://www.ti.com/lit/ds/symlink/ads8688a.pdf).

## Pinout

The module has two rows of 16 castellated pads. Pin numbers below are as seen
from the top side; the KiCad symbol and footprint in `integration/` follow the
same numbering (`A1`–`A16`, `D1`–`D16`, `G`).
The round silkscreen marker on the top side sits next to pin 1 of the analog
edge (`AIN_6P`). The bottom silkscreen names every pad (`DAISY` and `ALARM`
are shortened to `DSY` and `ALM` there, to keep clear of the bottom GND pads),
and carries a QR code linking to this repository.

**Digital / power edge:**

| Pad | Signal | Dir | Notes |
| ---:| --- | --- | --- |
| 1, 2 | `5V` | in | Analog supply (AVDD, via on-board ferrite bead) |
| 3–5 | `GND` | — | Module ground |
| 6 | `DAISY` | in | Daisy-chain data input. **Tie to GND** for a single device or the first device of a chain |
| 7 | `SDI` | in | SPI data in (MOSI) |
| 8 | `RST/PD` | in | Active-low reset / power-down; 10 kΩ pull-up to 3V3 on the module |
| 9 | `SCLK` | in | SPI clock |
| 10 | `CS` | in | Active-low chip select |
| 11 | `SDO` | out | SPI data out (MISO); 22 Ω series resistor on module |
| 12 | `ALARM` | out | Alarm / threshold-monitor output |
| 13, 14 | `GND` | — | Module ground |
| 15, 16 | `3V3` | in | Digital supply (DVDD); sets digital I/O level |

**Analog edge:**

| Pad | Signal | | Pad | Signal |
| ---:| --- | --- | ---:| --- |
| 1 | `AIN_6P` | | 9 | `AIN_2P` |
| 2 | `AIN_6GND` | | 10 | `AIN_2GND` |
| 3 | `AIN_7P` | | 11 | `AIN_3GND` |
| 4 | `AIN_7GND` | | 12 | `AIN_3P` |
| 5 | `AIN_0P` | | 13 | `AIN_4GND` |
| 6 | `AIN_0GND` | | 14 | `AIN_4P` |
| 7 | `AIN_1GND` | | 15 | `AIN_5GND` |
| 8 | `AIN_1P` | | 16 | `AIN_5P` |

> **Caution:** The P/GND ordering is **not** the same for every channel
> (e.g. `AIN_0P` comes before `AIN_0GND`, but `AIN_1GND` comes before
> `AIN_1P`). Follow the table and the silkscreen, not an assumed pattern.

In addition, four exposed GND pads on the bottom side are soldered to the
carrier board (see [Bottom GND Pads](#bottom-gnd-pads)).

## Power

| Signal | Voltage | Role |
| --- | ---: | --- |
| `5V` | 5 V | ADS8688A analog supply (AVDD) |
| `3V3` | 3.3 V | ADS8688A digital supply (DVDD) and digital I/O level |
| `GND` | 0 V | Common module ground |

All supply filtering and decoupling for the ADS8688A is on the module: the
5 V input passes through a ferrite bead to the local AVDD rail, and both AVDD
pins and DVDD have local decoupling. The ferrite bead is only a
high-frequency filter — it does **not** provide isolation, and the carrier
board is still responsible for reasonably clean, stable 5 V and 3.3 V rails.

Connect the module `GND` castellations and the bottom GND pads to a
low-impedance ground plane on the carrier board.

## Analog Inputs

Each channel exposes a pair of pins that go to the ADS8688A ground-sense
input stage:

```text
Sensor                          ADS8688A Module

Signal  ─────────────────────── AIN_xP
Sensor ground ───────────────── AIN_xGND
```

The ADC measures `AIN_xP` relative to its own `AIN_xGND`, which allows a
small difference between the remote sensor ground and the ADC's local
ground — useful in vehicles and other environments where sensor grounds and
controller grounds are not perfectly identical due to wiring resistance and
noise.

> **Important:** `AIN_xGND` is **not** the module `GND`. It is a per-channel
> analog ground-sense *input*. Do not use it as a general-purpose ground
> connection, and do not tie it to module `GND` as a substitute for wiring it
> back to the sensor ground.

Input RC filtering (1 kΩ in each leg, 10 nF differential) is already on the
module, so a typical carrier board needs no additional input components. See
[Analog Input Filter](#analog-input-filter) for details. For maximum input
voltage and range limits, refer to the ADS8688A datasheet and the configured
input range.

The 1 kΩ in the `AIN_xP` leg forms a divider with the ADC input impedance
(about 1 MΩ, 0.85–1.15 MΩ), which gives a gain error of about −0.1 %.
Calibrate it out if that matters.

## SPI Interface

| Module | Host | Driven by |
| --- | --- | --- |
| `SCLK` | SPI clock | MCU |
| `SDI` | MOSI | MCU |
| `SDO` | MISO | ADS8688A |
| `CS` | Chip select | MCU |

### Series Termination

The module includes a source-series termination resistor **only on SDO**
(22 Ω). SDO is driven by the ADS8688A, and series termination belongs close
to the driver — so this resistor is correctly located on the module.

`SCLK`, `SDI`, and `CS` are driven by the host MCU, so the module
intentionally does **not** include series resistors for them. Where
termination is needed, place it on the carrier board close to the MCU output
pins:

```text
Carrier Board                          ADS8688A Module

MCU SCLK ──[R]───────────────────────── SCLK
MCU MOSI ──[R]───────────────────────── SDI
MCU CS   ──[R]───────────────────────── CS

MCU MISO ────────────────────────[R]─── SDO
           ^                      ^
      near the MCU        on the module, near the ADC
```

Series termination is not always mandatory. Whether it is needed — and the
appropriate value — depends on trace length, driver edge rate, and board
layout, not just on the SPI clock frequency. Evaluate it for your actual
carrier design.

## Additional Control Signals

| Pin | Direction | Description |
| --- | --- | --- |
| `RST/PD` | in | Active-low reset / power-down control. Pulled up to 3V3 (10 kΩ) on the module, so it may be left open. Normally a low-speed signal; does not need the same termination consideration as SCLK. |
| `ALARM` | out | Driven by the ADS8688A (active high). Programmable high/low input-threshold monitoring; usable as an MCU interrupt/indication source. |
| `DAISY` | in | Daisy-chain data input. For a single device, or the first device of a chain, tie it to GND on the carrier (datasheet SBAS680 §8.4.1.1.5). For later devices, connect it to `SDO` of the previous device. Not connected on the module. |

See the ADS8688A datasheet for register-level behavior.

## Carrier Board Layout Recommendations

- Use a continuous ground plane under the module where possible.
- Connect the module `GND` castellations and the bottom GND pads to the
  carrier ground plane.
- Tie `DAISY` to GND unless the module is a later device in a daisy chain.
- Keep SPI traces reasonably short; place any series termination close to the
  driving device (see above).
- Route each `AIN_xP` together with its `AIN_xGND` (ideally as a pair all the
  way to the sensor), and keep analog input routing away from fast digital
  signals.
- Do not use `AIN_xGND` as a ground connection.

## KiCad Library for Carrier Boards

`integration/` holds a KiCad 10 library for using the module on a carrier
board:

- `ADS8688A_Module.kicad_sym` — schematic symbol (`A1`–`A16` analog edge,
  `D1`–`D16` digital edge, `G` bottom GND pads)
- `ADS8688A_Module.pretty/ADS8688A_Module.kicad_mod` — footprint for reflow:
  0.9 mm wide lands that reach 0.75 mm under the module and 1.0 mm outside it,
  and 3 × 3 mm lands for the bottom GND pads (paste reduced by 10 %)

The footprint origin is the centre of the analog edge. The land positions are
the same as v1.0. The Altium library of v1.0 remains in the git history.

---

# Hardware Design

This section is for understanding, modifying, or manufacturing the module.
The KiCad 10 project (`ads8688a-module.kicad_pro`, `.kicad_sch`,
`.kicad_pcb`) is the source of truth. Design decisions and their reasons are
in [`docs/design.md`](docs/design.md) (in Japanese).

![Schematic](images/schematic.png)

## Analog Input Filter

Each channel has symmetric 1 kΩ series resistance in both the positive and
ground-sense paths, with a 10 nF differential capacitor between the ADC-side
nodes:

```text
module AIN_xP ────[ 1 kΩ ]────┬──── ADS8688A AIN_xP
                              │
                            10 nF
                              │
module AIN_xGND ──[ 1 kΩ ]────┴──── ADS8688A AIN_xGND
```

The matched impedance in the P and GND legs is intentional: it follows the
ADS8688A recommendation of matching source impedance on the positive and
ground-sense paths to reduce measurement error.

As a simplified first-order differential model (1 kΩ + 1 kΩ = 2 kΩ effective
differential resistance with 10 nF):

```text
τ  ≈ 2 kΩ × 10 nF ≈ 20 µs
fc ≈ 1 / (2π × 2 kΩ × 10 nF) ≈ 8 kHz
```

This is an approximation only — it ignores the ADS8688A's internal input
network — but it gives the right order of magnitude for the installed values.
The capacitor value can be changed to suit a different signal bandwidth.

The sixteen 1 kΩ resistors are implemented as four resistor networks
(4 isolated resistors per package, convex terminals, 3.2 × 1.6 mm) to save
board area.

## Voltage Reference

The module uses the ADS8688A internal 4.096 V reference; `REFSEL` is tied to
GND for internal-reference operation. The REFIO (22 µF) and REFCAP
(1 µF + 22 µF) capacitors are on the module, placed close to the ADC with
short connections and no vias between pin and capacitor, and `REFGND` ties
directly into the common ground plane. The unused auxiliary input
(`AUX_IN`, `AUX_GND`) is tied to GND.

`REFCAP` is the reference-buffer / ADC reference decoupling node — it is
**not** an external reference output, and REFIO/REFCAP/REFGND are not exposed
to the carrier board. A carrier board normally needs no external reference
components.

## Power Supply

The 5 V input feeds AVDD through a ferrite bead (high-frequency supply
filtering only — no isolation). Each of the two ADS8688A AVDD pins has its
own local 1 µF and 100 nF decoupling, plus 10 µF on the AVDD rail. The 3.3 V
input feeds DVDD directly, with 100 nF and 10 µF at the pin.

Components (LCSC part numbers are in the schematic fields `MPN`,
`Manufacturer` and `LCSC`):

| Function | Value / Part |
| --- | --- |
| ADC | TI ADS8688AIDBTR (TSSOP-38) |
| Input resistor networks | 1 kΩ ×4 isolated, 1 %, Yageo YC164-FR-071KL |
| Input filter capacitors | 10 nF C0G 0402, Murata GRM1555C1H103JE01D |
| HF decoupling | 100 nF X7R 0402, Samsung CL05B104KB54PNC |
| Decoupling | 1 µF X5R 0402, Samsung CL05A105KA5NQNC |
| Bulk decoupling | 10 µF X5R 0805, Samsung CL21A106KAYNNNE |
| Reference capacitors | 22 µF X5R 0805, Samsung CL21A226MAQNNNE |
| Ferrite bead | 600 Ω @ 100 MHz 0402, Murata BLM15AG601SN1D |
| SDO series resistor | 22 Ω 0402, UNI-ROYAL 0402WGF220JTCE |
| RST/PD pull-up | 10 kΩ 0201, Yageo RC0201FR-0710KL |

## Grounding

The module deliberately uses **one common ground plane**. AGND, DGND, and
REFGND all connect to the same low-impedance module GND — there are no split
analog/digital ground domains, and none should be added on the carrier side
either. Return currents are managed by placement instead:

- Continuous bottom-layer GND plane, with essentially no signal routing on it
- Short local return paths and decoupling loops
- Ground vias placed near the decoupling capacitors, reference capacitors,
  and ADS8688A ground pins, plus additional stitching vias
- Physical separation of digital routing from sensitive analog/reference
  routing where practical

Again: this common module GND is a different thing from the per-channel
`AIN_xGND` inputs.

## PCB Layout

Two-layer PCB, 20.32 mm × 17.78 mm, 0.8 mm thick, ENIG, vias 0.5 / 0.2 mm
(tented):

- **Top:** components, analog, digital, power, GND pour
- **Bottom:** essentially continuous GND plane, no signal routing

Layout priorities were short REFCAP/REFIO connections, tight decoupling
loops, short analog input paths, and keeping the SDO series resistor close to
the ADS8688A.

---

# Mechanical / Carrier Integration

## Castellated Pads

The module mounts directly onto a carrier PCB via the castellated edge pads,
by reflow together with the bottom GND pads. Use the footprint in
`integration/`, or reproduce the pad positions in
[`docs/design.md`](docs/design.md) §2.

Castellations: 1.27 mm pitch, 0.65 mm plated half holes, pads 1.016 mm wide
reaching 0.75 mm into the module.

## Bottom GND Pads

Four exposed 3 × 3 mm pads on the bottom side connect to the module's bottom
GND plane. They are part of the module's ground connection: the analog edge
carries no GND, so solder them to matching lands on the carrier board (reflow
or hot air). They also give a better high-frequency return path and extra
mechanical attachment.

These pads are plain ground pads, not a thermal pad: the ADS8688A DBT
(TSSOP-38) package has no exposed PowerPAD.

---

# Manufacturing

The module uses standard single-sided SMT assembly. When ordering:

- The manufacturer must support castellated (plated half-hole) edges. The
  castellation dimensions above are chosen to meet both JLCPCB and PCBGOGO
  (hole ≥ 0.6 mm, hole-to-hole ≥ 0.55–0.6 mm). JLCPCB plates edges only with
  ENIG.
- The board is small, so it is assembled in a panel with rails; tooling holes
  and fiducials go on the rails. At JLCPCB, castellated boards can only be
  assembled with Standard PCBA (panel at least 70 × 70 mm).
- The ADS8688AIDBTR is not stocked in JLCPCB's assembly library; source it
  separately or consign it.

Gerber, drill, BOM and pick-and-place files can be exported from the KiCad
project.

# Repository Structure

```text
.
├── README.md
├── README.ja.md                    # Japanese version of this README
├── LICENSE                         # CERN-OHL-P-2.0
├── ads8688a-module.kicad_pro       # KiCad 10 project
├── ads8688a-module.kicad_sch       # Schematic
├── ads8688a-module.kicad_pcb       # PCB layout
├── ads8688a-module.kicad_dru       # Custom design rule (vias under the QR code)
├── sym-lib-table, fp-lib-table     # Project library tables
├── lib/                            # Libraries used by the module itself
│   ├── ads8688a.kicad_sym          #   ADS8688A symbol (pin 35 = ALARM)
│   └── ads8688a.pretty/            #   castellations, bottom GND pad, TSSOP-38
├── integration/                    # KiCad library for carrier boards
│   ├── ADS8688A_Module.kicad_sym
│   └── ADS8688A_Module.pretty/
├── docs/
│   └── design.md                   # Design decisions (Japanese)
└── images/
    ├── 3d_top.png, 3d_bottom.png
    ├── pattern_top.png, pattern_bottom.png
    └── schematic.png
```

# Changes from v1.0

v1.0 was designed in Altium Designer and never built. v1.1 keeps the outline,
castellation positions, pinout and bottom GND pads, and changes:

- REFIO capacitor 10 µF → 22 µF (datasheet: 10 µF min, 22 µF typ)
- `AUX_IN` / `AUX_GND` tied to GND (the datasheet requires `AUX_GND` at GND)
- 1 µF added at the second AVDD pin (pin 30)
- 10 kΩ pull-up on `RST/PD`
- Passives: 0603 → 0402 for small values, 0805 for 10 µF and 22 µF;
  convex resistor networks (the v1.0 part had little stock at JLCPCB)
- Castellation holes 0.762 → 0.65 mm, pads 1.016 → 0.75 mm into the board;
  vias 0.3 / 0.2 → 0.5 / 0.2 mm; board 0.8 mm, ENIG
- Redrawn in KiCad 10; the Altium files remain in the git history

# Applications

- Vehicle data acquisition and ECU development
- Electronic throttle control
- Sensor logging
- Embedded control systems
- General-purpose multi-channel analog measurement on Raspberry Pi / Teensy /
  custom MCU carrier boards

The ADS8688A supports up to 500 kSPS aggregate throughput; the module does
not impose a fixed sample rate of its own.

# Disclaimer

This hardware is provided for development and experimental use. It carries no
automotive (AEC-Q100/Q200) qualification and no functional-safety
certification, even where individual components may be automotive-rated. Any
use in automotive, safety-critical, or other high-reliability systems
requires independent system-level validation for the intended operating
conditions, fault conditions, and failure modes.

# License

This project is licensed under the **CERN Open Hardware Licence Version 2 –
Permissive** (CERN-OHL-P-2.0). See the [`LICENSE`](LICENSE) file for the full
text.

Not a requirement, but if you build something with this module, I'd love to
hear about it — feel free to open an issue and share what you made.
