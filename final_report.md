# Vayu Quadcopter Controller PCB — Final Fabrication Readiness Report

**Document:** `final_report.md` — final, comprehensive technical report for the Vayu brushed-quadcopter flight-controller PCB
**Project:** Vayu (Cherry Blossom project `jh703hvsrv5k15rtcqernwywss8mv72p`)
**Link:** https://www.trycherryblossom.com/app/p/jh703hvsrv5k15rtcqernwywss8mv72p
**Board:** 72.5 × 48.5 mm, 1.6 mm thick, 2 copper layers, 30 placed parts
**Status:** Fabrication-ready per Cherry Blossom design-rule checks — `run_checks` returns **"All checks pass."** (0 errors, 0 warnings, 0 unrouted nets, 0 unconnected pins). Design-level confirmations listed in Section 7.3 remain open before ordering.

---

## 1. Project Executive Summary

Vayu is the flight-controller PCB for a brushed quadcopter. The board takes power from a single battery, steps the battery voltage up to a regulated 5 V rail with a boost converter, runs an ESP32 module as the flight controller, reads attitude from an MPU-6500 IMU over I²C, and switches four brushed motors on and off through four independent low-side N-MOSFET channels.

Primary design objectives:

- **Flight-ready power architecture** — one battery input, a switched motor rail, and a regulated 5 V boost output that powers the ESP32 and an external 5 V header.
- **Four independent brushed-motor channels** — each motor driven by a low-side SI2300 MOSFET with a flyback Schottky diode and a 10 kΩ gate pulldown, PWM-capable from the ESP32.
- **Balanced mechanical layout** — motor connectors at the four board-edge corners so motor wires run straight out; each motor's driver cluster beside its socket; the ESP32 centred on the board for weight balance; the IMU socket beside it.
- **Fixed footprint, unchanged bill of materials** — board size kept at 72.5 × 48.5 mm; no components added or removed; free positions snapped to a 0.5 mm grid.
- **Clean fabrication handoff** — zero DRC errors, zero unrouted connections, zero unconnected pins, ground pours on both layers with stitching vias.

---

## 2. Design Evolution & Methodology

The development ran in four chronological phases. Restore points exist in the Cherry Blossom version history for every major step.

### 2.1 Phase 1 — KiCad import and baseline audit

The schematic and a partly routed PCB were imported from KiCad files. The original board carried 30 footprints, 173 track segments, 91 vias and 2 copper zones. Baseline checks found **34 open connections**, **one motor connector (M1) off the board** past the left edge, and **traces running past the board edge** on the left, right and bottom. Checkpoint saved as `mx73944v8c6r7vh7kvd74mm53n8mxefc` ("Before routing – original upload state").

### 2.2 Phase 2 — Re-layout to the requested structure

Per the layout directive the board size was kept unchanged and free positions were snapped to a 0.5 mm grid (positions ending in .75/.68 etc. pulled to .5 or .0). The four motor connectors M0–M3 were placed on the four board-edge corners so each motor wires straight to its socket; each channel's MOSFET, flyback diode and gate resistor were placed beside its socket on the inside edge; the ESP32 headers J1/J2 were centred horizontally and vertically for weight balance; the MPU socket J3 was placed beside the ESP32 centre. Because the automatic nearest-spot search was blocked by old copper, the drivers were placed at explicit 0.5 mm-grid coordinates, then nudged off courtyard overlaps, and the unlocked power section was laid out automatically around the locked parts (courtyards cover 26 % of board area). Checkpoint `mx73ay9v62s36bc6n52252epjh8mwhwz` ("Before re-placement – motors on edge, ESP32 centred").

### 2.3 Phase 3 — Schematic bug fixes (gate drive and power rail)

Review of the netlist found three schematic-level defects that the PCB alone could not fix, all corrected in the schematic:

