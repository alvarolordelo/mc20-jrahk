<p align="center"><a href="README.md">Português (Brasil)</a> &nbsp; | &nbsp; <strong>English</strong></p>

<p align="center"><img src="assets/en/banner.svg" alt="MC20 — reverse engineering" width="100%"></p>

<p align="center"><strong><a href="#original-mc20">ORIGINAL MC20</a> &nbsp; / &nbsp; <a href="#reverse-engineering">REVERSE ENGINEERING</a> &nbsp; / &nbsp; <a href="#speed-limitation">SPEED LIMIT</a> &nbsp; / &nbsp; <a href="#jrahk">JRAHK</a> &nbsp; / &nbsp; <a href="#rf-module">RF MODULE</a> &nbsp; / &nbsp; <a href="#research">RESEARCH</a> &nbsp; / &nbsp; <a href="#roadmap">ROADMAP</a></strong></p>

<img src="assets/en/metas.svg" alt="3,000 W, 60 V, indicated 44 km/h and 1 kΩ internal resistor" width="100%">

*Revision 2.0 · December 8, 2026. Reported bench-test result of 44 km/h, not type approval.*

A Brazilian reverse-engineering project sharing firsthand measurements with the international Citycoco repair and research community.

> [!IMPORTANT]
> Diagnostic and documentation project. Measurements apply to the units examined. Preserve all safety systems and comply with the vehicle's legal classification and applicable speed limits. Indicated speed on a stand is not actual speed under load. Do not energize damaged circuit boards.

---

## Original MC20

<img src="assets/en/etapas/01.svg" alt="Stage 01 — Original MC20" width="100%">

Moto Chefe Citycoco MC20, rated 3,000 W and 60 V nominal; **SV-YH1.2-Mcu** PCB, code **815628**, revision **WA18**, microcontroller marked **XCM-V NR116 2134-E**. Two units were examined: a working unit and a damaged unit used for unpowered circuit tracing.

### 16-pin connector — front view, latch up

<img src="assets/en/conector-16-vias.svg" alt="16-pin connector map" width="100%">

| 1 F5 | 2 A4 | 3 ZL | 4 F3 | 5 Q | 6 5V | 7 GND | 8 TXD |
|---|---|---|---|---|---|---|---|
| 9 F2 | 10 DV | 11 K1 | 12 K2 | 13 F4 | 14 RXD | 15 C | 16 A3 |

| Pin | Marking | Wire | Status |
|---|---|---|---|
| 4 | F3 | Red/black | +5 V open circuit; global speed-limit command confirmed on the bench |
| 8 | TXD | Purple | Wire associated with the dashboard; repair reported. Speed and gear display after the repair still need confirmation. Protocol pending. |
| 11 | K1 | Blue/white | First-gear selection measured |
| 12 | K2 | Solid yellow | Third-gear selection measured; correction to v1.0 |
| 15 | C | Grey | Traced to purple alarm wire |
| 16 | A3 | Light green | Traced to blue alarm wire |

The other ten positions are unoccupied. Working numbering; rear view is mirrored.

### 8-pin connector — working silkscreen map

<img src="assets/en/mc20-conector-8-vias.svg" alt="Original MC20 8-pin connector map" width="100%">

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| YB+ | SL/F6 | L | 4.3V |
| VCC (5) | SH/SL (6) | SD (7) | GND (8) |

Check the physical silkscreen before use. GND is the reference used for measurements; other pin functions have not yet been validated. Do not confuse SL/F6 with SH/SL. No XS marking was recorded on these three connector blocks.

### 6-pin connector — Hall sensors

| HC | HA | HB |
|---|---|---|
| 5V | TDO | GND |

Measured Hall supply: 5.02 V. TDO function is unconfirmed; do not assume it is a programming port.

#### Gear selection and earlier measurements

K1/K2 were measured relative to the green wire in the separate gear-selector connector (continuity of that specific green wire to common GND was not recorded).

| Gear | K1 | K2 |
|---|---:|---:|
| 1 | 0 V | ≈5 V |
| 2 | ≈5 V | ≈5 V |
| 3 | ≈5 V | 0 V |

Active-low selection at the extreme positions. Actual speed, rotational-speed limits and current limits for each gear have not been determined.

F3 terminates in a separate red/black female connector; +5 V was measured on the working unit. The adjacent separate green male connector measured 0.3 Ω to the 8-pin block GND, including probe resistance. Physical proximity alone does not establish electrical equivalence or safe connection.

