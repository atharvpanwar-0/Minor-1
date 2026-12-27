# VAAYU — PCB Design Reference, Verified Facts, Parts, and Open Checks

**Purpose:** This file is the compact engineering hand-off for Kilo Code / Cherry Blossom MCP while completing the VAAYU PCB. Read this before editing footprints, placing parts, routing, or exporting manufacturing files.

**Prepared:** 26 December 2026  
**Project:** VAAYU — low-cost ESP32 brushed quadcopter  
**Cherry Blossom project:** `Vayu`  
**Cherry Blossom project ID:** `jh703hvsrv5k15rtcqernwywss8mv72p`

---

## 0. Read this first — what is fixed and what is not

### Non-negotiable product requirement

The final product is one compact, lightweight, low-cost, two-layer flight-controller motherboard. The user should only need to:

1. Insert the **complete 30-pin DOIT ESP32 DevKit V1** into two female socket rows.
2. Insert the **complete eight-pin MPU-6500/GY-521-style breakout** into one female socket.
3. Connect the 1S LiPo battery.
4. Connect the four brushed motors.

All other electronics should be soldered permanently to the motherboard. The MT3608 converter is a permanent board-mounted module, **not a third user-removable module**.

### Source-of-truth order

When sources disagree, use this priority:

1. **Actual physical hardware and measurements** supplied by the user (including `real drone/image.png`).
2. **Latest live Cherry Blossom project `Vayu`** and its latest approved schematic/net assignments.
3. Latest KiCad export from that live project. Check its export time; the local `vayu.kicad.zip` can be stale if the cloud project was updated later.
4. VAAYU project report for the tested architecture, motor mapping, power design, frame and bill of materials.
5. FLIX assembly/build/usage notes in the user's local workspace.
6. Manufacturer datasheets and verified reference dimensions.
7. Community footprints and other drone repositories. These are reusable references, not proof that a footprint fits the user's clone.

Do not silently overwrite the latest Cherry Blossom design with an older KiCad export or an old fabrication ZIP.

### Confidence labels used in this document

- **CONFIRMED / REPORT:** explicitly recorded in the VAAYU report or latest Kilo output supplied by the user.
- **BENCH-OBSERVED:** recorded as tested on the prototype.
- **REFERENCE ONLY:** from a vendor page, datasheet, repository, or another module variant; not automatically the user's exact hardware.
- **MEASURE ON USER HARDWARE:** must be checked against the actual part before final fabrication.
- **OPEN / UNKNOWN:** not measured or not established by current source files.

### Working style

- Reuse existing KiCad symbols, footprints, 3D models and proven circuit blocks. Do not redesign from scratch.
- Keep work incremental and save checkpoints.
- Avoid unnecessary web searches, huge tool dumps, repeated analysis and cosmetic redesign.
- Fix real electrical or fit problems; do not spend tokens polishing irrelevant details.
- The final PCB must be checked, but do not claim flight-readiness from ERC/DRC alone.

---

## 1. Workspace and project files

### User's local workspace paths

```text
/home/atharv-panwar/Atharv/drone/PCB/

/home/atharv-panwar/Atharv/drone/PCB/FLIX/assembly.md
/home/atharv-panwar/Atharv/drone/PCB/FLIX/build.md
/home/atharv-panwar/Atharv/drone/PCB/FLIX/usage.md

/home/atharv-panwar/Atharv/drone/PCB/real drone/image.png

/home/atharv-panwar/Atharv/drone/PCB/drone-schematic.png
/home/atharv-panwar/Atharv/drone/PCB/drone-schematic.svg
/home/atharv-panwar/Atharv/drone/PCB/VAAYU_Final_Report.docx
/home/atharv-panwar/Atharv/drone/PCB/vayu.kicad.zip
/home/atharv-panwar/Atharv/drone/PCB/vayu.schematic.pdf
```

The `real drone` directory contains a space; quote the path when using shell commands.

### Required local inspection

Before PCB work, inspect:

- `FLIX/assembly.md` — assembly and physical wiring guidance.
- `FLIX/build.md` — build and hardware details.
- `FLIX/usage.md` — firmware usage, motor labels and pin configuration.
- `real drone/image.png` — actual assembled drone/module reference.
- `drone-schematic.png` and `.svg` — original incomplete schematic reference, not the current source of truth.
- `VAAYU_Final_Report.docx` — use the relevant hardware sections and appendices only.
- `vayu.kicad.zip` and `vayu.schematic.pdf` — compare with the latest live Cherry Blossom project; do not assume they are current unless timestamps/content agree.

The VAAYU report sections most relevant to PCB work:

- Chapter 2, especially 2.5.4–2.6.2: operating environment, interfaces and GPIO mapping.
- Chapter 3, especially 3.1–3.5: architecture, motor-driver topology, power path, IMU orientation, motor order and frame.
- Chapter 6: actual test status and hardware limitations.
- Appendix 1: pin/connection reference.
- Appendix 2: MPU-6500 bench identity/settings.
- Appendix 3: battery and thrust calculations.
- Appendix 4: prototype BOM.

### Existing Cherry Blossom schematic state, as last reported by Kilo

Project `Vayu`, project ID `jh703hvsrv5k15rtcqernwywss8mv72p`.

Four functional schematic blocks:

| Block | Components | Purpose |
|---|---|---|
| ESP32 | J1, J2 | Two 1×15 female socket rows for full 30-pin DevKit |
| MPU | J3 | 1×8 female socket for the complete breakout |
| POWER SUPPLY | J4, J5, SW1, C1 | MT3608 module connection, battery input, switch and bulk capacitor |
| MOTOR DRIVERS | Q1–Q4, D1–D4, R1–R8, C2–C5, J6–J9 | Four brushed motor channels |

