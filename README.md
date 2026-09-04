# NE555 Digital Pulse Counter

A digital pulse counting system designed and simulated using NE555 timer ICs and CD4026 decade counter ICs.

## Digital Systems Course — Team Project

This project presents the design, simulation, and hardware implementation of a digital pulse counter capable of measuring the number of pulses generated during a fixed one-second measurement interval.

The system was developed as a **team project in collaboration between Erfan Faghihi and Arghavan Memari**.

The circuit was initially designed and verified in Proteus Design Suite and was subsequently implemented on a physical breadboard.

---

# Project Overview

The main purpose of this project is to demonstrate the practical implementation of pulse generation, time-window control, digital counting, and numerical display using discrete digital logic components.

The system consists of several functional sections:

- NE555 Pulse Generator
- Timing and Measurement Interval Circuit
- AND Gate Control Logic
- CD4026 Decade Counter Stages
- Seven Segment Display Units

The generated pulses are counted only during a predefined one-second interval, and the final count is displayed on four seven-segment displays.

---

# Circuit Architecture

The complete system is divided into the following functional blocks:

## 1. NE555 Pulse Generator

The first NE555 timer is configured as an **astable oscillator**.

It generates a continuous train of digital pulses that serves as the input signal for the counter section.

![NE555 Pulse Generator](images/02_NE555_Pulse_Generator.png)

---

## 2. Measurement Interval & AND Gate Control

The timing section generates the measurement window used to define the counting interval.

An AND gate is used to control the flow of generated pulses. Pulses are allowed to reach the counter only while the measurement window is active.

![AND Gate](images/04_AND_Gate.png)

---

## 3. CD4026 Counter Section

The counting stage consists of **four CD4026 decade counter ICs** connected in cascade.

Each CD4026:

- Counts incoming pulses
- Provides decade counting
- Directly drives a seven-segment display
- Passes the carry signal to the next counter stage

This configuration allows the circuit to display values from `0000` to `9999`.

![CD4026 Counter](images/05_CD4026_Counter.png)

---

## 4. Seven Segment Display

Four seven-segment displays are used to show the measured pulse count.

Each display is driven directly by its corresponding CD4026 counter.

![Seven Segment Display](images/06_Seven_Segment_Display.png)

---

# Hardware Implementation

After verifying the circuit in Proteus, the complete system was assembled and tested on a breadboard.

The hardware implementation includes the pulse generator, timing circuit, counter stages, logic gates, and four-digit display.

![Full Circuit](images/01_Full_Circuit.png)

---

# Power Supply

An Arduino board is used **only as a 5V power supply source** for the circuit.

The Arduino does not perform any:

- Counting
- Processing
- Control
- Signal generation

All timing, counting, and logic operations are performed using the hardware components of the circuit.

![Arduino Power Supply](images/07_Arduino_Power_Module.png)

---

# Simulation

The complete circuit was designed and tested using **Proteus Design Suite** before hardware implementation.

The simulation was used to verify:

- Pulse generation
- Measurement interval control
- Pulse counting
- Counter cascading
- Seven-segment display operation

The Proteus project and demonstration video are included in the repository.

---

# Components Used

| Component | Function |
|---|---|
| NE555 Timer IC | Pulse generation and timing |
| CD4026 Decade Counter | Pulse counting and display driving |
| Seven Segment Display | Numerical output |
| AND Gate IC | Counting window control |
| Resistors | Timing and circuit configuration |
| Capacitors | Timing and filtering |
| Arduino Board | 5V power supply only |
| Breadboard | Hardware implementation |

---

# Results

The implemented system successfully demonstrates:

- Pulse generation using NE555
- One-second measurement interval
- Controlled pulse counting
- Cascaded decade counting
- Four-digit numerical display
- Proteus simulation and practical hardware implementation

---

# Repository Structure

The repository contains:

| Folder / File | Description |
|---|---|
| `Images` | Circuit and hardware implementation images |
| `simulation` | Proteus simulation files |
| `demo` | Demonstration video |
| `documentation` | Project documentation |

---

# How to Run the Simulation

1. Install **Proteus Design Suite**.
2. Open the Proteus project located in the `simulation` folder.
3. Start the simulation.
4. Observe the generated pulses and measurement interval.
5. Monitor the four seven-segment displays to see the counted pulses.

---

# Conclusion

This project demonstrates the design and implementation of a digital pulse counter using fundamental timer, logic, and counter ICs.

By combining **NE555 timers, AND gate logic, CD4026 decade counters, and seven-segment displays**, the system provides a practical example of digital pulse measurement without relying on a microcontroller for the counting process.

The project provided practical experience in:

- Digital circuit design
- Timer configuration
- Counter circuits
- Logic gate control
- Proteus simulation
- Breadboard implementation
- Hardware testing
- Team-based engineering

---

# Team

**Team Members:**

- [Erfan Feghhi](https://github.com/erfan-feghhi)
- [Arghavan Memari](https://github.com/arghavanmemari)

**Course:** Digital Systems  
**Project Type:** Team Project
