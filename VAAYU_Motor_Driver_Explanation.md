# VAAYU — Motor Driver Circuit: Mechanism, Principles & Component Roles

Complete technical breakdown of the low-side N-channel MOSFET driver used on each VAAYU motor channel (M0–M3). All four channels are electrically identical.

---

## 1. System-Level Overview

VAAYU is a 1S LiPo-powered brushed quadcopter. Each motor is driven by an independent **low-side switch**. The ESP32 microcontroller outputs a PWM signal to the MOSFET gate; the MOSFET connects the motor negative terminal to ground; the motor positive terminal is permanently tied to the switched battery rail `SW_POS`.

When the MOSFET is ON, current flows through the motor and it spins. When OFF, current stops and the motor coasts. By varying the PWM duty cycle, the average motor voltage — and therefore speed — is controlled independently for all four motors.

```
POWER FLOW (single channel, e.g. M0):

Battery 1S LiPo (3.7–4.2 V)
        │
        ▼
J5 ─ Battery Connector  (BAT_POS / GND)
        │
        ▼
SW1 ─ Power Slide Switch  (BAT_POS → SW_POS)
        │
        ▼
SW_POS ──────────────────────────────────────┐
                                             │
                                             ▼
                                      J6 Pin 1 ── Motor +
                                             │
                                             ▼
                                      M0_DRIVE ─ Motor −
                                             │
                                             ▼
                                      Q1 Drain ─ Q1 Source ─ GND
                                             ▲
                                             │
                                      Gate ← R1 (100Ω) ← ESP32 GPIO12
                                             ▲
                                             │
                                      Gate ← R5 (10kΩ) ── GND
                                             │
                                      C2 (100nF): SW_POS ↔ M0_DRIVE
                                             │
                                      D1 (SS14): Anode@M0_DRIVE, Cathode@SW_POS

MT3608 BOOST (separate rail):
J4 Pin 1 (SW_POS) → MT3608 IN+ ──→ 5 V out ──→ ESP32 VIN
J4 Pin 2 (GND)    → MT3608 IN− ──→ GND
```

---

## 2. Channel Block Diagram

```mermaid
flowchart TB
    subgraph Power["POWER RAIL — SW_POS"]
        BAT["Battery + (BAT_POS)"]
        SW["SW1 Slide Switch"]
        SWP["SW_POS ~3.7–4.2 V"]
    end

    subgraph MCU["ESP32 CONTROL — GPIO12 / M0_GATE"]
        G["PWM Output 3.3 V logic"]
    end

    subgraph Driver["DRIVER CHANNEL M0"]
        R["R1 — 100 Ω Gate Resistor"]
        Q["Q1 — SI2300 N-MOSFET (SOT-23)"]
        RD["R5 — 10 kΩ Gate Pull-down"]
        D["D1 — SS14 Schottky Flyback Diode"]
        C["C2 — 100 nF Decoupling Cap"]
        J["J6 — 2-Pin Motor Connector"]
    end

    subgraph Motor["BRUSHED MOTOR (Inductive Load)"]
        M["Motor Coil (L + R)"]
    end

    subgraph GND["COMMON GROUND"]
        GN["GND — System Return"]
    end

    BAT --> SW --> SWP
    SWP --> J
    G --> R --> Q
    Q --> J
    SWP --> D --> Q
    SWP --> C --> Q
    Q -.->|Source terminal| GN
    RD -.->|Gate-to-ground| GN
    J -.->|Pin 2| M
    J -.->|Pin 1| SWP
    M -.->|Inductive kickback current| D
    style Q fill:#e1f5e1,stroke:#2e7d32,stroke-width:2px
    style D fill:#ffebee,stroke:#c62828,stroke-width:2px
```

---

## 3. Complete Component Bill (One Channel)

| Ref | Value | Package | Function | Critical? |
|-----|-------|---------|----------|-----------|
| **Q1** | SI2300 | SOT-23 | Main switching MOSFET | YES |
| **D1** | SS14 | SMA | Flyback / freewheeling diode | YES |
| **R1** | 100 Ω | 0603 | Gate series resistor | YES |
| **R5** | 10 kΩ | 0603 | Gate-to-ground pull-down | YES |
| **C2** | 100 nF | 0603 | Drain-node decoupling | YES |
| **J6** | 2×1 header | 2.54 mm | Motor output connector | YES |

---

## 4. Detailed Component Roles

