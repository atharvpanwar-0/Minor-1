# Vayu Quadcopter Controller PCB: Full Design Report

| Item | Value |
|---|---|
| Project name | Vayu |
| Purpose | Flight controller board for a brushed quadcopter |
| Main controller | ESP32 module (plugs into headers) |
| Motion sensor | MPU-6500 IMU (plugs into socket) |
| Motor drivers | Four independent low-side N-MOSFET channels |
| Power source | Single battery input, switched motor rail, 5 V boost |
| Board size | 72.5 mm × 48.5 mm |
| Board thickness | 1.6 mm |
| Copper layers | 2 (top and bottom) |
| Design tool | Cherry Blossom (schematic and PCB editor), started from KiCad files |
| Project link | https://www.trycherryblossom.com/app/p/jh703hvsrv5k15rtcqernwywss8mv72p |
| Current status | Routed, all checks pass, zero PCB errors, zero unconnected pins |
| Fabrication status | Ready for review. Confirm the items in Section 12 before ordering. |

---

## 1. Project Summary

Vayu is the controller board for a brushed quadcopter. It takes power from a battery, steps it up to 5 V, runs an ESP32 module as the flight controller, reads motion from an MPU-6500 gyroscope and accelerometer, and switches four brushed motors on and off through four identical MOSFET driver channels.

The board was designed to be balanced in the airframe. The four motor connectors sit at the four corners of the board, so each motor wire runs straight from its corner. The ESP32 sits in the centre, and the IMU sits beside it. This puts the heaviest parts (the module and the power stage) near the middle, and keeps the connectors at the edges.

---

## 2. Requirements We Designed To

1. Keep the board size at 72.5 × 48.5 mm.
2. Place the four motor connectors on the board edge, one per corner, so each connects directly to its motor.
3. Place each motor driver (MOSFET, flyback diode, gate resistor) beside its motor connector.
4. Place the ESP32 at the centre of the board for weight balance.
5. Provide a socket for the MPU-6500 beside the ESP32.
6. Use a single battery input, a power switch, and a 5 V boost output.
7. Keep no-connects marked and all nets routed.
8. Snap free positions to a 0.5 mm grid for tidy alignment.
9. Do not add or remove components from the original design, only change their placement, routing, and wiring fixes required for the board to work.

---

## 3. Design Approach

The work went through three phases.

**Phase 1: Import and baseline.** The schematic and a partly routed PCB were imported from KiCad files. The original board had 30 footprints, 173 track segments, 91 vias, and 2 copper zones. Baseline checks found 34 open connections, one motor connector outside the outline, and traces running past the board edge.

**Phase 2: Re-layout to the requested structure.** The board size was kept. The four motor connectors went to the four corners of the edge. Each motor driver was placed beside its connector using explicit grid coordinates, because the automatic nearest-spot search was blocked by old copper. The ESP32 headers were centred and the IMU socket placed beside them. The power section was laid out automatically around the fixed parts.

**Phase 3: Wiring fixes and final routing.** Two schematic problems were found during review and fixed:
- Motors 0 and 3 had gates that were not driven by the ESP32. They now connect to ESP32 header pins J2.4 and J2.6.
- The ESP32 VIN was on the battery net. It now runs from the 5 V boost output (J2.1 on VOUT).

The board was then re-routed in one full pass, and the checks were run again.

---

## 4. System Architecture

```
            BATTERY
               |
     +---------+----------+
     |                    |
   [J5] BAT_POS        [Jbat] VIN
     |                    |
   [SW1]                  |
   slide switch           |
     |                    |
   SW_POS                 |
     |                    |          +-------------------+
     +--> motor sockets   |          | 5 V BOOST         |
     |    M0 M1 M2 M3     +--------->| U1, L1, D5,       |
     +--> C1 (470 µF)     |          | Cin1, Cout1       |
     +--> J4 pin 1        |          +---------+---------+
                          |                    |
                        J4 pin 3            VOUT (5 V)
                                               |
                                        +------+------+
                                        |             |
                                      [Jout]     ESP32 VIN
                                    external 5 V  (J2 pin 1)
                                                      |
                         +----------------------------+
                         |
                    +----v-----+        I2C (SDA, SCL)      +-----------+
                    |  ESP32   |<------------------------->  |  MPU-6500 |
                    | J1, J2   |                             |    J3     |
                    +----+-----+                             +-----------+
                         |
        gate signals M0_G (J2.4), M1_G (J2.3), M2_G (J2.5), M3_G (J2.6)
                         |
         +---------------+---------------+---------------+
         |               |               |               |
      [Q1+D1+R5]      [Q2+D2+R6]      [Q3+D3+R7]      [Q4+D4+R8]
         |               |               |               |
        M0              M1              M2              M3
    (top-left)     (bottom-left)   (bottom-right)    (top-right)
```