Kilo's last reported schematic ERC: **0 unconnected pins, 0 electrical warnings**. This is Kilo's reported result; rerun ERC on the current source before final export.

The latest Kilo report says J3 is an eight-pin female socket and SW1 is an EG1218 SPDT used as an SPST. J4 is still a provisional generic 1×4 connection because the actual MT3608 module geometry/pin order has not been verified.

Prior PCB checks reported unrouted connections and unplaced items because the PCB stage was not completed. Those are not schematic ERC errors. Run a fresh PCB DRC after layout.

**Do not reuse the earlier `VAAYU_Quadcopter_Flight-controller_Motherboard_fab.zip` as a final board.** It was a preliminary/incorrect fabrication attempt and had power, connector, module-fit and routing problems.

---

## 2. Overall system architecture

VAAYU is an educational 1S brushed quadcopter using:

- Complete DOIT ESP32 DevKit V1, 30-pin, as flight computer.
- MPU-6500 silicon on a GY-521-style breakout (board may be sold/labeled MPU6050).
- Four 716 (7×16 mm) 3.7 V-class brushed coreless motors.
- Four independent low-side N-channel MOSFET driver channels.
- One 1S LiPo battery, nominal 3.7 V, 500 mAh, 25C label.
- One MT3608 boost converter module adjusted to 5.0 V for ESP32 VIN.
- FLIX firmware.

### Power architecture — preserve this

```text
                       +----> Motor 0 positive
                       +----> Motor 1 positive
1S LiPo -> SW1 -> SW_POS +----> Motor 2 positive
                       +----> Motor 3 positive
                       |
                       +----> MT3608 IN+

Battery GND -----------------> Common GND
MT3608 IN- -------------------> GND
MT3608 OUT- ------------------> GND
MT3608 OUT+ (adjust to 5.0 V) -> ESP32 VIN
ESP32 onboard 3.3 V regulator -> MPU VCC (subject to module-specific supply check)
ESP32 GND + MPU GND + drivers -> Common GND
```

The motor supply must come directly from the switched battery rail. **Do not power the motors from the MT3608 output.** The MT3608 is only for the 5 V controller input. The ESP32 onboard regulator provides the 3.3 V rail used in the VAAYU bench setup.

The system uses a common ground. Route high-pulsed motor return currents so they do not disturb the IMU/logic return paths; do not create an improperly isolated ground system.

---

## 3. Actual modules and their physical interfaces

### 3.1 ESP32 — complete DOIT ESP32 DevKit V1, 30 pins

**User requirement — CONFIRMED:** the user means the complete development board, as shown in `real drone/image.png`, not a bare ESP32 chip and not a bare ESP32-WROOM module.

- 30-pin board: 15 pins per side.
- Two 1×15 female socket headers on the carrier PCB.
- Standard pin pitch: 2.54 mm.
- A published DOIT DevKit V1 reference gives overall board size about **28.2 mm × 51.8 mm**. Treat this as a reference outline, not a guaranteed size for every clone.
- One KiCad footprint listing specifies **25.40 mm row spacing** and 2.54 mm pitch for a 30-pad DOIT DevKit V1 footprint. Verify the selected library footprint against the exact board in the user's possession.
- Keep USB connector accessible for programming/reset/boot.
- Keep the onboard antenna end free of copper/components/metal according to the actual board orientation and module keepout.
- The DevKit must be removable from its two female socket rows.

**Physical row assignment from Kilo's latest pin-to-net table:**

- J1 = right-side socket row (15 pins).
- J2 = left-side socket row (15 pins).

Do not rely on row name alone. Verify pin 1 orientation against the USB connector and silk labels on the actual user's DevKit before assigning the PCB footprint. Some clone layouts differ.

**ESP32 pin-to-net map — preserve exactly unless the user explicitly changes firmware:**

| Socket | Pin | Net | ESP32 GPIO / function |
|---|---:|---|---|
| J1 (right row) | 1 | 3V3 | 3.3 V output from DevKit |
| J1 | 2 | GND | Ground |
| J1 | 3 | M3_GATE | GPIO15, Motor 3 |
| J1 | 4–10 | NC | Unused |
| J1 | 11 | IMU_SDA | GPIO21, I²C SDA |
| J1 | 12–13 | NC | Unused |
| J1 | 14 | IMU_SCL | GPIO22, I²C SCL |
| J1 | 15 | NC | Unused |
| J2 (left row) | 1 | VIN | 5 V from MT3608 OUT+ |
| J2 | 2 | GND | Ground |
| J2 | 3 | M1_GATE | GPIO13, Motor 1 |
| J2 | 4 | M0_GATE | GPIO12, Motor 0 |
| J2 | 5 | M2_GATE | GPIO14, Motor 2 |
| J2 | 6–15 | NC | Unused |

This is the latest pin/net table reported by Kilo. Cross-check it against the real DevKit silk and the selected footprint's pad numbering before fabrication.

**ESP32 boot note:** GPIO12 is a classic ESP32 strapping pin. GPIO15 is also a strapping pin. The motor gate pulldown network is intended to keep drivers off at startup. Verify the actual reset/boot levels and do not let external circuitry pull GPIO12 high during reset. Do not casually remap the firmware pins.

References:

- Last Minute Engineers, 30-pin ESP32 DevKit V1 pinout: https://lastminuteengineers.com/esp32-pinout-reference/
- Mischianti DOIT DevKit V1 reference; gives approximately 28.2 × 51.8 mm and a real-size SVG: https://mischianti.org/doit-esp32-dev-kit-v1-high-resolution-pinout-and-specs/
- Corrected 30-pin DOIT KiCad symbol/footprint repository (MIT): https://github.com/syauqibilfaqih/ESP32-DevKit-V1-DOIT
- Alternative 30-pad footprint reference, 2.54 mm pitch and 25.40 mm row spacing: https://www.theengineeringprojects.com/project-file/component-pcb/esp32-devkit-v1/
- JWM additional ESP32 footprints: https://github.com/joem/jwm_kicad_footprints_misc.pretty

### 3.2 MPU breakout — eight-pin GY-521-style module

**User's actual photo:** blue breakout board with labels that appear in this order along its header:

1. VCC
2. GND
3. SCL
4. SDA
5. XDA
6. XCL
7. AD0
8. INT

The current Kilo schematic is reported to use J3 = one 1×8 female socket. Keep the entire MPU breakout removable. Do not use a bare MPU IC footprint.

**Latest J3 pin-to-net map:**

| J3 pin | Silkscreen | Net | Connection |
|---:|---|---|---|
| 1 | VCC | 3V3 | ESP32 3V3 (J1.1) |
| 2 | GND | GND | Common ground |
| 3 | SCL | IMU_SCL | ESP32 GPIO22 (J1.14) |
| 4 | SDA | IMU_SDA | ESP32 GPIO21 (J1.11) |
| 5 | XDA | NC | Not used |
| 6 | XCL | NC | Not used |
| 7 | AD0 | GND | Selects I²C address 0x68 |
| 8 | INT | NC | Optional data-ready interrupt, unused |

- Standard header pitch is commonly 2.54 mm. Verify the user's exact module.
- One vendor GY-521 reference lists board dimensions **21.2 × 16.4 × 3.3 mm excluding pins**. This is only a representative vendor module; clones vary.
- Some module drawings place the eight pins on one edge with two mounting holes on the opposite edge. Do not assume all module PCB outlines match.
- The photo is the physical reference; check connector order from the exact viewing side before final footprint assignment.
- Mount the IMU flat, component side up, near the PCB centre if practical.
- Body-axis target from VAAYU report: +X toward the nose/front, +Y toward the left, +Z upward. Put a clear orientation arrow/silk mark on the carrier PCB.

**Sensor identity — BENCH-OBSERVED:** the module was sold/labeled MPU6050, but the user's bench test found I²C address 0x68 and WHO_AM_I register 0x75 = 0x70, identifying MPU-6500 silicon. FLIX must use the MPU-6500 mode (`IMU_MODEL` = 1 per the report/FLIX configuration).

**Important 3.3 V supply discrepancy:** The VAAYU report says the tested breakout was powered from 3.3 V and produced valid bench readings. However, some commercial GY-521 variants include an onboard regulator and vendor documentation for one such variant specifies a 4.3–9 V module input. Clones differ. **Inspect the user's exact module circuitry or confirm its actual VCC operating range. Do not blindly change the proven VAAYU supply, and do not blindly assume a generic GY-521 power specification applies to this user's board.** Preserve the tested 3.3 V connection only if the exact module supports it.

References:

- Addicore example GY-521: 21.2 × 16.4 × 3.3 mm excluding pins; includes an 8-pin header. Its stated power-input range applies to that particular regulator-equipped variant: https://www.addicore.com/collections/all-products/products/gy-521-mpu6050-3-axis-gyroscope-and-accelerometer-imu
- CGrassin KiCad module library, includes MPU6050 module; warns different module versions may have incompatible pinouts/footprints: https://github.com/CGrassin/kicad_parts
- Usini sensor KiCad library: https://github.com/usini/usini_kicad_sensors
- Generic eight-pin GY-521 pinout reference: https://olerast.com/en/tools/pinout/mpu6050-gy-521

### 3.3 MT3608 boost-converter module — permanent on-board module

- Use a pre-built MT3608 boost converter **module**, not a newly designed bare MT3608 IC circuit.
- It is permanently soldered/mounted onto the motherboard. It is not one of the two user-removable modules.
- The four electrical connections expected by the current schematic are:

| J4 pin | Net | Module pad |
|---:|---|---|
| 1 | SW_POS | IN+ |
| 2 | GND | IN− |
| 3 | VIN (preferably renamed BOOST_5V for clarity) | OUT+ |
| 4 | GND | OUT− |

- Adjust the module output to **5.0 V** using a multimeter before connecting the ESP32 VIN.
- Motor power does not pass through the boost converter.
- The current J4 1×4 pinrow is **provisional**. Actual module board outline, four pad locations, pin ordering, component heights and mounting method have not yet been confirmed.
- A generic MT3608 bare IC footprint is not equivalent to a complete four-pad module footprint. Use only a library footprint explicitly meant for the module version that matches the physical board.
- No verified MT3608 module dimensions should be assumed until the user's exact module is measured or identified.

Reusable references:

- KiCad MT3608 module library (`hw-045`): https://github.com/barafael/MT3608-module-kicad
- Misc KiCad footprints repository that lists an MT3608 module footprint: https://github.com/kubabuda/misc_footprints

### 3.4 Frame and physical arrangement

**CONFIRMED from report:** glued popsicle-stick cross frame, four motors at the arm ends and a central platform for electronics/battery. Frame nominal overall span is **114.85 mm**, height **23.00 mm**.

The four 3.50 mm bores in the arm ends are listed in the report's top-view drawing as follows (coordinates from lower-left of the top view):