### Q1 — SI2300 N-Channel MOSFET (The Switch)
The SI2300 is a logic-level N-channel enhancement MOSFET in SOT-23.
- **Gate (G)** receives the PWM signal from ESP32 GPIO12 through R1.
- **Source (S)** connects directly to system GND.
- **Drain (D)** connects to the motor negative terminal (`M0_DRIVE`).

**Operation:** When `Vgs` (gate-to-source voltage) exceeds the threshold (~1 V typical), the MOSFET channel opens and current flows from drain to source. With 3.3 V from the ESP32, `Vgs` is well above threshold, so Q1 saturates hard. `Rds(on)` is low (tens of milliohms), so conduction loss `P = I² × Rds(on)` is small and the MOSFET stays cool for small coreless motors.

**Why low-side?** The source is pinned to GND, making gate drive simple — the ESP32 only needs to swing 0–3.3 V relative to ground. A high-side switch would need a gate voltage above the battery rail.

### R1 — 100 Ω Gate Resistor (The Speed Limiter)
Placed between ESP32 GPIO and Q1 gate.
- Limits the instantaneous charging current into the MOSFET gate capacitance (`Ciss`).
- Controls `dV/dt` at turn-on and turn-off, reducing electromagnetic interference (EMI) and parasitic ringing on the gate trace.
- Forms an RC time constant with gate capacitance: `τ = R × Cg`. For `Cg ≈ 200 pF`, `τ ≈ 20 ns` — fast enough for kHz PWM but slow enough to avoid voltage overshoot.
- Without R1, the ESP32 GPIO would drive the gate directly, risking current spikes and oscillation.

### R5 — 10 kΩ Gate Pull-down (The Safety Brake)
Connects Q1 gate to GND.
- Ensures Q1 is **off** whenever the ESP32 GPIO is floating (during bootloader, reset, programming, or if a GPIO is accidentally configured as input).
- Prevents the gate from picking up noise and partially turning on the MOSFET, which would cause the motor to spin unexpectedly or the MOSFET to overheat in the linear region.
- 10 kΩ is high enough that it does not fight the ESP32 during normal PWM, but low enough to bleed gate charge quickly.

### D1 — SS14 Schottky Flyback Diode (The Protector)
**This is the most safety-critical passive component.**
- Anode connects to `M0_DRIVE` (Q1 drain).
- Cathode connects to `SW_POS` (battery +).

**Why it exists:** A brushed motor is a large inductor. Current through an inductor cannot change instantly. When Q1 turns OFF, the motor current tries to keep flowing, forcing the drain voltage upward rapidly (`V = L × di/dt`). Without a path, this voltage spikes to tens or hundreds of volts, exceeding the SI2300 `Vds` rating and destroying the MOSFET.

**Flyback action:** When `Vdrain > SW_POS + Vf` (~0.3–0.4 V for SS14 Schottky), D1 conducts. The current circulates: Motor → D1 → SW_POS → battery/capacitors → Motor. The voltage is clamped to roughly `SW_POS + 0.4 V`, keeping Q1 safe.

**Schottky vs. standard diode:** SS14 has a very low forward voltage (~0.4 V vs ~0.7 V for silicon) and fast reverse recovery, reducing power loss during the flyback period and responding faster to the spike.

### C2 — 100 nF Decoupling Capacitor (The Noise Filter)
Connected between `SW_POS` and `M0_DRIVE`.
- Acts as a local charge reservoir right at the switching node.
- Absorbs high-frequency noise generated by MOSFET switching and motor commutation.
- Prevents voltage dips on `SW_POS` when the motor suddenly draws current.
- Keeps the switching loop small, reducing radiated EMI.
- Must be placed physically close to Q1 drain and the motor connector.

### J6 — 2-Pin Motor Connector (The Output)
- Pin 1: `SW_POS` — motor positive terminal (always powered when switch is on).
- Pin 2: `M0_DRIVE` — motor negative terminal (switched by Q1).
- Reversing the motor wires at this connector reverses motor rotation direction.

---

## 5. Switching Cycle — Step-by-Step

### Phase 1: OFF (GPIO = 0 V)
```text
ESP32 GPIO12: 0 V
R5 pull-down: holds Q1 gate at GND
Q1 Vgs: 0 V → Q1 is OFF (open circuit)
Q1 drain: floats high toward SW_POS through motor resistance
Motor current: 0 → motor coasts / stops
Power dissipation: ~0 W (ideal)
```

### Phase 2: Turn-ON Transition (GPIO rises 0 → 3.3 V)
```text
ESP32 GPIO12: rises to 3.3 V
R1: limits gate charge current (I = dV/dt × Cg)
Q1 Vgs: rises past Vth (~1 V) → channel begins conducting
Q1 Vds: falls from ~SW_POS toward I × Rds(on)
Motor current: ramps up from 0 to operating current
Time scale: microseconds (set by R1 × Cg)
```