| Measurement | Working unit | Damaged unit |
|---|---|---|
| SL/F6–GND, opposite polarities | 5.136 / 3.867 MΩ | 5.280 / 3.880 MΩ |
| SL/F6–5V, opposite polarities | 5.168 / 3.914 MΩ | 5.180 / 3.822 MΩ (at 000 jumper) |
| SL/F6–GND, powered | ≈0.8 mV | — |
| L–GND, powered | 5.022 V | — |
| L–GND, opposite polarities | — | 5.343 / 3.890 MΩ |
| L–5V, opposite polarities | — | 5.313 / 3.870 MΩ |

SL/F6 continuity was recorded to both ends of the 000 jumper and an unpopulated pad. No significant change across the three gears or during brake operation; acceleration: 0.8→1.2 mV; reported transient after power-off: 16.4 mV. An earlier grounding test did not reduce indicated speed; do not repeat without validation. Historical kΩ/MΩ transcription discrepancies warrant checking the meter display. L→A/B/C/D: 3.858 / 3.845 / 3.840 / 3.860 MΩ; C–D: 10.03 kΩ (bench test points, not connector pin C). X/Y: each 0.632 V forward and OL in reverse; resistance readings of 20 kΩ and 3.86 MΩ, with their association and topology still to be checked.

---

## Reverse engineering

<img src="assets/en/etapas/02.svg" alt="Stage 02 — Reverse engineering" width="100%">

### December 3, 2026 measurements — damaged, unpowered board

HT208D multimeter; readings reported by the operator. “Signal” means the terminal identified in the column heading. Measurements were made in circuit, not on isolated components.

#### Resistance

| Black probe | Red probe | F3 | K1 | TXD |
|---|---|---:|---:|---:|
| Signal | 5V | 3.900 MΩ | 10.00 kΩ | 3.725 MΩ |
| 5V | Signal | 5.282 MΩ | 10.01 kΩ | 5.193 MΩ |
| Signal | GND | 3.890 MΩ | 12.30 kΩ | 3.724 MΩ |
| GND | Signal | 5.284 MΩ | 12.30 kΩ | 5.196 MΩ |

Across supply rails: black GND / red 5V = 2.300 kΩ; reverse polarity = 2.296 kΩ.

Between F3 and TXD: black F3 / red TXD = 14.85 MΩ; reverse = 14.54 MΩ. No direct low-resistance connection observed.

#### Diode test

| Black probe | Red probe | F3 | K1 | TXD |
|---|---|---:|---:|---:|
| Signal | GND | 1.816 V | 1.735 V | 1.745–1.746 V |
| GND | Signal | 2.309 V | 2.235 V | 2.308 V |
| 5V | Signal | 1.811 V | 1.707 V | 1.808 V |
| Signal | 5V | 2.266 V | 2.123 V | 2.255 V |

Between F3 and TXD: black TXD / red F3 = 2.762 V; reverse = 2.766 V.

#### Physical circuit tracing

- **F3:** continuity to the end of the resistor near F4; component measured 0.995 kΩ in both polarities. The opposite end was traced visually and by continuity to the uppermost lead on the side of the MCU facing the 16-pin connector. Official pin number remains unknown. Point A = resistor end connected to F3; point B = MCU lead confirmed by the operator. Orientation is relative to the reference photograph, not package pin numbering.
- MCU-side end of the resistor: red probe at that point, black GND = 5.292 MΩ; black 5V = 5.280 MΩ.
- **TXD:** resistor near A3 measured approximately 1 kΩ; reported trace to the second or third lead on the upper edge of the MCU, near the right side. Exact pin remains to be identified.
- **K1:** 10.00/10.01 kΩ to 5V; 12.30 kΩ to GND in both polarities. The approximate sum of 10 kΩ + 2.3 kΩ explains the reading and supports a resistive pull-up hypothesis. This is not an OEM schematic.
- F3 and TXD have similar electrical signatures, but that does not determine signal direction, protocol or function. The subsequent functional test establishes F3's role in this unit.

On the working unit, F3 initially measured −26 mV with power off, a stable 5.02 V when powered, and 2.5 mV after power-off. The external resistor purchased measured 9.90 kΩ (10 kΩ nominal).

<img src="assets/en/rastreio-f3.svg" alt="Partial F3 circuit and series resistor" width="100%">

---

## Speed limitation