| Bore | Diameter | X (mm) | Y (mm) |
|---|---:|---:|---:|
| T1 | 3.50 | 6.43 | 107.75 |
| T2 | 3.50 | 108.43 | 107.75 |
| T3 | 3.50 | 6.43 | 6.75 |
| T4 | 3.50 | 108.43 | 6.75 |

**Critical:** T1–T4 are motor-arm end bores, not PCB mounting-hole coordinates. They do not establish the central platform's usable board dimensions or mounting-hole positions. Do not place PCB mounting holes at these coordinates.

Open mechanical items:

- Central platform usable width/length: UNKNOWN; measure from actual frame.
- PCB mounting-hole positions: UNKNOWN; measure the actual frame/platform.
- Battery envelope and cable exit: measure actual pack.
- ESP32 USB overhang/clearance: verify with the real DevKit seated in sockets.
- MPU board outline and hole locations: verify actual blue module.
- MT3608 outline, pad pitch and height: verify actual board.
- Component height/propeller/arm/wire clearance: check with actual assembly.

IMU should be central, flat, component side up. Keep battery near the centre of gravity as practical. Keep ESP32 antenna clear and USB accessible. Do not force a 50 × 40 mm board size from an older preliminary layout; board outline is still to be designed from measured central platform and component placement.

---

## 4. Full current component inventory / BOM basis

The latest reported schematic contains 31 electrical components across the four blocks. The table below captures the reported design, not a claim that all ratings have been validated.

| Ref(s) | Qty | Current value / type | Package / connection | Purpose | Status / notes |
|---|---:|---|---|---|---|
| J1, J2 | 2 | Female 1×15 socket | 2.54 mm THT; rows for 30-pin DevKit | Removable complete ESP32 DevKit V1 | Verify actual row spacing, pin numbering, orientation and USB clearance |
| J3 | 1 | Female 1×8 socket | 2.54 mm THT | Removable GY-521-style MPU breakout | Current Kilo project says 1×8; match actual photo and pin order |
| J4 | 1 | 1×4 module connection | Current generic pinrow4, provisional | Permanent MT3608 module connection | Replace with verified module footprint/pads after measuring exact module |
| J5 | 1 | 1×2 battery connection | JST family not yet confirmed | 1S LiPo input | Verify exact connector series, pitch, polarity and current rating |
| J6–J9 | 4 | 1×2 motor outputs | Connector/terminal style not yet confirmed | Four motor leads | Verify connector style/pitch or use solder pads sized for wires |
| SW1 | 1 | EG1218 SPDT slide switch, used as SPST | Through-hole, 3 terminals | Battery main switch | **0.2 A at 30 VDC per manufacturer listing; likely unsuitable for direct four-motor battery path. Replace with an appropriately current-rated part or redesign switch function.** |
| Q1–Q4 | 4 | SI2300-class N-channel MOSFET | SOT-23 | Four low-side brushed motor drivers | Exact manufacturer/part suffix and low-gate RDS(on) must be verified; marking on old prototype was read as S12300, not fully confirmed |
| D1–D4 | 4 | SS14 Schottky | SMA | Flyback clamp across each motor | Typical listing: 40 V, 1 A average. Check exact current/thermal suitability and footprint pin 1/2 mapping |
| R1–R4 | 4 | 100 Ω | 0603 | Series gate resistors | Design addition; report says original prototype did not fit these, but recommends them |
| R5–R8 | 4 | 10 kΩ | 0603 | Gate-to-source pull-downs | Report's original driver design; help keep MOSFETs off when GPIO floats |
| C1 | 1 | 470 µF, 10 V electrolytic | Through-hole radial; exact pitch/diameter/height to verify | Bulk capacitor across SW_POS and GND | Check polarity, ripple-current/ESR/height, and exact footprint |
| C2–C5 | 4 | 100 nF | 0603 | One suppression capacitor across each motor output | Across SW_POS and respective Mx_DRIVE; keep close to motor/driver loop as practical |

### Reference designator / motor channel mapping

| Motor | Position | Rotation / prop | GPIO | ESP32 socket pin | Gate resistor | Gate pulldown | MOSFET | Diode | Motor output |
|---|---|---|---:|---|---|---|---|---|---|
| M0 | Rear-left | CCW / prop B | GPIO12 | J2.4 | R1 = 100 Ω | R5 = 10 kΩ | Q1 | D1 | J6 |
| M1 | Rear-right | CW / prop A | GPIO13 | J2.3 | R2 = 100 Ω | R6 = 10 kΩ | Q2 | D2 | J7 |
| M2 | Front-right | CCW / prop B | GPIO14 | J2.5 | R3 = 100 Ω | R7 = 10 kΩ | Q3 | D3 | J8 |
| M3 | Front-left | CW / prop A | GPIO15 | J1.3 | R4 = 100 Ω | R8 = 10 kΩ | Q4 | D4 | J9 |

### Expected net connectivity