### Phase 3: ON (GPIO = 3.3 V steady)
```text
Q1 Vgs: 3.3 V → Q1 fully enhanced (saturated)
Q1 Rds(on): ~50–100 mΩ (SI2300 typical)
Motor current: determined by motor resistance and load
Voltage drop across Q1: small (millivolts to tens of millivolts)
Power in Q1: P = I² × Rds(on) — small, MOSFET stays cool
Motor: spins at full speed for this PWM slice
```

### Phase 4: PWM Chopping (Duty Cycle Control)
The ESP32 repeats phases 2–3 at the PWM frequency (e.g., 1 kHz–20 kHz).

```
Duty Cycle   Average Motor Voltage   Motor Behavior
───────────────────────────────────────────────────
100%         SW_POS (~3.7–4.2 V)     Full speed
75%          ~0.75 × SW_POS          Fast
50%          ~0.5 × SW_POS           Medium
25%          ~0.25 × SW_POS          Slow
0%           0 V                      Off / stopped
```

Because the motor has mechanical inertia and electrical inductance, it smooths the PWM into a continuous rotation speed proportional to the average voltage.

### Phase 5: Turn-OFF Transition (GPIO falls 3.3 → 0 V)
```text
ESP32 GPIO12: falls to 0 V
R1 + R5: discharge Q1 gate capacitance to GND
Q1 Vgs: falls below Vth → Q1 turns OFF
Q1 drain: voltage rises as motor inductance resists current change
Inductive spike: drain voltage attempts to rise above SW_POS
D1: conducts when Vdrain > SW_POS + 0.4 V, clamping the spike
Motor current: freewheels through D1, gradually decaying
Energy: dissipated in D1 forward voltage and motor resistance
```

### Phase 6: Flyback (Free-Wheeling)
```text
Current path: Motor(−) → D1 anode → D1 cathode → SW_POS → battery/C1 → Motor(+)
Voltage at Q1 drain: clamped to ~SW_POS + 0.4 V (safe)
Time scale: microseconds to tens of microseconds, depending on motor L and current
```

---

## 6. Timing Waveform Diagram

```mermaid
timeline
    title One PWM Cycle — MOSFET Gate, Drain Voltage, Motor Current
    section t0–t1 : GPIO LOW
        GPIO : 0 V ──┐
        Q1 Gate : 0 V
        Q1 : OFF
        Vdrain : High (~SW_POS)
        Motor Current : 0
    section t1–t2 : Turn-ON
        GPIO : rises 0→3.3 V
        Q1 Gate : charging through R1
        Q1 : entering saturation
        Vdrain : falling rapidly
        Motor Current : rising
    section t2–t3 : PWM ON
        GPIO : 3.3 V ──┐
        Q1 Gate : 3.3 V
        Q1 : ON (Rds_on)
        Vdrain : ~I × Rds(on) (near 0 V)
        Motor Current : steady at operating value
    section t3–t4 : Turn-OFF
        GPIO : falls 3.3→0 V
        Q1 Gate : discharging
        Q1 : turning OFF
        Vdrain : SPIKING UPWARD
        D1 : starts conducting
    section t4–t5 : Flyback
        GPIO : 0 V
        Q1 : OFF
        Vdrain : clamped ~SW_POS + 0.4 V
        Motor Current : decaying through D1
    section t5 : cycle repeats
        GPIO : next PWM edge
```

---

## 7. Current Path Diagrams

### Path A — Motor Driving (Q1 ON)
```mermaid
flowchart LR
    BAT["Battery + (BAT_POS)"]
    SWP["SW_POS Rail"]
    J1["J6 Pin 1 — Motor +"]
    M["Motor Winding"]
    J2["J6 Pin 2 — M0_DRIVE"]
    Q["Q1 Drain → Source"]
    GN["GND"]

    BAT --> SWP --> J1 --> M --> J2 --> Q --> GN
    linkStyle 0,1,2,3,4,5 stroke:#00aa00,stroke-width:3px
    style Q fill:#e1f5e1,stroke:#2e7d32
```

### Path B — Flyback / Freewheeling (Q1 OFF, D1 conducting)
```mermaid
flowchart LR
    M["Motor Winding (− terminal)"]
    D["D1 SS14 — Anode → Cathode"]
    SWP["SW_POS (+ battery rail)"]
    C1["C1 470 µF Bulk Cap"]
    BAT["Battery +"]

    M -->|Inductive current continues| D --> SWP --> C1 --> BAT
    linkStyle 0,1,2 stroke:#ff5252,stroke-width:3px
    style D fill:#ffebee,stroke:#c62828
```