<img src="assets/en/etapas/03.svg" alt="Stage 03 — Speed limitation" width="100%">

### Functional result — December 3, 2026

**F3 was experimentally identified as a global speed-limit command on the original MC20 WA18 controller.** The operator reported an indicated ceiling of 44 km/h in all three gear-selector positions, in a test using an external resistor of approximately 10 kΩ. Earlier unloaded-wheel tests had indicated approximately 65 km/h in first gear and 80 km/h in third gear.

| Position | Indicated limit in test |
|---|---:|
| 1st | 44 km/h |
| 2nd | 44 km/h |
| 3rd | 44 km/h |

In a subsequent test on a stand, activating the limiter while the wheel was turning reportedly produced a smooth reduction. Removing the command rapidly restored motor response. This does not establish deceleration behaviour under load or justify switching while riding.

**Evidence limitations:** speed was indicated by the dashboard; no documented GPS or dynamometer verification, thermal validation, loaded braking test, repeatability across another production batch, or type approval. The safety of a direct connection without the resistor was not documented. Keep the vehicle limited in accordance with its classification and road-use requirements. Tests of original unrestricted operation are for private, protected, supervised environments only.

---

## JRAHK

<img src="assets/en/etapas/04.svg" alt="Stage 04 — JRAHK" width="100%">