1. **Motor 0 and motor 3 gates were not driven.** The M0_G and M3_G gate nets reached only their MOSFET gate and pulldown resistor; nothing from the ESP32 header touched them. Fix: connected **J2.4 → M0_G** and **J2.6 → M3_G** (free header pins). M1_G already on J2.3 and M2_G on J2.5 were confirmed.
2. **ESP32 VIN was on the battery net.** J2.1 sat on VIN (battery), not the 5 V boost output. Fix: detached J2.1 from VIN and connected it to **VOUT** (5 V boost output), so the module is powered from the regulated rail.
3. **Unused header pins.** J1.3 was left unconnected; it is now **marked no-connect**. J2.4 (previously floating) became M0_G as part of fix 1.

Checkpoint `mx7d2nvx8z90nkjzk9c9x7sa8x8mwad3` ("Final routed – before schematic fixes").

### 2.4 Phase 4 — Final routing and verification

After the schematic changes the PCB showed one stale short (VOUT–VIN at (−21.04, 18.175) mm) and three unrouted connections (VOUT J2.1→Cout1.1, M0_G J2.4→R5.1, M3_G J2.6→R8.1). The board was re-routed in one full pass: **cleared 57 traces and 14 vias, routed 41 connections with 62 traces and 17 vias**; the GND pours and stitching grid were re-laid. Final state: **62 traces, 108 vias (including stitching), 2 pours**. `run_checks` returns "All checks pass." and the visual board check reports no problems.

---

## 3. System Architecture (Functional Block Breakdown)

The schematic is organised into five blocks: **ESP32**, **POWER SUPPLY**, **5V BOOST**, **MOTOR DRIVERS** and **MPU**.

```
            BATTERY
               |
      +--------+---------+
      |                  |
    [J5] BAT_POS      [Jbat] VIN
      |                  |
    [SW1] slide         +------------> 5 V BOOST (U1, L1, D5, Cin1, Cout1)
      |                 |                    |
    SW_POS              |                 VOUT (5 V)
      |                 |                    |
      +--> motors M0-M3 |         +----------+----------+
      +--> diodes K     |         |                     |
      +--> C1 470uF     |       [Jout] 5V out      ESP32 VIN (J2 pin 1)
      +--> J4 pin 1     |         |                     |
                         |    +----v-----+   I2C SDA/SCL   +-----------+
                         |    |  ESP32   |<--------------->| MPU-6500 |
                         |    | J1, J2   |                 |    J3    |
                         |    +----+-----+                 +-----------+
                         |         |
         gate signals M0_G(J2.4) M1_G(J2.3) M2_G(J2.5) M3_G(J2.6)
                         |         |         |         |
                      [Q1+D1+R5][Q2+D2+R6][Q3+D3+R7][Q4+D4+R8]
                         |         |         |         |
                        M0        M1        M2        M3
```

### 3.1 Power Management

**Battery input handling.** Battery positive enters through **J5** (1×2 header, pin 1 BAT_POS, pin 2 GND) into **SW1**, an SPDT slide switch (EG1218 footprint). SW1 pin 1 = BAT_POS, common pin C = **SW_POS**, pin 3 unused (no-connect). Sliding the switch on connects the battery to the switched motor rail. **SW_POS** feeds all four motor connectors (pin 1), all four flyback-diode cathodes, the bulk capacitor **C1** (470 µF, 10 V electrolytic, d6.3 mm, + on SW_POS / − on GND) and **J4 pin 1** (1×4 header: pin 1 SW_POS, pin 2 GND, pin 3 VIN, pin 4 GND). A second battery input, **Jbat** (1×2 header, pin 1 VIN, pin 2 GND), feeds the boost converter directly and is not switched — see Section 7.2.

**5 V boost converter subsystem (U1, L1, D5, Cin1, Cout1, Jbat, Jout).**