| Net | Must connect |
|---|---|
| BAT_POS | J5.1 and SW1 input terminal 1 |
| SW_POS | SW1 common terminal 2; all four motor-positive outputs; MT3608 IN+; C1 positive; D1–D4 cathodes; C2–C5 first terminals |
| GND | J5.2, J1.2, J2.2, MPU GND, MT3608 IN− and OUT−, MOSFET sources, pulldowns, C1 negative, plus common ground plane/returns |
| VIN / BOOST_5V | MT3608 OUT+ to ESP32 J2.1 (VIN). Prefer label `BOOST_5V` to distinguish this from battery voltage. |
| 3V3 | ESP32 J1.1 to MPU J3.1, only if exact breakout accepts the tested 3.3 V input |
| IMU_SDA | ESP32 GPIO21 (J1.11) to MPU J3.4 |
| IMU_SCL | ESP32 GPIO22 (J1.14) to MPU J3.3 |
| M0_GATE | ESP32 J2.4 to R1.1; R1.2 to Q1 gate node M0_G |
| M1_GATE | ESP32 J2.3 to R2.1; R2.2 to Q2 gate node M1_G |
| M2_GATE | ESP32 J2.5 to R3.1; R3.2 to Q3 gate node M2_G |
| M3_GATE | ESP32 J1.3 to R4.1; R4.2 to Q4 gate node M3_G |
| M0_DRIVE | Q1 drain, J6.2, D1 anode, C2 second terminal; motor negative |
| M1_DRIVE | Q2 drain, J7.2, D2 anode, C3 second terminal; motor negative |
| M2_DRIVE | Q3 drain, J8.2, D3 anode, C4 second terminal; motor negative |
| M3_DRIVE | Q4 drain, J9.2, D4 anode, C5 second terminal; motor negative |

**Motor channel topology:** each motor positive goes to SW_POS; each motor negative goes to its MOSFET drain. MOSFET source goes to GND. ESP32 PWM GPIO drives the gate through 100 Ω; 10 kΩ from gate to source. Flyback diode cathode goes to SW_POS and anode goes to motor-negative / drain node. The 100 nF capacitor is across the motor terminals (SW_POS to Mx_DRIVE).

**Footprint pad-number trap:** verify the actual KiCad symbol-to-footprint pad numbering for every diode and MOSFET. Do not assume the symbol's `A/K` label alone guarantees the SMA pad mapping. For the SS14 datasheet reference below, pad/terminal 1 is cathode and terminal 2 is anode; confirm the chosen footprint maps that correctly.

---

## 5. Electrical design facts and limits

### Battery

- 1S LiPo.
- 3.7 V nominal.
- About 4.2 V full charge.
- VAAYU report uses 3.0–4.2 V operating range.
- 500 mAh (0.5 Ah), 25C label.
- Label arithmetic: 0.5 Ah × 25C = 12.5 A nameplate current. This is **not a measured, guaranteed continuous current**; actual usable current depends on the exact cell, age, connector, switch, wires and temperature.
- Ideal nominal stored energy: 3.7 V × 0.5 Ah = 1.85 Wh; usable energy is lower.
- Report says loaded battery voltage should remain above about 3.3 V at full throttle, but the full-throttle loaded-voltage test is pending.
- Battery connector is described only as JST in the report; exact JST family/series/pitch is unknown.

### 716 brushed motors — important variability

- VAAYU report specification: four 716 coreless brushed motors, 7 × 16 mm, 3.7 V class.
- Exact manufacturer and exact model are not recorded in the report.
- Do not use the word `716` as a complete electrical specification. Published 716 variants differ greatly. For example, RIC lists one 3.7 V variant with 230 mA rated current / 1 A stall, and a different 3.4 V variant with 750 mA rated / 5.2 A stall. Other suppliers list still different figures.
- **Actual per-motor no-load, loaded and stall current for the user's exact motors was not measured/recorded in the report.**
- Measure actual motor current safely with the exact battery and propeller/motor configuration before finalising MOSFET, diode, switch, connector and copper widths. Do not stall a motor for longer than a safe instrument/test procedure.

Motor mechanical examples (reference only):

- RIC 716D family: 7 mm diameter, 16 mm body length: https://www.ricmotor.com/details/7mm-coreless-motor
- TSL 716 family, includes a mechanical drawing: https://micronixmotor.com/shop/716-coreless-motor-7mm-high-speed-dc-motor/
- Generic 716 example listing: https://bc-robotics.com/shop/716-coreless-motor-3-7v/

### Thrust and flight capability

The report uses a target thrust-to-weight ratio (TWR) of at least 2 as a design guideline:

| All-up mass | Total thrust target | Per-motor target |
|---:|---:|---:|
| 40 g | 80 g-force | 20 g-force |
| 50 g | 100 g-force | 25 g-force |
| 60 g | 120 g-force | 30 g-force |
| 70 g | 140 g-force | 35 g-force |

The existing VAAYU prototype did **not** lift off at full throttle in its documented test. The report ranks insufficient thrust-to-weight and battery sag as leading hypotheses, but mass, per-motor thrust and loaded voltage were not measured. A PCB redesign alone does not prove the aircraft will fly. Do not call the finished board or aircraft flight-ready without measured thrust, loaded battery voltage and safe test results.

### MOSFETs

- Intended type: SI2300-class N-channel MOSFET, SOT-23.
- Gate drive: ESP32 3.3 V PWM.
- The exact manufacturer and orderable suffix for the user's `SI2300` part are not established.
- A published MCC SI2300 datasheet gives one variant's ratings and RDS(on) at 2.5 V gate drive; other vendors/variants have different specifications. Use the exact selected MPN datasheet, not an unrelated SI2300 family PDF.
- Verify RDS(on) at 2.5–3.3 V, package thermal dissipation on the chosen copper layout, drain voltage, pulse current and repetitive switching.
- The report notes the installed prototype marking was read as `S12300`; exact marking/part match was not fully resolved. AO3400A was mentioned in the report as a possible replacement, not an automatic substitution.

Reference: MCC SI2300 datasheet (one vendor variant): https://www.mouser.com/datasheet/2/258/SI2300%28SOT-23%29-V1-1626547.pdf

### SS14 flyback diode

- Intended type: SS14 Schottky, SMA package.
- One common SS14 datasheet class: 40 V repetitive reverse voltage, 1.0 A average forward current.
- That 1 A average rating must be compared with the actual motor current waveform and thermal environment; it is not automatically sufficient merely because the motor is called 716.
- Verify exact manufacturer part, package dimensions, polarity and footprint pad numbers.

