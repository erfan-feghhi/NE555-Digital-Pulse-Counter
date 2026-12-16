![Digital Pulse Counter](docs/banner.svg)

**How many pulses arrive in one second?** This breadboard circuit gates a pulse train for one second, counts the pulses and displays the total across four seven-segment digits. All counting takes place in discrete hardware.

[Proteus project](simulation%20in%20proteus/NE555%20Digital%20Pulse%20Counter.pdsprj) · [Simulation video (MP4)](https://github.com/arghavanmemari/NE555-Digital-Pulse-Counter/blob/main/Simulation/Simulation_Result.mp4) · [Portfolio](https://erfan-feghhi.github.io/projects/pulse-counter.html)

![Complete counter with four seven-segment digits and timer circuitry](images/01_Full_Circuit.png)

## Signal path

| Stage | What happens | Circuit detail |
| --- | --- | --- |
| 1 · Generate | An NE555 in astable mode produces the input pulse train. | [Pulse generator](images/02_NE555_Pulse_Generator.png) |
| 2 · Gate | A second timing stage enables the AND gate for a one-second interval. | [Gate logic](images/04_AND_Gate.png) |
| 3 · Count | Four cascaded CD4026 counters advance the units, tens, hundreds and thousands digits. | [Counter stages](images/05_CD4026_Counter.png) |
| 4 · Display | The seven-segment displays show a four-digit count from 0000 to 9999. | [Readout](images/06_Seven_Segment_Display.png) |

The [Arduino board](images/07_Arduino_Power_Module.png) supplies 5 V only. The timers and counters operate without an Arduino sketch.

## Run the simulation

1. Open [NE555 Digital Pulse Counter.pdsprj](simulation%20in%20proteus/NE555%20Digital%20Pulse%20Counter.pdsprj) in Proteus and start the simulation.
2. Follow the pulses through the AND gate during the measurement interval.
3. Read the display when the gate closes. For example, 125 pulses inside the window give a reading of `0125`.

The [simulation recording](https://github.com/arghavanmemari/NE555-Digital-Pulse-Counter/blob/main/Simulation/Simulation_Result.mp4) is hosted in teammate **Arghavan Memari’s** repository for this shared project.

<details>
<summary>More photos and timing calculations</summary>

![Second view of the counter assembly](images/Full_Circuit2.png)

[Open the original NE555 timing calculation (Persian)](images/Screenshot%202026-09-04%20103654.png)

</details>

---

**Project team**

[Erfan Feghhi](https://github.com/erfan-feghhi) · [Arghavan Memari](https://github.com/arghavanmemari)

Digital Systems · Shahid Beheshti University · Spring 2025