- **U1 = ME2108A50PG** (Microne, SOT-89, LCSC C236798), a 5.0 V boost (step-up) controller; the A50 suffix is the 5.0 V output version. Pins: 1 Vss = GND, 2 Vout = **VOUT**, 3 Lx = switch node **LX**. Datasheet (from part properties): https://datasheet.lcsc.com/datasheet/pdf/72a54aad406af79da14edf3a554c81fe.pdf?productCode=C236798
- **L1** 47 µH (0805) between **VIN** (pin 1) and **LX** (pin 2) — the boost inductor; energy builds in it while U1 holds LX low.
- **D5** 1N5819 Schottky (SMA), anode on **LX**, cathode on **VOUT** — output rectifier; when U1 releases LX the inductor drives current through D5 into the output.
- **Cin1** 10 µF (0603) VIN→GND — input decoupling.
- **Cout1** 47 µF, 16 V electrolytic (d5 mm) VOUT(+)→GND(−) — output filter, holds VOUT steady between pulses.
- **Jbat** battery input for the block (VIN/GND); **Jout** 1×2 header gives the 5 V rail externally (pin 1 VOUT, pin 2 GND).

**Voltage regulation summary.** Battery (BAT_POS/SW_POS/VIN) is unregulated battery voltage; VOUT is regulated 5.0 V from the boost; the ESP32 module's own regulator derives **3V3** (3.3 V) which leaves the module on **J1 pin 1** to supply the IMU. Net widths reflect current: BAT_POS and SW_POS 1.0 mm, VIN 0.5 mm, motor drive nets 0.75 mm.

### 3.2 Control Logic (ESP32 module integration)

The ESP32 module plugs into two 1×15 female headers **J1** and **J2** (pinrow15_female), spaced 25.4 mm apart centre-to-centre (fixed by the module). Header pin assignments (verified in the netlist):

| Header | Pin | Net | Function |
|---|---|---|---|
| J1 | 1 | 3V3 | Module 3.3 V output → IMU supply |
| J1 | 2 | GND | Ground |
| J1 | 3 | — | **No-connect (marked)** |
| J1 | 11 | IMU_SDA | I²C data to IMU |
| J1 | 14 | IMU_SCL | I²C clock to IMU |
| J1 | 4–10, 12, 13, 15 | — | Unused (no-connect) |
| J2 | 1 | **VOUT** | **ESP32 module supply (5 V from boost)** |
| J2 | 2 | GND | Ground |
| J2 | 3 | M1_G | Motor 1 gate |
| J2 | 4 | **M0_G** | Motor 0 gate (fix: was undriven) |
| J2 | 5 | M2_G | Motor 2 gate |
| J2 | 6 | **M3_G** | Motor 3 gate (fix: was undriven) |
| J2 | 7–15 | — | Unused (no-connect) |

Power distribution: VOUT (5 V) → J2.1 module VIN; module 3V3 → J1.1 → J3.1 IMU; GND common return poured on both layers. The module drives all four gate nets directly from J2 pins 3–6.

### 3.3 Motor Drive System (four low-side N-MOSFET channels)

Each brushed motor channel is identical: motor connector (pin 1 SW_POS supply, pin 2 drain node), low-side **SI2300** N-MOSFET (SOT-23), **SS14** Schottky flyback diode (SMA), and a **10 kΩ** gate pulldown (0603).

| Channel | Motor | MOSFET | Diode | Pulldown | Gate net (from ESP32) | Corner |
|---|---|---|---|---|---|---|
| 0 | M0 | Q1 | D1 | R5 | M0_G = J2.4 | top-left |
| 1 | M1 | Q2 | D2 | R6 | M1_G = J2.3 | bottom-left |
| 2 | M2 | Q3 | D3 | R7 | M2_G = J2.5 | bottom-right |
| 3 | M3 | Q4 | D4 | R8 | M3_G = J2.6 | top-right |

**Gate drive logic.** The ESP32 GPIO drives the MOSFET gate through the header. Gate net members (verified): M0_G = {J2.4, Q1.G, R5.1}, M1_G = {J2.3, Q2.G, R6.1}, M2_G = {J2.5, Q3.G, R7.1}, M3_G = {J2.6, Q4.G, R8.1}. The 10 kΩ pulldown (R5–R8) from gate to GND holds the MOSFET off whenever the ESP32 pin floats (reset, boot, unconfigured GPIO), preventing accidental motor turn-on.