---

## 5. Functional Blocks

The schematic groups the parts into five blocks. Each block is described below.

### 5.1 Power Supply Block

Parts: J4, J5, C1, SW1.

Function: Switch the battery to the motor supply rail, and distribute the switched rail.

- **J5 (1×2 header).** Battery positive enters on pin 1 (BAT_POS) and the battery negative on pin 2 (GND).
- **SW1 (SPDT slide switch, EG1218 footprint).** Pin 1 is BAT_POS, pin 2 (common, C) is SW_POS, and pin 3 is unused. Sliding the switch connects the battery to the switched rail.
- **SW_POS.** The switched battery rail. It feeds all four motor connectors, the motor flyback diodes, the bulk capacitor C1, and J4 pin 1.
- **C1 (470 µF, 10 V electrolytic, d6.3 mm).** Bulk reservoir on SW_POS. It absorbs the current surges when motors start and when they switch.
- **J4 (1×4 header).** Pin 1 is SW_POS, pin 2 and pin 4 are GND, and pin 3 is VIN. It gives the rails to external wiring.

### 5.2 Five-Volt Boost Block

Parts: U1, L1, D5, Cin1, Cout1, Jbat, Jout.

Function: Step the battery voltage up to a regulated 5 V for the ESP32 and for external use.

- **U1 (ME2108A50PG, SOT-89).** Boost converter controller. Pin 1 (Vss) is GND, pin 2 (Vout) is VOUT, and pin 3 (Lx) is the switch node LX. The part number suffix A50 indicates a 5.0 V output version.
- **L1 (47 µH, 0805).** Boost inductor between VIN (pin 1) and LX (pin 2). It stores energy during each switch-on phase.
- **D5 (1N5819 Schottky, SMA).** Output rectifier. The anode is on LX and the cathode is on VOUT. It passes the stored energy to the output when the switch opens.
- **Cin1 (10 µF, 0603).** Input decoupling capacitor between VIN and GND.
- **Cout1 (47 µF, 16 V, electrolytic d5 mm).** Output filter capacitor between VOUT and GND.
- **Jbat (1×2 header).** Battery input for this block: VIN (pin 1) and GND (pin 2).
- **Jout (1×2 header).** 5 V output for external use: VOUT (pin 1) and GND (pin 2).

Operating principle: While U1 holds LX low, current builds in L1. When U1 releases LX, the inductor drives current through D5 into VOUT. Cout1 holds the output steady between pulses.

### 5.3 Microcontroller Block (ESP32)

Parts: J1, J2.

Function: Run the flight controller, drive the four motor gates, and talk to the IMU.

- **J1 (1×15 female header, pinrow15_female).** Left row of the ESP32 module.
  - Pin 1: 3V3 (3.3 V supply to the IMU)
  - Pin 2: GND
  - Pin 11: IMU_SDA (I²C data)
  - Pin 14: IMU_SCL (I²C clock)
  - Pin 3: no-connect (marked)
  - Pins 4 to 10, 12, 13, 15: unused
- **J2 (1×15 female header, pinrow15_female).** Second row of the ESP32 module.
  - Pin 1: VOUT (5 V supply to the module)
  - Pin 2: GND
  - Pin 3: M1_G (motor 1 gate)
  - Pin 4: M0_G (motor 0 gate)
  - Pin 5: M2_G (motor 2 gate)
  - Pin 6: M3_G (motor 3 gate)
  - Pins 7 to 15: unused

The module is centred on the board at J1 (y = −7.0) and J2 (y = 18.4). The 25.4 mm spacing between the two rows is fixed by the module's pin pitch.

### 5.4 Inertial Measurement Unit Block

Parts: J3.

Function: Give the ESP32 motion data from the MPU-6500.

- **J3 (1×8 female socket, pinrow8_female).** Placed in the middle-right of the board, beside the ESP32, rotated 90°.
  - Pin 1: 3V3
  - Pin 2: GND
  - Pin 3: IMU_SCL
  - Pin 4: IMU_SDA
  - Pin 7: GND
  - Pins 5, 6, 8: unused