Reference datasheet: https://atta.szlcsc.com/upload/public/pdf/source/20250403/6905951034A379A0D2A9772503221837.pdf

### Main power switch — likely design change needed

- Latest Kilo schematic uses E-Switch EG1218 SPDT, wired as SPST: pin 1 = BAT_POS, pin 2/common = SW_POS, pin 3 = NC.
- The EG1218's published DC rating is **0.2 A at 30 VDC**. This is unlikely to be suitable for direct switching of a four-motor battery rail unless actual measured current is shown to be below its rating with adequate margin.
- Do not blindly keep EG1218 as the main motor-battery switch. Select a suitably rated PCB-mount switch for measured continuous and surge/stall current, or use the EG1218 only to control a correctly rated electronic/load switch if an appropriate power stage is designed.
- Verify the exact switch footprint drawing and pin numbering.

References:

- E-Switch EG1218 official drawing/datasheet: https://www.capi-gear.com/catalog/images/gallery/switches/EG1218-datasheet.pdf
- EG1218 drawing with explicit 0.2 A @ 30 VDC: https://assets.rs-online.com/image/upload/v1760392285/Datasheets/2c2f50e74acdd061328cc429d96b63ce.pdf
- India listing confirming 200 mA rating: https://www.digikey.in/en/products/detail/e-switch/EG1218/101726

### Capacitors and decoupling

- C1: 470 µF, 10 V radial electrolytic in latest Kilo report, across SW_POS and GND. Confirm polarity, can diameter, lead pitch, height, ripple-current rating and actual footprint. 10 V is above a 1S 4.2 V maximum but do not use if the system changes to a higher voltage pack.
- C2–C5: 100 nF each, one across each motor terminal (SW_POS to respective Mx_DRIVE). These are motor suppression capacitors per the design recommendation.
- The report recommends 470 µF bulk capacitance near the drivers and 100 nF per motor. Original perfboard prototype did not have recorded local decoupling; the latest schematic adds C2–C5.
- Do not mislabel C2–C5 as logic-rail decouplers; they are across the motor output nodes in this schematic.

---

## 6. Reusable libraries and pre-made resources

Use these as sources of reusable **parts**, not as authority to override the user's physical modules.

### ESP32 DevKit V1, 30-pin

1. Corrected DOIT 30-pin symbol/footprint, MIT license: https://github.com/syauqibilfaqih/ESP32-DevKit-V1-DOIT
2. Alternative ESP32 footprint library: https://github.com/joem/jwm_kicad_footprints_misc.pretty
3. 30-pad TEP footprint reference, 2.54 mm pitch / 25.40 mm row spacing: https://www.theengineeringprojects.com/project-file/component-pcb/esp32-devkit-v1/
4. Pinout: https://lastminuteengineers.com/esp32-pinout-reference/
5. Board outline / SVG reference: https://mischianti.org/doit-esp32-dev-kit-v1-high-resolution-pinout-and-specs/

### MPU / GY-521

1. CGrassin KiCad parts library, MPU6050 module entry: https://github.com/CGrassin/kicad_parts
2. Usini sensor KiCad library: https://github.com/usini/usini_kicad_sensors
3. Addicore example module dimensions/specifications: https://www.addicore.com/collections/all-products/products/gy-521-mpu6050-3-axis-gyroscope-and-accelerometer-imu

Warning: some GY-521 footprints are eight-pin, others differ in geometry or regulator circuitry. Verify the user's actual board.

### MT3608

1. Barafael MT3608 module KiCad library (`hw-045`): https://github.com/barafael/MT3608-module-kicad
2. Kubabuda miscellaneous footprints (lists MT3608 module footprint): https://github.com/kubabuda/misc_footprints

Warning: only use an MT3608 **module** footprint that matches the exact physical board. A bare MT3608 IC package is not the desired part.

### Other drone PCB references

1. Brushed drone controller reference (request access may be required): https://github.com/Muhammad-Asif10710/KiCAD-Drone-Public
2. Micro-drone FC KiCad project; different MCU/IMU architecture, use only for circuit/layout inspiration: https://github.com/MohanrajDS/micro-drone-fc-kicad
3. FLIX2 build/frame/assembly reference; not the same VAAYU hardware: https://github.com/jn7163/flix2
4. Earlier drone board repository, mostly different integrated-board architecture: https://github.com/hasona57/pcb-drone

### Official KiCad libraries

- Symbols: https://gitlab.com/kicad/libraries/kicad-symbols
- Footprints: https://gitlab.com/kicad/libraries/kicad-footprints
- KiCad downloads/documentation: https://www.kicad.org/

### Reuse rule

Prefer standard KiCad symbols/footprints, existing module libraries and exact vendor CAD models. Do not import an entire incompatible drone board. Do not assume a repository footprint has been tested against the user's exact clone. Record its source and license and compare measurements.

---

## 7. PCB layout priorities and design constraints

### Board construction

- Two copper layers.
- Standard inexpensive FR-4 fabrication is acceptable; 1.6 mm thickness may be used if it suits weight/fit and manufacturer capability, but do not use the old draft's board outline without measurement.
- Compact and lightweight, but never sacrifice current capacity, clearances or module fit to minimise area.
- Use standard fabrication rules from the chosen PCB manufacturer.
- Use a continuous, well-connected ground reference with careful high-current return routing. Avoid routing motor-current loops through the sensitive IMU area.
- Use track widths based on measured current, copper weight, allowed temperature rise and actual manufacturer capabilities. Do not use one arbitrary width for every signal and power net.
- Keep high-current loops short and MOSFET-to-motor paths sensible.
- Keep IMU/I²C away from the noisy motor switching nodes and boost converter.
- Put the 470 µF bulk capacitor near the battery/motor-driver supply entry.
- Place motor suppression capacitors close to the motor-driver output connections.
- Keep ESP32 antenna area clear of copper/components and maintain USB access.