**Flyback protection.** Each Schottky diode's anode sits on the drain node M*_DRIVE and cathode on SW_POS (e.g. D1: A = M0_DRIVE, K = SW_POS). When the MOSFET turns off, the brushed motor's inductive kick is clamped back to the supply rail instead of the MOSFET drain. D1–D4 are SS14 fast Schottky diodes for low forward drop.

**Channel operation.** Motor on: gate high → MOSFET saturates, drain pulled to GND, current flows SW_POS → motor → MOSFET → GND. Motor off: gate low/floating → pulldown holds gate at GND → MOSFET off → motor current decays through the flyback diode. Speed control is PWM on the gate pin from firmware (duty cycle set in software; the board imposes no duty limit).

### 3.4 Sensor Interface (MPU-6500)

The MPU-6500 IMU plugs into **J3**, a 1×8 female socket (pinrow8_female) rotated 90°, placed middle-right beside the ESP32 centre. Pinout: 1 = 3V3 (supply from module J1.1), 2 = GND, 3 = IMU_SCL, 4 = IMU_SDA, 5/6/8 unused (no-connect), 7 = GND. The I²C bus runs J1.11 (SDA) ↔ J3.4 and J1.14 (SCL) ↔ J3.3, with pull-ups assumed on the IMU module.

---

## 4. Comprehensive Component Inventory

All 30 placed parts. PCB coordinates in millimetres (board frame x −40…32.5, y −18.5…30); rotation 0° unless noted; side top unless noted.

### 4.1 Connectors and sockets

| Ref | Part | Footprint | PCB (x, y) | Rot | Pins / function |
|---|---|---|---|---|---|
| J1 | 1×15 female header | pinrow15_female | (−3.5, −7.0) | 0 | ESP32 row 1: 3V3(1), GND(2), NC(3), IMU_SDA(11), IMU_SCL(14) |
| J2 | 1×15 female header | pinrow15_female | (−3.5, 18.4) | 0 | ESP32 row 2: VOUT(1), GND(2), M1_G(3), M0_G(4), M2_G(5), M3_G(6) |
| J3 | 1×8 female socket | pinrow8_female | (21.5, 5.5) | 90 | MPU-6500 socket: 3V3(1), GND(2,7), IMU_SCL(3), IMU_SDA(4) |
| J4 | 1×4 header | pinrow4 | (−32.9, 8.0) | 0 | Rail breakout: SW_POS(1), GND(2), VIN(3), GND(4) |
| J5 | 1×2 header | pinrow2 | (3.9, 6.8) | 90 | Battery in: BAT_POS(1), GND(2) |
| Jbat | 1×2 header | pinrow2 | (−31.4, 0.5) | 90 | Boost battery in: VIN(1), GND(2) |
| Jout | 1×2 header | pinrow2 | (−5.5, 0.7) | 90 | 5 V out: VOUT(1), GND(2) |
| M0 | motor connector | pinrow2 | (−37.5, 25.0) | 90 | Motor 0: SW_POS(1), M0_DRIVE(2) |
| M1 | motor connector | pinrow2 | (−37.5, −15.0) | 90 | Motor 1: SW_POS(1), M1_DRIVE(2) |
| M2 | motor connector | pinrow2 | (29.5, −15.0) | 90 | Motor 2: SW_POS(1), M2_DRIVE(2) |
| M3 | motor connector | pinrow2 | (29.5, 25.0) | 90 | Motor 3: SW_POS(1), M3_DRIVE(2) |

### 4.2 Active components

| Ref | Part | Value | Footprint | PCB (x, y) | Rot | Electrical function |
|---|---|---|---|---|---|---|
| U1 | ME2108A50PG boost controller (Microne) | 5.0 V out | sot89_c236798 | (−12.3, 7.2) | 0 | Steps battery VIN up to regulated 5.0 V; pins Vss=GND, Vout=VOUT, Lx=LX |
| Q1 | N-MOSFET SI2300 | SI2300 | sot23 | (−26.1, 27.1) | 180 | Low-side switch motor 0: G=M0_G, S=GND, D=M0_DRIVE |
| Q2 | N-MOSFET SI2300 | SI2300 | sot23 | (−25.5, −15.0) | 0 | Low-side switch motor 1: G=M1_G, S=GND, D=M1_DRIVE |
| Q3 | N-MOSFET SI2300 | SI2300 | sot23 | (18.0, −14.5) | 180 | Low-side switch motor 2: G=M2_G, S=GND, D=M2_DRIVE |
| Q4 | N-MOSFET SI2300 | SI2300 | sot23 | (17.8, 25.5) | 180 | Low-side switch motor 3: G=M3_G, S=GND, D=M3_DRIVE |