The MPU-6500 module plugs into this socket. Its I²C bus runs back to J1 pins 11 and 14.

### 5.5 Motor Driver Blocks (Four Identical Channels)

Each channel contains the same three parts plus a motor connector:

| Channel | Motor connector | MOSFET | Flyback diode | Gate pulldown | Gate net | Board position |
|---|---|---|---|---|---|---|
| 0 | M0 | Q1 | D1 | R5 | M0_G (from J2.4) | Top-left |
| 1 | M1 | Q2 | D2 | R6 | M1_G (from J2.3) | Bottom-left |
| 2 | M2 | Q3 | D3 | R7 | M2_G (from J2.5) | Bottom-right |
| 3 | M3 | Q4 | D4 | R8 | M3_G (from J2.6) | Top-right |

**How one channel works:**

1. The motor connects between SW_POS (motor pin 1) and the drain node M*_DRIVE (motor pin 2).
2. The MOSFET is a low-side switch. Its source is GND and its drain is M*_DRIVE. When the ESP32 drives the gate high, the MOSFET pulls M*_DRIVE to GND, and current flows from SW_POS through the motor.
3. The gate resistor (10 kΩ) connects the gate to GND. It keeps the MOSFET off when the ESP32 pin is floating, such as during reset or boot.
4. The flyback diode (SS14 Schottky) connects its anode to M*_DRIVE and its cathode to SW_POS. When the MOSFET turns off, the motor's inductive kick is clamped back to the supply instead of reaching the MOSFET.

**Placement detail per channel:**

- **Channel 0 (top-left).** M0 is on the left edge, pins at x = −37.5. D1 sits at x = −31.9, Q1 at x = −26.1, and R5 at x = −23.0, all near y = 25 to 27.
- **Channel 1 (bottom-left).** M1 is on the left edge at x = −37.5, y = −15. D2 sits at x = −31.5, Q2 at x = −25.5, and R6 at x = −25.0, y = −12 to −15.
- **Channel 2 (bottom-right).** M2 is on the right edge at x = 29.5, y = −15. D3 sits at x = 23.9, Q3 at x = 18.0, and R7 at x = 17.5, y = −11 to −15.
- **Channel 3 (top-right).** M3 is on the right edge at x = 29.5, y = 25. D4 sits at x = 23.6, Q4 at x = 17.75, and R8 at x = 15.5, y = 22.5 to 25.5.

### 5.6 Ground

The GND net is poured on both copper layers, with stitching vias joining the two pours. It is the return path for all blocks and the largest net on the board (about 167 mm of routed track). The pour uses a 0.3 mm clearance from other copper and thermal relief on through-hole pads.

---

## 6. Complete Component List

The board has 30 placed parts.

### 6.1 Connectors and Sockets

| Ref | Part | Footprint | Position (x, y mm) | Rotation | Locked | Pin assignments |
|---|---|---|---|---|---|---|
| J1 | 1×15 female header | pinrow15_female | (−3.5, −7.0) | 0° | Yes | 1: 3V3, 2: GND, 3: NC, 11: IMU_SDA, 14: IMU_SCL |
| J2 | 1×15 female header | pinrow15_female | (−3.5, 18.4) | 0° | Yes | 1: VOUT, 2: GND, 3: M1_G, 4: M0_G, 5: M2_G, 6: M3_G |
| J3 | 1×8 female socket | pinrow8_female | (21.5, 5.5) | 90° | Yes | 1: 3V3, 2: GND, 3: IMU_SCL, 4: IMU_SDA, 7: GND |
| J4 | 1×4 header | pinrow4 | (−32.9, 8.0) | 0° | No | 1: SW_POS, 2: GND, 3: VIN, 4: GND |
| J5 | 1×2 header | pinrow2 | (3.9, 6.8) | 90° | No | 1: BAT_POS, 2: GND |
| Jbat | 1×2 header | pinrow2 | (−31.4, 0.5) | 90° | No | 1: VIN, 2: GND |
| Jout | 1×2 header | pinrow2 | (−5.5, 0.7) | 90° | No | 1: VOUT, 2: GND |
| M0 | Motor connector | pinrow2 | (−37.5, 25.0) | 90° | Yes | 1: SW_POS, 2: M0_DRIVE |
| M1 | Motor connector | pinrow2 | (−37.5, −15.0) | 90° | Yes | 1: SW_POS, 2: M1_DRIVE |
| M2 | Motor connector | pinrow2 | (29.5, −15.0) | 90° | Yes | 1: SW_POS, 2: M2_DRIVE |
| M3 | Motor connector | pinrow2 | (29.5, 25.0) | 90° | Yes | 1: SW_POS, 2: M3_DRIVE |