### Orientation and connectors

- Mark `VAAYU`, `FRONT`, `M0`, `M1`, `M2`, `M3`, `BAT+`, `5V`, `3V3`, `GND` on silkscreen where space allows.
- Mark battery polarity clearly.
- Mark the IMU X-forward/Y-left orientation.
- Make motor outputs unambiguous and labelled by FLIX motor number/position.
- Check wire-exit direction and plug access for battery/motor connectors.
- Check the ESP32 can be inserted/removed without hitting the MPU, switch, MT3608 or nearby components.
- Only ESP32 and MPU are user-removable modules. MT3608 is permanently soldered.

### Mounting holes / frame

- The report's T1–T4 arm-end 3.5 mm holes are NOT PCB mounting holes.
- Central platform dimensions and PCB mounting-hole positions are unknown.
- Do not invent a mounting-hole pattern.
- If the physical platform is not available for measurement, create a provisional board outline without mounting holes and record this as an open item.
- Produce a 1:1 print/PDF for placing the actual modules and checking fit before ordering.

### Mechanical measurement table to maintain

| Item | Required measurements | Current status |
|---|---|---|
| ESP32 DevKit V1 | Board L×W; row pitch; pin pitch; first-pad orientation; USB/antenna keepout; height | Reference overall 28.2×51.8 mm; 2.54 mm pitch; 25.40 mm row spacing reference; MEASURE exact board |
| MPU breakout | Board L×W; 8-pin pitch/order; hole position; component height; connector overhang | Example 21.2×16.4×3.3 mm excluding pins; MEASURE exact board |
| MT3608 module | Board L×W; pad locations/pitch; pin order; component height; soldering side | UNKNOWN; measure exact module |
| EG1218 or replacement switch | Body/terminal geometry; hole pattern; actuator access; current rating | EG1218 drawing available; current rating only 0.2 A DC; likely replace for battery rail |
| Battery connector | Series, pitch, polarity, current rating, insertion direction | Only described as JST; UNKNOWN exact family |
| Motor connectors | Connector type/pitch or solder-pad geometry; motor wire gauge | 2-pin outputs required; exact physical style UNKNOWN |
| C1 electrolytic | Can diameter, height, pin pitch, polarity | 470 µF / 10 V reported; measure actual part |
| Central frame platform | Usable L×W, mount-hole centres/diameters, board thickness/clearance | UNKNOWN; measure actual frame |

---

## 8. FLIX firmware and motor orientation

### FLIX motor map — preserve

| Motor number | Physical position | Rotation | Propeller |
|---|---|---|---|
| M0 | Rear-left | Counter-clockwise | Type B |
| M1 | Rear-right | Clockwise | Type A |
| M2 | Front-right | Counter-clockwise | Type B |
| M3 | Front-left | Clockwise | Type A |

The PCB must keep this logical GPIO map:

- M0 = GPIO12
- M1 = GPIO13
- M2 = GPIO14
- M3 = GPIO15
- IMU SDA = GPIO21
- IMU SCL = GPIO22

Report states the FLIX PWM is 78 kHz with 10-bit resolution. I²C was bench-tested at 100 kHz. Firmware IMU model is MPU-6500 (`IMU_MODEL` = 1). The MPU WHO_AM_I test returned 0x70 at I²C address 0x68.

### Body axes

- +X = nose / forward.
- +Y = left.
- +Z = upward.
- MPU component side up and near centre.

Do not mirror or rotate the MPU footprint without updating the orientation mark and verifying the resulting axes against the FLIX configuration.

---

## 9. Known unknowns and critical risks — do not hide these

1. **Exact ESP32 clone geometry:** verify socket row spacing and physical pin numbering on the actual DOIT DevKit V1.
2. **MPU clone geometry and power input:** verify its 8-pin order, outline and supply/regulator arrangement. VAAYU's report records operation from 3.3 V, but other GY-521 variants specify a higher VCC input due to an onboard regulator.
3. **MT3608 module:** exact dimensions and pad/pin order unknown. J4 is provisional.
4. **Power switch:** EG1218's 0.2 A DC rating is too low for direct motor-battery switching if the circuit current exceeds that rating. Replace/verify before final PCB.
5. **Motor current:** exact motor manufacturer/model and per-motor stall current unknown. Published 716 motor variants differ significantly. Measure actual motors.
6. **MOSFET part identity and thermal suitability:** exact SI2300 manufacturer/suffix and current capability on the actual PCB unknown. Confirm RDS(on) at 3.3 V gate, thermal dissipation and current.
7. **Flyback diode:** SS14 is 1 A average class; verify based on actual motor current and flyback behavior.
8. **Battery connector and wires:** exact JST series/wire gauge/current rating unknown.
9. **Frame mounting:** central platform dimensions and PCB holes unknown. T1–T4 are arm bores, not PCB holes.
10. **Flight performance:** earlier prototype failed to lift off at full throttle. All-up mass, measured thrust and loaded battery sag remain unresolved in the report. PCB completion does not solve or certify thrust-to-weight.
11. **Fabrication status:** the schematic ERC was reported as clean, but PCB routing/DRC and physical fit tests must be performed on the actual final board.

---

## 10. PCB implementation sequence for Kilo Code

Work in this order. Save a checkpoint after each stage. Keep status reports short.