### 4.3 Diodes

| Ref | Part | Footprint | PCB (x, y) | Anode | Cathode | Function |
|---|---|---|---|---|---|---|
| D1 | SS14 Schottky | sma | (−31.9, 25.5) | M0_DRIVE | SW_POS | Motor 0 flyback clamp |
| D2 | SS14 Schottky | sma | (−31.5, −15.0) | M1_DRIVE | SW_POS | Motor 1 flyback clamp |
| D3 | SS14 Schottky | sma | (23.9, −14.5) | M2_DRIVE | SW_POS | Motor 2 flyback clamp |
| D4 | SS14 Schottky | sma | (23.6, 25.5) | M3_DRIVE | SW_POS | Motor 3 flyback clamp |
| D5 | 1N5819 Schottky | sma | (−3.9, 8.1) | LX | VOUT | Boost output rectifier |

### 4.4 Resistors (gate pulldowns)

| Ref | Value | Footprint | PCB (x, y) | Connection | Function |
|---|---|---|---|---|---|
| R5 | 10 kΩ | 0603 | (−23.0, 27.1) | M0_G → GND | Hold Q1 gate off when undriven |
| R6 | 10 kΩ | 0603 | (−25.0, −12.0) | M1_G → GND | Hold Q2 gate off |
| R7 | 10 kΩ | 0603 | (17.5, −11.0) | M2_G → GND | Hold Q3 gate off |
| R8 | 10 kΩ | 0603 | (15.5, 22.5) | M3_G → GND | Hold Q4 gate off |

### 4.5 Capacitors and inductors

| Ref | Value | Footprint | PCB (x, y) | Connection | Function |
|---|---|---|---|---|---|
| C1 | 470 µF 10 V | electrolytic d6.3 | (−34.1, 15.8) | SW_POS(+)→GND(−) | Motor-rail bulk reservoir for surge current |
| Cin1 | 10 µF | 0603 | (−13.6, 13.2) | VIN→GND | Boost input decoupling |
| Cout1 | 47 µF 16 V | electrolytic d5 | (−21.1, 6.8) | VOUT(+)→GND(−) | Boost output filter |
| L1 | 47 µH | 0805 | (−13.2, 1.1) | VIN(1)→LX(2) | Boost inductor |

### 4.6 Switch

| Ref | Part | Footprint | PCB (x, y) | Pins | Function |
|---|---|---|---|---|---|
| SW1 | SPDT slide switch | eg1218 | (−13.7, 26.2) | 1=BAT_POS, C=SW_POS, 3=unused NC | Battery on/off for motor rail |

---

## 5. Technical Specifications

| Item | Specification |
|---|---|
| Board size | 72.5 × 48.5 mm (3516 mm²); x −40…32.5 mm, y −18.5…30 mm |
| Board thickness | 1.6 mm |
| Copper layers | 2 (top, bottom); all parts top side |
| Copper pours | 2 GND pours (top + bottom), same net, stitching via grid between layers |
| Stitching | GND stitching vias tying top and bottom pours (included in via count) |
| Design-rule capability | Standard fab capability |
| Default trace width | 0.25 mm (minimum 0.15 mm; preferred widths 0.15 / 0.25 / 0.40 / 0.75 / 1.00 mm) |
| Clearance | 0.20 mm; edge clearance 0.40 mm; hole clearance 0.25 mm |
| Pour clearance | 0.30 mm |
| Via type | Through vias only (no blind/buried/micro); diameter 0.6 mm, drill 0.3 mm; minimum drill 0.2 mm; minimum annular ring 0.13 mm; vias tented; via-in-pad not allowed |
| Thermal relief | Through-hole pads (relief-tht) |
| Net widths | BAT_POS 1.0 mm; SW_POS 1.0 mm; M0/M1/M2/M3_DRIVE 0.75 mm; VIN 0.5 mm; all other nets default 0.25 mm |
| Routing result | 62 traces, 108 vias (including stitching), 2 pours; 41 connections routed in the final pass |
| Silkscreen | F.SilkS texts present; no silkscreen over pads (0 violations) |
| Parts placed | 30 of 30; 0 off board; 0 overlaps; courtyards ≈26 % of board area |