### 6.2 Active Components

| Ref | Part | Value / marking | Footprint | Position (x, y mm) | Pins |
|---|---|---|---|---|---|
| U1 | ME2108A50PG (Microne) | 5.0 V boost controller | SOT-89 | (−12.3, 7.2) | 1: Vss (GND), 2: Vout (VOUT), 3: Lx (LX) |
| Q1 | N-channel MOSFET | SI2300 | SOT-23 | (−26.1, 27.1) | G: M0_G, S: GND, D: M0_DRIVE |
| Q2 | N-channel MOSFET | SI2300 | SOT-23 | (−25.5, −15.0) | G: M1_G, S: GND, D: M1_DRIVE |
| Q3 | N-channel MOSFET | SI2300 | SOT-23 | (18.0, −14.5) | G: M2_G, S: GND, D: M2_DRIVE |
| Q4 | N-channel MOSFET | SI2300 | SOT-23 | (17.75, 25.5) | G: M3_G, S: GND, D: M3_DRIVE |

### 6.3 Diodes

| Ref | Part | Footprint | Position (x, y mm) | Anode | Cathode |
|---|---|---|---|---|---|
| D1 | SS14 Schottky | SMA | (−31.9, 25.5) | M0_DRIVE | SW_POS |
| D2 | SS14 Schottky | SMA | (−31.5, −15.0) | M1_DRIVE | SW_POS |
| D3 | SS14 Schottky | SMA | (23.9, −14.5) | M2_DRIVE | SW_POS |
| D4 | SS14 Schottky | SMA | (23.6, 25.5) | M3_DRIVE | SW_POS |
| D5 | 1N5819 Schottky | SMA | (−3.9, 8.1) | LX | VOUT |

### 6.4 Resistors

| Ref | Value | Footprint | Position (x, y mm) | Connection |
|---|---|---|---|---|
| R5 | 10 kΩ | 0603 | (−23.0, 27.1) | M0_G to GND |
| R6 | 10 kΩ | 0603 | (−25.0, −12.0) | M1_G to GND |
| R7 | 10 kΩ | 0603 | (17.5, −11.0) | M2_G to GND |
| R8 | 10 kΩ | 0603 | (15.5, 22.5) | M3_G to GND |

### 6.5 Capacitors and Inductors

| Ref | Value | Type / footprint | Position (x, y mm) | Connection | Purpose |
|---|---|---|---|---|---|
| C1 | 470 µF, 10 V | Electrolytic, d6.3 mm | (−34.1, 15.8) | SW_POS (+) to GND (−) | Motor supply bulk reservoir |
| Cin1 | 10 µF | 0603 | (−13.6, 13.2) | VIN to GND | Boost input decoupling |
| Cout1 | 47 µF, 16 V | Electrolytic, d5 mm | (−21.1, 6.8) | VOUT (+) to GND (−) | Boost output filter |
| L1 | 47 µH | 0805 | (−13.2, 1.1) | VIN to LX | Boost inductor |

### 6.6 Switch

| Ref | Part | Footprint | Position (x, y mm) | Pins |
|---|---|---|---|---|
| SW1 | SPDT slide switch | EG1218 | (−13.7, 26.2) | 1: BAT_POS, C: SW_POS, 3: unused |

---

## 7. Net List

