# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | MANO G | **Reg. No.:** | 26009838 |
|---|---|---|---|
| **Date:** | 30/11/2026 | **Batch / Section:** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="662" height="366" alt="image" src="https://github.com/user-attachments/assets/ab64b6d8-bc93-4696-9498-a3a604f36054" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="626" height="291" alt="image" src="https://github.com/user-attachments/assets/3cc9825a-894a-4112-b0d4-3e51a0885a30" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="684" height="334" alt="image" src="https://github.com/user-attachments/assets/c4c6e478-c5fb-4cdd-acea-88e73918246d" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="670" height="296" alt="image" src="https://github.com/user-attachments/assets/fa3dac13-23f3-41b1-9472-63c6ea570d1d" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = __300__ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 20.0 | 9.95 |
| 2 | 30.0 | 10.02 |
| 3 | 40.0 | 10.08 |
| 4 | 50.0 | 10.14 |
| 5 | 60.0 | 10.20 |
| 6 | 70.0 | 10.26 |

### B. Load regulation (Vin = __30__ V, constant; VNL = ____10.2____ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 100 | 10.18 |
| 2 | 200 | 10.20 |
| 3 | 300 | 10.20 |
| 4 | 400 | 10.21 |
| 5 | 500 | 10.21 |
| 6 | 600 | 10.21 |
## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="202" height="192" alt="image" src="https://github.com/user-attachments/assets/c613908d-d5c0-4332-9e84-a05a9359e790" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="215" height="182" alt="image" src="https://github.com/user-attachments/assets/f20af8db-2a0c-416a-938d-0a1b6f8c2e24" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