**Net list (routed lengths from the project netlist):**

| Net | Pins | Routed length (mm) | Function |
|---|---|---|---|
| GND | C1.2, Cin1.2, Cout1.2, J1.2, J2.2, J3.2, J3.7, J4.2, J4.4, J5.2, Jbat.2, Jout.2, Q1.2–Q4.2, R5.2–R8.2, U1.1 | 167.0 | Common ground, poured both layers |
| SW_POS | C1.1, D1.2–D4.2, J4.1, M0.1–M3.1, SW1.C | 177.3 | Switched battery rail to motors/diodes/C1 |
| BAT_POS | J5.1, SW1.1 | 47.5 | Battery positive to switch |
| VIN | Cin1.1, J4.3, Jbat.1, L1.1 | 44.9 | Battery to boost input (ESP32 no longer on this net) |
| VOUT | Cout1.1, D5.K, J2.1, Jout.1, U1.Vout | 45.5 | 5 V boost output; ESP32 VIN on J2.1 |
| LX | D5.A, L1.2, U1.Lx | 15.1 | Boost switch node |
| 3V3 | J1.1, J3.1 | 47.7 | Module 3.3 V to IMU |
| IMU_SDA | J1.11, J3.4 | 22.1 | I²C data |
| IMU_SCL | J1.14, J3.3 | 13.3 | I²C clock |
| M0_DRIVE | D1.A, M0.2, Q1.D | 11.1 | Motor 0 low side |
| M1_DRIVE | D2.A, M1.2, Q2.D | 16.7 | Motor 1 low side |
| M2_DRIVE | D3.A, M2.2, Q3.D | 17.2 | Motor 2 low side |
| M3_DRIVE | D4.A, M3.2, Q4.D | 15.4 | Motor 3 low side |
| M0_G | J2.4, Q1.G, R5.1 | 14.5 | Motor 0 gate (ESP32-driven) |
| M1_G | J2.3, Q2.G, R6.1 | 38.6 | Motor 1 gate |
| M2_G | J2.5, Q3.G, R7.1 | 48.1 | Motor 2 gate |
| M3_G | J2.6, Q4.G, R8.1 | 30.0 | Motor 3 gate (ESP32-driven) |

---

## 6. Verification & Validation Results

Final DRC status — `run_checks` returns **"All checks pass."** with the project check summary:

| Check | Result |
|---|---|
| Unconnected pins | **0** (J1.3 correctly marked no-connect; all other unused header pins no-connect flagged) |
| Electrical warnings | 0 |
| PCB errors | **0** |
| PCB warnings | **0** |
| Parts unplaced on PCB | 0 |
| Parts placed | 30 of 30 |
| Parts off board | 0 |
| Overlapping parts | 0 |
| Unrouted connections | **0** |
| Shorts | 0 |
| Clearance violations | 0 |
| Edge clearance violations | 0 |
| Silkscreen over pads | 0 |
| Visual board check | no problems found (62 traces, 108 vias, 2 pours) |

Routing density: **62 traces, 108 vias (including stitching), 2 copper pours**; final re-route cleared 57 traces + 14 vias and routed 41 connections with 62 traces + 17 vias; pour stitching re-laid (144 stitching positions placed on the new layout, grid re-stitched around moved pads).

**Confirmation of resolved issues (schematic-to-PCB integrity):**