### Stage 1 — Inspect and back up

- Open the live Cherry Blossom project `Vayu` (same project ID above).
- Inspect current schematic and current PCB state.
- Export/backup current schematic/project before modifying.
- Compare the current KiCad ZIP to the live project; do not overwrite a newer cloud revision with stale files.

### Stage 2 — Verify existing footprints

- ESP32 2×15 female socket geometry and pad numbering.
- MPU 1×8 female socket geometry and orientation.
- MT3608 physical module footprint.
- Switch footprint and rating.
- Battery and motor connectors.
- MOSFET, diode, resistor and capacitor footprints.
- Keep a short table of source URL, dimensions, pitch, pin numbers and fit status.

Reuse existing footprints where they fit. Create a project-local footprint only when no reusable footprint matches. Do not create generic custom models without measurements.

### Stage 3 — Define provisional board outline / placement

- Use actual central frame platform dimensions if supplied.
- Otherwise create a provisional outline; do not invent mounting holes.
- Position ESP32 USB/antenna properly.
- Place MPU centrally and orient axes.
- Place MT3608 away from MPU where practical.
- Arrange four driver channels and four motor outputs logically.
- Place switch and battery connector where accessible.
- Check component heights/physical access.

Generate one 1:1 placement print/PDF for actual-hardware fit checking.

### Stage 4 — Route

- Route battery/motor power first with widths calculated from measured/validated current and fab rules.
- Route MOSFET driver loops and flyback paths.
- Route common ground with attention to motor-return currents.
- Route 5 V and 3.3 V.
- Route I²C away from noisy switching paths.
- Route remaining GPIOs.
- Add GND copper pours and stitching vias as appropriate.
- Avoid unnecessary vias and overcomplicated paths.

### Stage 5 — Check

- Run complete PCB DRC after routing.
- Check no shorts, no unconnected pads, no clearance issues, no missing courtyard/edge violations, no silkscreen over pads, no incorrect diode/MOSFET pad numbering.
- Check ESP32 row spacing and pin mapping against real board.
- Check MPU 8-pin order against real board.
- Check MT3608 pin order against real module.
- Check switch/battery/motor connector ratings against current.
- Review ground-zone connectivity and high-current path widths.

### Stage 6 — Render and fit-check

- Generate 2D layout and 3D preview.
- Include accurate models only where they match actual modules; otherwise show generic models clearly labelled as placeholders.
- Show ESP32 and MPU installed in their sockets.
- Check USB accessibility, antenna clearance, switch reach, connector reach and body/height clashes.
- Print a 1:1 scale drawing and physically place the actual modules on it before ordering.

### Stage 7 — Manufacture package

Only after physical checks and DRC:

- Editable KiCad project (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, required local libraries).
- Gerber files.
- Excellon drill files.
- BOM with exact manufacturer part numbers and quantities.
- Pick-and-place / CPL file if PCBA is required.
- Assembly drawing and 1:1 footprint print.
- DRC report.
- Measurement/verification table.
- Short list of remaining risks.

For PCBA, populate all permanent circuitry but leave the ESP32 and MPU sockets empty so the user inserts those two modules.

---

## 11. Short instruction to the AI agent

Use this file as the project reference. Do not restate it. Inspect the existing live `Vayu` project, use the files in the user's workspace and available KiCad libraries, and proceed through the PCB stages above. Reuse existing footprints and circuit blocks. Do not invent dimensions or electrical ratings. Stop only when a missing physical measurement or safety-critical electrical rating genuinely blocks the next safe step. Save progress after every stage and report concise checkpoints.

---

## 12. Primary source links

### Project / hardware references

- VAAYU GitHub schematic PDF: https://github.com/atharvpanwar-0/vaayu/blob/main/vayu.schematic.pdf
- Cherry Blossom project: https://www.trycherryblossom.com/app/p/jh703hvsrv5k15rtcqernwywss8mv72p
- DOIT ESP32 30-pin pinout: https://lastminuteengineers.com/esp32-pinout-reference/
- DOIT ESP32 physical size/SVG reference: https://mischianti.org/doit-esp32-dev-kit-v1-high-resolution-pinout-and-specs/
- GY-521 representative module: https://www.addicore.com/collections/all-products/products/gy-521-mpu6050-3-axis-gyroscope-and-accelerometer-imu
- 716 motor family: https://www.ricmotor.com/details/7mm-coreless-motor
- SI2300 datasheet example: https://www.mouser.com/datasheet/2/258/SI2300%28SOT-23%29-V1-1626547.pdf
- SS14 datasheet example: https://atta.szlcsc.com/upload/public/pdf/source/20250403/6905951034A379A0D2A9772503221837.pdf
- EG1218 drawing/datasheet: https://www.capi-gear.com/catalog/images/gallery/switches/EG1218-datasheet.pdf

### KiCad reusable libraries

- ESP32 DOIT 30-pin: https://github.com/syauqibilfaqih/ESP32-DevKit-V1-DOIT
- MPU module library: https://github.com/CGrassin/kicad_parts
- MPU sensor library: https://github.com/usini/usini_kicad_sensors
- MT3608 module library: https://github.com/barafael/MT3608-module-kicad
- MT3608 miscellaneous footprint: https://github.com/kubabuda/misc_footprints
- Official symbols: https://gitlab.com/kicad/libraries/kicad-symbols
- Official footprints: https://gitlab.com/kicad/libraries/kicad-footprints

---

**End of reference.** Treat unknown values as unknown. A clean ERC/DRC is necessary but not sufficient: final approval also requires exact module fit, power-component current ratings, and physical fit verification.