| Net | Connected pins | Routed length (mm) | Function |
|---|---|---|---|
| GND | C1.2, Cin1.2, Cout1.2, J1.2, J2.2, J3.2, J3.7, J4.2, J4.4, J5.2, Jbat.2, Jout.2, Q1.2, Q2.2, Q3.2, Q4.2, R5.2, R6.2, R7.2, R8.2, U1.1 | 167.0 | Common ground (poured) |
| SW_POS | C1.1, D1.2, D2.2, D3.2, D4.2, J4.1, M0.1, M1.1, M2.1, M3.1, SW1.2 | 177.3 | Switched battery rail to motors |
| BAT_POS | J5.1, SW1.1 | 47.5 | Battery positive to switch |
| VIN | Cin1.1, J4.3, Jbat.1, L1.1 | 44.9 | Battery voltage to boost |
| VOUT | Cout1.1, D5.2, J2.1, Jout.1, U1.2 | 45.5 | 5 V output, also ESP32 supply |
| LX | D5.1, L1.2, U1.3 | 15.1 | Boost switch node |
| 3V3 | J1.1, J3.1 | 47.7 | ESP32 3.3 V to IMU |
| IMU_SDA | J1.11, J3.4 | 22.1 | I²C data |
| IMU_SCL | J1.14, J3.3 | 13.3 | I²C clock |
| M0_DRIVE | D1.1, M0.2, Q1.3 | 11.1 | Motor 0 low side |
| M1_DRIVE | D2.1, M1.2, Q2.3 | 16.7 | Motor 1 low side |
| M2_DRIVE | D3.1, M2.2, Q3.3 | 17.2 | Motor 2 low side |
| M3_DRIVE | D4.1, M3.2, Q4.3 | 15.4 | Motor 3 low side |
| M0_G | J2.4, Q1.1, R5.1 | 14.5 | Motor 0 gate |
| M1_G | J2.3, Q2.1, R6.1 | 38.6 | Motor 1 gate |
| M2_G | J2.5, Q3.1, R7.1 | 48.1 | Motor 2 gate |
| M3_G | J2.6, Q4.1, R8.1 | 30.0 | Motor 3 gate |

---

## 8. Power Distribution Summary

| Rail | Source | Voltage | Loads |
|---|---|---|---|
| Battery (BAT_POS) | Battery via J5 | Battery voltage | SW1 only |
| SW_POS | SW1 common | Battery voltage, when the switch is on | Four motor connectors, four flyback diodes, C1, J4 pin 1 |
| VIN | Jbat (battery) | Battery voltage | Boost input (L1, Cin1), J4 pin 3 |
| VOUT | Boost output (U1, D5) | 5.0 V | ESP32 module (J2 pin 1), Jout |
| 3V3 | ESP32 module (J1 pin 1) | 3.3 V | IMU (J3 pin 1) |
| GND | Common return | 0 V | Everything |

Important: the ESP32 receives 5 V from the boost output. It is powered only when the boost converter is running.

---

## 9. Motor Drive Operation

- **Motor on.** The ESP32 sets its gate pin high. The gate resistor is in parallel with the ESP32 output, so the gate voltage rises and turns the MOSFET on. The drain falls to near GND, and current flows from SW_POS through the motor and into the MOSFET.
- **Motor off.** The ESP32 sets its gate pin low, or the pin floats. The gate resistor pulls the gate to GND, turning the MOSFET off. The motor current now flows through the flyback diode back to SW_POS, decaying safely.
- **Speed control.** Speed is set by switching the gate with pulse-width modulation (PWM) from the ESP32. The firmware sets the duty cycle. The board does not limit the duty cycle.
- **Protection provided by the board.** The flyback diode clamps inductive spikes. The gate pulldown prevents accidental turn-on at boot. The bulk capacitor C1 supplies surge current.
- **Not provided by the board.** There is no current sensing, no thermal sensing, and no fuse on the motor rail. These should be considered if the motors draw high current.

---

## 10. Routing and Layout Detail

| Item | Value |
|---|---|
| Design rules | Standard fab capability |
| Default track width | 0.25 mm (minimum 0.15 mm) |
| Clearance | 0.20 mm |
| Edge clearance | 0.40 mm |
| Via diameter / drill | 0.6 mm / 0.3 mm |
| Minimum drill | 0.20 mm |
| Minimum annular ring | 0.13 mm |
| Pour clearance | 0.30 mm |
| Thermal relief | Through-hole pads |
| Via in pad | Not allowed |
| Tented vias | Yes |

Net widths:

| Net | Width (mm) | Reason |
|---|---|---|
| BAT_POS | 1.00 | Battery to switch: carries the full motor current |
| SW_POS | 1.00 | Motor supply rail |
| M0_DRIVE, M1_DRIVE, M2_DRIVE, M3_DRIVE | 0.75 | Motor return current per channel |
| VIN | 0.50 | Boost input |
| All others | 0.25 (default) | Logic and signal |

Routing result: 62 traces, 108 vias (including stitching), 2 pours.