- **M0_G / M3_G gate drive.** Netlist: M0_G = {J2.4, Q1.G, R5.1}, M3_G = {J2.6, Q4.G, R8.1}. Schematic wires run J2.4 → M0_G label and J2.6 → M3_G label into the MOTOR DRIVERS block. PCB copper confirms routed traces: M0_G top-layer trace from J2.4 pad (−13.66, 18.4) to R5.1/Q1.G region (−23.02, 26.2); M3_G top-layer trace from J2.6 pad (−8.58, 18.4) via (−4.6, 22.15) to R8.1 (14.68, 22.5) and Q4.G (18.89, 24.55). M1_G (J2.3 → Q2/R6, top+bottom with via) and M2_G (J2.5 → Q3/R7, bottom+top with via) also routed. No shorts or clearance violations: DRC clean.
- **ESP32 VIN power rail.** J2.1 moved from VIN to **VOUT**: netlist VOUT = {Cout1.1, D5.K, J2.1, Jout.1, U1.Vout}; VIN = {Cin1.1, J4.3, Jbat.1, L1.1} with J2.1 removed. PCB copper: bottom-layer VOUT trace from J2.1 pad (−21.28, 18.4) down to Cout1.1 (−22.09, 6.75), plus top-layer VOUT traces joining U1.Vout (−12.80, 7.22), D5.K and Jout.1. No VIN copper reaches J2 any more; the stale VOUT–VIN short at (−21.04, 18.175) was cleared by the final re-route and does not reappear (DRC 0 shorts).
- **J1.3 no-connect.** Marked no-connect in the schematic; unconnected-pins count is 0.
- **M1 off-board / edge traces / 34 open connections** from the baseline: all resolved by re-placement and full re-route (0 off board, 0 edge violations, 0 unrouted).

**Layout ergonomics (Phase 1 audit):** motor connectors M0 (−37.5, 25) top-left, M1 (−37.5, −15) bottom-left, M2 (29.5, −15) bottom-right, M3 (29.5, 25) top-right — all on the board edges at the four corners, pins toward the edge, within edge clearance (0 violations). Each driver cluster sits inside its corner beside its socket: channel 0 D1 (−31.9, 25.5) / Q1 (−26.1, 27.1) / R5 (−23.0, 27.1); channel 1 D2 (−31.5, −15.0) / Q2 (−25.5, −15.0) / R6 (−25.0, −12.0); channel 2 D3 (23.9, −14.5) / Q3 (18.0, −14.5) / R7 (17.5, −11.0); channel 3 D4 (23.6, 25.5) / Q4 (17.8, 25.5) / R8 (15.5, 22.5). Placement tool reported courtyard-limited pad gaps of ≈0.76–1.9 mm between the driver parts of each cluster (e.g. D1 1.60 mm from M0 pin 2, the closest clear spot its courtyard allows; Q1 0.88 mm from D1.K; R5 0.76 mm from Q1.G). ESP32 headers J1 (−3.5, −7.0) and J2 (−3.5, 18.4) are centred: header pair midpoint y = 5.7 mm against board centre y = 5.75 mm, x = −3.5 mm against centre x = −3.75 mm; the 25.4 mm row spacing is fixed by the module. MPU socket J3 (21.5, 5.5) rotated 90°, beside the ESP32 centre (y = 5.5 vs 5.75). All placements locked as placed; no overlaps (DRC).

---

## 7. Critical Implementation Notes

### 7.1 Firmware Requirements (ESP32 header pin → motor gate GPIO mapping)

The motor gates are driven from ESP32 header **J2**. Explicit mapping (header pin number → gate net → channel):

| Motor | Gate net | ESP32 header pin | MOSFET gate | Pulldown |
|---|---|---|---|---|
| M0 | M0_G | **J2 pin 4** | Q1.G | R5 |
| M1 | M1_G | J2 pin 3 | Q2.G | R6 |
| M2 | M2_G | J2 pin 5 | Q3.G | R7 |
| M3 | M3_G | **J2 pin 6** | Q4.G | R8 |