Documentation revision 1.2 — December 1, 2026. Reported label: 36/48/60/72/84 V, 45 A, High/Low Electrical Level. [Manufacturer reference: JR-CON-SN12G-OR-2500](https://jrahk.com/jr-con-sn12g-or-2500/).

#### Dedicated JRAHK maps

##### 8-pin connector — working numbering reported on November 27

<img src="assets/en/jrahk-conector-8-vias.svg" alt="JRAHK wire colour map" width="100%">

| Working pin number | Reported colour |
|---|---|
| 1 | Yellow/black |
| 2 | Orange |
| 3 | Red |
| 4 | Brown/white |
| 5 | Green/black |
| 6 | Blue |
| 7 | Green/brown |
| 8 | Black |

This records the latest wire-colour sequence reported by the owner; it is not an official pinout. Earlier maps used different colours, numbering and mirrored views. Physical orientation and individual pin functions must be confirmed before repinning. Do not treat these as equivalents of MC20 connectors.

##### Previously identified connectors and harness branches

| Branch | Wires / status |
|---|---|
| BLDC motor | Blue, green, yellow — three phases |
| Hall | Red +5 V, black GND and Hall signals; full map pending |
| Hall throttle | Red +5 V, black GND, green signal (working record; verify before connecting) |
| Self-learning | Two white wires; smooth running and correct direction confirmed in test |
| Low Brake | Yellow/black, black reference; approximately 4.5–4.78 V reported at rest |
| High Brake | Purple, as previously identified; permanent electrical compatibility unconfirmed |
| One-Line | Green/yellow suggested as a candidate; protocol/direction unvalidated |

The MC20 motor ran with the JRAHK after self-learning. Dashboard and alarm integration have not been validated. Do not interconnect communication outputs or apply 12 V to the Low Brake input. Preserve brake-triggered traction cutoff.

#### Outstanding checks

Confirm front/rear orientation, occupancy, colours and continuity of the 8-pin connector; compare the manufacturer diagram with the actual unit. Do not assign functions to the eight positions on colour alone. The earlier MC20/JRAHK equivalence map is not an authorized wiring plan.

**Additional history:** a short circuit occurred in the alarm branch on November 29; the integrity of the JRAHK remains unverified. Adaptation stopped after the incident. The initial successful motor test does not establish its present condition. Original 12 V dashboard reported; protocol and supply must be validated independently.

---

### New controller — KeAiYa-MX-12GC

Separate from the old JRAHK and original MC20. Label: 36/48/60/72/84 V nominal, 31–95 V input, 40–50 A bus, 90–140 A phase; not measured values. [Scans of the manual supplied with this unit](README.md#manual-keaiya-mx-12gc) · [Connector A and Portuguese documentation](README.md#keaiya-mx-12gc).

#### Connector B — 16 pins

<img src="controladoras/keaiya-mx-12gc/conector-16-vias.svg" alt="KeAiYa-MX-12GC connector B front view, latch up" width="100%">

| Pin | Observed colour | Function / candidate | Evidence |
|---|---|---|---|
| 1 | Brown | Phase Meter | Manual — matching colour; unvalidated |
| 2 | Black | Possible GND; branch unknown | Hypothesis — unvalidated |
| 3 | Blue/white | Constant Speed Cruise Control | Manual — matching colour; unvalidated |
| 4 | Pink | Shift Three-speed Gear — High | Manual — matching colour; unvalidated |
| 5 | Grey | Shift Three-speed Gear — Low | Manual — matching colour; unvalidated |
| 6 | Empty | Unoccupied | Empty — observed |
| 7 | Black | Possible GND; branch unknown | Hypothesis — unvalidated |
| 8 | Red/white | Accelerator Handle — Supply | Manual — matching colour; unvalidated |
| 9 | Orange | Possible Electric Door Lock | Hypothesis — unvalidated |
| 10 | Yellow/green | Multiple Data Meter | Manual — matching colour; unvalidated |
| 11 | Blue/grey | Unidentified; not Blue/Green | Pending — no exact match |
| 12 | Purple | High-level Brake | Manual — matching colour; unvalidated |
| 13 | Blue/black | Reverse Gear | Manual — matching colour; unvalidated |
| 14 | White | Possible Intelligent Recognition; pair unverified | Hypothesis — unvalidated |
| 15 | White/green | Unidentified; not Green/White | Pending — no exact match |
| 16 | Empty | Unoccupied | Empty — observed |

16/16 physical positions recorded (14 populated, 2 empty); eight manual colour matches, four hypotheses, two unresolved wires; zero electrically validated functions. Source: the Jiangsu Wuxi Bull Technology manual supplied with the project's KeAiYa-MX-12GC and the colours reported by the owner on December 13, 2026. The [four scans shared by the owner](controladoras/keaiya-mx-12gc/manual) are available in the repository. Pin 10 is a data output; protocol and amplitude unknown. Pin 12: 12 V is a manual example only. Pins 2/7 have no verified ground continuity; B9 may be ignition but the A2 branch already has that assignment. B11 Blue/Grey is not Blue/Green (Hall Meter); B15 White/Green is not Green/White (throttle signal). A single white wire does not establish a self-learning pair. Do not repin or energize from this map.

Connector A: 8/8 colours recorded, electrical validation pending. Connector C: 0/6, pending; outside current scope. [Connector B CSV](controladoras/keaiya-mx-12gc/pinagem-16-vias.csv).

---

## RF module

<img src="assets/en/etapas/05.svg" alt="Stage 05 — RF module" width="100%">

<img src="assets/en/conector-5-vias.svg" alt="RF module five-terminal map" width="100%">

### LYX-KZ011A / S-DH237 — RF relay

Module identified from photographs and video supplied by the operator. Songle SRD-12VDC-SL-C relay, 12 V coil, RF remote control. Five terminals, according to the front-view reference photograph and rear-board markings.

| Terminal | Marking | Wire colour in reference photo | Function |
|---|---|---|---|
| 1 | NC | Green | Normally closed contact |
| 2 | COM | Black | Common |
| 3 | NO | Red | Normally open contact |
| 4 | +V | Red | Positive 12 V supply |
| 5 | −V | Black | Supply return |

The first three terminals are contacts, not logic inputs. Verify their order against the actual unit's silkscreen before making any connection. The module has OUTSET, 1=M, 2=T and 3=L markings. The reference video shows programming modes and configuration clearing; clearing does not constitute an operational reset. State retention after power interruption remains unconfirmed.

| Video timestamp | Identified content |
|---|---|
| 00:35–00:40 | Supply and COM/NO demonstration |
| 01:00 | Pulse mode |
| 01:13 | A/B parallel mode |
| 01:24 | Standard mode |
| 01:38 | Timed mode |
| 01:52 / 02:10 | Modes 5 and 6; details pending |
| 02:37 | Configuration clearing |

**Scope:** module identification and independent bench testing. No approved RF integration on the MC20. Do not use headlights, brakes, gear selectors or other safety controls to conceal or deactivate speed limiters during road use. K2 is a 5 V logic input, not a 12 V power source. Preserve original lighting and harness. The 8-pin VCC voltage and current capacity have not yet been verified.

---

## Research

<img src="assets/en/etapas/06.svg" alt="Stage 06 — Research" width="100%">

Three phases of documentary and audiovisual investigation preceded the December 3 physical test. The Russian evidence guided the F3 investigation; the result on the examined unit comes from the operator's test, not an assumed equivalence between boards.

- White Siberia LKY-MTD12-1.2: F3 = software speed limitation; separate LCD terminal; L = startup selection. ZL, F3, Q, 5V and GND appear in the same relative order. **Different revision**, comparative evidence predating the WA18 functional test. [Official schematic](https://white-siberia.ru/upload/iblock/1e4/zsv8yuib1khrrv260otamj4wwv52x6jx.pdf).
- [Electrotransport, post #2413](https://electrotransport.ru/index.php?topic=16367.2412): 29 of 30 markings match by block (DV/DY differs); other forum photographs show a different physical layout. SL/F6 as speed limit and L as power limit are the author's conjectures; F3 is also described as one-wire communication on another variant.
- [SHB0768F](https://www.monorim.it/en/esc-controllers/1873-brushless-sine-wave-motor-controller-kit-48v-84v-50a-3000w-throttle-display.html): F3 LCD, L low-level brake, K1/K2 gears, C wheel, A3 anti-theft, according to a commercial listing for a different board.
- Mangosteen M1S-45: type-approval dossier e9*168/2013*11759*02 and IDIADA test CN21030714 report cutoff at 530 rpm and 45 km/h; M1S-25, 280 rpm and 25 km/h. Do not transfer RPM settings without measuring wheel circumference and calibrating.
- [CN200983567Y](https://patents.google.com/patent/CN200983567Y/zh): analogue example using Hall frequency and a potentiometer. [CN102874371A](https://patents.google.com/patent/CN102874371A/zh): persistent serial configuration. Neither identified on the WA18.
- Audiovisual investigation: [Fanco 37 km/h](https://www.youtube.com/watch?v=GqNc_pe5IlA), [Fanco 45 km/h](https://www.youtube.com/watch?v=Ywxrx5FVAhk), [Rooder](https://www.youtube.com/watch?v=vbg0dIKmBh4), [Citycoco Harley](https://www.youtube.com/watch?v=9-sEkvzkKP8), [Moto Chefe X12](https://www.youtube.com/watch?v=yMSEUiba6Ak), [White Siberia Trike](https://www.youtube.com/watch?v=Y8iCCSg9buU). Descriptions/previews were consulted; playable YouTube frames were unavailable. Actual Rutube frames and the Bilibili preview did not identify the WA18.
- Candidate manufacturers: [Wuxi Xincheng](https://www.xcmmcu.com/) and [Taizhou Chifeng](https://www.tzchifeng.com/). No exact link established. XCM-K/SH79F1611U and Renesas 78K0R are conflicting comparative hypotheses; the [experimental programming tool](https://github.com/stancecoke/Parameter-Setting-Tool-for-EBike-Controller) has not been validated for NR116.

---

## Roadmap

<img src="assets/en/etapas/07.svg" alt="Stage 07 — Roadmap" width="100%">

| Stage | Status |
|---|---|
| MC20 16-, 8- and 6-pin maps | Recorded; unconfirmed functions identified |
| K1/K2 | Gear selection confirmed |
| F3 | Indicated 44 km/h limit observed on bench |
| F3 tracing | 995 Ω resistor and physical MCU lead confirmed by operator |
| TXD tracing | ~1 kΩ resistor; exact pin and protocol pending |
| JRAHK | Initial motor test completed; post-short integrity pending |
| RF module | Identified; independent testing and safety validation pending |
| Speed-limit validation | Repeatability, actual speed and loaded behaviour pending |
| OEM and MCU | Original datasheet and schematic not yet found |

- [x] Consolidate measurements, maps and comparative research.
- [x] Record F3's functional discovery and physical trace.
- [ ] Confirm actual speed, repeatability, braking and loaded behaviour in an appropriate test environment.
- [ ] Confirm L, SL/F6 and SH/SL functions and VCC voltage/capacity.
- [ ] Validate JRAHK integrity and dashboard communication.
- [ ] Evaluate RF module on an independent bench only.

**Supplementary files:** [Pinout CSV (English)](docs/pinout.en.csv) · [Measurement CSV (English)](docs/measurements-2026-12-03.en.csv) · [Test plan (English)](docs/test-plan.en.md) · [Changelog (English)](CHANGELOG.en.md). All core content and diagrams appear on this page; separate files preserve the original controller-specific organization.

---

<p align="center"><strong>MC20 · REVERSE ENGINEERING</strong><br>Bench documentation · Goiânia, Brazil</p>