---

## 11. Verification Results

| Check | Result |
|---|---|
| Parts placed | 30 of 30 |
| Parts off the board | 0 |
| Overlapping parts | 0 |
| Unrouted connections | 0 |
| Shorts | 0 |
| Clearance violations | 0 |
| Edge clearance violations | 0 |
| PCB errors | 0 |
| PCB warnings | 0 |
| Unconnected pins | 0 (J1.3 marked as no-connect) |
| Electrical warnings | 0 |
| Silkscreen over pads | 0 |

The final checks report "All checks pass."

These checks confirm the board is laid out and wired to the schematic, and that it meets the design rules. They do not confirm the circuit works at run time. Run-time behaviour (boost start-up, motor operation, IMU communication) must be tested on a built board.

---

## 12. Open Items to Confirm Before Ordering

1. **ESP32 GPIO mapping.** The design uses header pin numbers, not GPIO names. Confirm that the firmware drives J2 pin 4 (M0_G) and pin 6 (M3_G) as the matching GPIOs on the module. Check the module's strapping pins and avoid using any that affect boot.
2. **ESP32 supply.** The module is powered from the 5 V boost output. Confirm the module's input range covers 5 V, and that the boost starts before the module needs power.
3. **Two battery connectors.** J5 (BAT_POS, for the switch) and Jbat (VIN, for the boost) are both battery inputs. Confirm that the switch is meant to control only the motor rail. If the boost should also be switched, the wiring needs to change.
4. **Motor current.** Confirm the MOSFET (SI2300), diode (SS14), and connectors are rated for the stall current of your motors. Check the MOSFET's current rating in its datasheet.
5. **Boost component values.** Confirm the inductor (47 µH), input capacitor, output capacitor, and diode against the ME2108A50PG datasheet's application circuit, which was not checked in this design.
6. **Fabrication house.** Confirm the stackup, copper weight, finish, and assembly files with your fabricator.

---

## 13. Build and Test Plan (Suggested)

1. Visually inspect the populated board for solder bridges, especially on the SOT-23 and SMA parts.
2. Check for shorts between SW_POS and GND, and between VOUT and GND, before connecting the battery.
3. Connect a current-limited bench supply to the battery input, set to the battery voltage, and check that VOUT reaches 5 V.
4. Power the ESP32 and confirm it boots and that 3V3 is present on J1 pin 1.
5. Check the I²C bus with the IMU connected.
6. Drive each motor gate with a low-current test, and check the drain switches to GND.
7. Run each motor at low power first, and watch for heat on the MOSFETs and diodes.

---

## 14. Change History (Restore Points)

| Version ID | Description |
|---|---|
| `mx73944v8c6r7vh7kvd74mm53n8mxefc` | Before routing: original upload state |
| `mx73ay9v62s36bc6n52252epjh8mwhwz` | Before re-placement: motors on edge, ESP32 centred |
| `mx7d2nvx8z90nkjzk9c9x7sa8x8mwad3` | Final routed: motors on edge, ESP32 centred, zero errors (before schematic fixes) |
| `(latest)` | Before schematic fixes: M0/M3 gates and ESP32 VIN |

Restore any version from the Cherry Blossom version history.

---

## 15. Glossary

| Term | Meaning |
|---|---|
| ESP32 | Wi-Fi and Bluetooth microcontroller module, used as the flight controller |
| IMU | Inertial measurement unit (gyroscope and accelerometer) |
| MPU-6500 | IMU chip that connects over I²C |
| I²C | Two-wire serial bus (SDA data, SCL clock) |
| MOSFET | Transistor used as an electronic switch |
| Low-side switch | Switch placed between the load and GND |
| Flyback diode | Diode that clamps the voltage spike when an inductive load (a motor) switches off |
| Schottky diode | Fast, low-drop diode |
| Boost converter | Circuit that raises a lower voltage to a higher one |
| Pull-down resistor | Resistor that holds a signal low when nothing drives it |
| Decoupling capacitor | Capacitor that smooths supply voltage near a chip |
| Bulk capacitor | Large capacitor that supplies surge current |
| Net | A set of pins that are electrically connected |
| Pour | Solid copper area filling part of a layer, here used for GND |
| Stitching via | Via that ties the top and bottom ground pours together |
| No-connect | Pin marked as intentionally left unused |
| PWM | Pulse-width modulation: speed control by switching on and off quickly |