Firmware must drive the GPIOs that the ESP32 module maps to header pins J2.3, J2.4, J2.5 and J2.6 (the design references header pin numbers, not GPIO names). Drive high (with PWM for speed control) to turn a motor on; drive low or tristate to let the 10 kΩ pulldown hold the gate off. Avoid any module strapping/boot pins among the used header pins; J2 pins 7–15 and J1 pins 4–10, 12, 13, 15 are unused and no-connect flagged. IMU I²C: SDA on J1 pin 11, SCL on J1 pin 14 (MPU-6500 default address handling and pull-ups live on the IMU module). Module 3.3 V output available on J1 pin 1 for the IMU supply (J3 pin 1).

### 7.2 Assembly & Power-Up

- **Battery input configuration.** Two battery-side connectors exist: **J5** (BAT_POS) through **SW1** to the switched motor rail SW_POS, and **Jbat** (VIN) feeding the boost converter directly. As wired, the slide switch controls **only the motor rail** (motors, flyback-diode cathodes, C1, J4 pin 1); the boost converter, ESP32 and IMU are powered whenever battery is present at Jbat. Confirm this split is intended before ordering (open item 7.3).
- **5 V boost start-up sequence.** With battery at Jbat/VIN: U1 (ME2108A50PG) starts, L1/D5/Cin1/Cout1 regulate VOUT to 5.0 V; VOUT reaches **J2 pin 1 = ESP32 VIN**, so the module powers up only after the boost rail is established — ensure the boost has settled (Cout1 47 µF charged) before the module boots; the module then generates 3V3 on J1 pin 1 for the IMU. Motors remain off until firmware configures gates low (pulldowns hold them off during boot) and SW1 is closed for SW_POS. J4 pin 3 exposes VIN and pin 1 SW_POS for bench monitoring; Jout exposes the 5 V rail externally.
- **Assembly cautions.** C1 and Cout1 are polarized electrolytics — observe + marking (C1 + on SW_POS; Cout1 + on VOUT). Motor connectors pin 1 = SW_POS supply, pin 2 = drain node; diode polarity A on drain node, K on SW_POS. Unused header pins are no-connect marked; do not populate anything on them. J3 pin 1 marks the IMU supply corner.

### 7.3 Open Items (design-level confirmations before ordering — none are DRC errors)

1. **Component ratings vs. motor stall current.** Confirm the SI2300 MOSFETs (Q1–Q4), SS14 flyback diodes (D1–D4), 1N5819 (D5), connectors and the 1.0 mm / 0.75 mm motor-rail trace widths are rated for the stall current of the fitted brushed motors; the board provides no fuse, current sense or thermal sense on the motor rail.
2. **Boost component values.** Confirm L1 47 µH, Cin1 10 µF, Cout1 47 µF and D5 1N5819 against the ME2108A50PG datasheet application circuit (datasheet linked in Section 3.1); values were not re-derived from the datasheet in this design.
3. **ESP32 module supply.** Confirm the module accepts 5 V on its VIN (J2 pin 1 now on VOUT) and that boost start-up precedes module boot; confirm strapping pins among J2 pins 3–6.
4. **Firmware GPIO mapping.** Confirm header pins J2.3/J2.4/J2.5/J2.6 map to usable GPIOs on the module and avoid boot-critical pins.
5. **Two battery inputs.** Confirm J5+SW1 (motor rail only) and Jbat (boost/ESP32 always live) is the intended battery configuration.
6. **Fabrication handoff.** Confirm stackup, copper weight (default outer 1 oz unless changed), finish, mask/silkscreen colours and assembly files with the fabricator; export Gerbers/drill/BOM/pick-and-place from Cherry Blossom before ordering.

**Restore points (Cherry Blossom version history):** `mx73944v8c6r7vh7kvd74mm53n8mxefc` original upload before routing · `mx73ay9v62s36bc6n52252epjh8mwhwz` before re-placement · `mx7d2nvx8z90nkjzk9c9x7sa8x8mwad3` final routed before schematic fixes · latest = after schematic fixes and final re-route (current, verified state).

**Project link:** https://www.trycherryblossom.com/app/p/jh703hvsrv5k15rtcqernwywss8mv72p (PCB view: ?view=pcb)