---

## 8. All Four Channels — Identical by Design

The VAAYU schematic netlist confirms J6–J9 are electrically identical. No channel has "extra" components.

| Channel | Motor Position | Direction | ESP32 GPIO | Gate R | Pull-down | MOSFET | Flyback Diode | Decoupling Cap | Connector |
|---------|---------------|-----------|------------|--------|-----------|--------|---------------|----------------|-----------|
| **M0** | Rear Left | Counter-Clockwise | GPIO12 | R1 100 Ω | R5 10 kΩ | Q1 SI2300 | D1 SS14 | C2 100 nF | J6 |
| **M1** | Rear Right | Clockwise | GPIO13 | R2 100 Ω | R6 10 kΩ | Q2 SI2300 | D2 SS14 | C3 100 nF | J7 |
| **M2** | Front Right | Counter-Clockwise | GPIO14 | R3 100 Ω | R7 10 kΩ | Q3 SI2300 | D3 SS14 | C4 100 nF | J8 |
| **M3** | Front Left | Clockwise | GPIO15 | R4 100 Ω | R8 10 kΩ | Q4 SI2300 | D4 SS14 | C5 100 nF | J9 |

**Answer to "is J6 more complex?"**: No. J6 is not more complex than J7–J9. Every channel has exactly one MOSFET, one diode, one gate resistor, one pull-down, one decoupling capacitor, and one 2-pin connector. If J6 appears denser in a photograph, that is a PCB layout/routing artifact (trace crowding, copper fill, or component placement proximity), not a schematic difference. Adding extra components to only J6 would be unnecessary and would unbalance the quadcopter's motor mixing.

---

## 9. Layout Guidelines (Physical Implementation)

| Guideline | Reason |
|-----------|--------|
| **SW_POS trace width: 1.0 mm** | Carries combined battery current to all four motors and MT3608. Wide trace reduces resistance and heating. |
| **M0_DRIVE trace width: 0.75 mm** | Carries individual motor current. Wide enough for stall current of small coreless motors. |
| **Gate resistors close to MOSFET** | Minimizes gate loop inductance, reduces ringing. |
| **Decoupling caps close to Q1 drain/source** | Smallest possible high-frequency current loop = less EMI. |
| **Motor switching traces away from I²C** | GPIO21 (SDA) and GPIO22 (SCL) to MPU are sensitive; motor dV/dt can couple noise into I²C. |
| **Common GND plane** | All MOSFET sources, capacitor negatives, battery negative, and MPU GND share one solid ground. |
| **D1 cathode close to SW_POS** | Shortest clamp path protects Q1 most effectively. |

---

## 10. Safety Warnings & Unverified Items

1. **Motor stall current not measured.** The SI2300, SS14, J5 battery connector, SW1 switch, and J6–J9 motor connectors are selected for small 7 mm coreless motors, but actual stall current must be measured and compared against component ratings before flight.

2. **1S LiPo voltage range:** 3.0 V (discharged) to 4.2 V (fully charged). The ESP32 VIN regulator (on the DevKit module, typically AMS1117) needs ~3.6 V+ to regulate 3.3 V reliably. If the battery sags below that during motor spin-up, the ESP32 may brown out.

3. **MT3608 output:** Must be trimmed to ~5.0 V before connecting to ESP32 VIN. Never apply >5.5 V to VIN or any voltage to the ESP32 3V3 rail.

4. **Never connect battery voltage directly to MPU VCC.** MPU is powered from ESP32 3.3 V only. Battery voltage (`BAT_POS` / `SW_POS`) must never touch the MPU or ESP32 3V3 pins.

5. **DRC is clean (0 errors, 0 warnings)** but physical fit of ESP32 DevKit V1 and MPU breakout on the sockets has not been verified with a 1:1 print.

---

## 11. Bottom Line

The VAAYU motor driver is a classic **low-side N-channel MOSFET switch** with:
- Logic-level gate drive direct from ESP32 (3.3 V),
- Gate speed control and ringing suppression (R1),
- Safe OFF-state default (R5 pull-down),
- Inductive kickback protection (SS14 Schottky D1),
- Local noise decoupling (100 nF C2).

All four motor channels (M0–M3) are identical copies. J6 requires no extra complexity. The circuit is electrically sound for small brushed motors pending actual current measurements and physical fit verification.
