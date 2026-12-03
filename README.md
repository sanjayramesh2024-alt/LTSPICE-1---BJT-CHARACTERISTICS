# Common Emitter BJT Characteristics (2N2222)

LTspice simulation analyzing the DC input and output characteristics of an **NPN Bipolar Junction Transistor (2N2222)** in a **Common Emitter (CE)** configuration.

## Circuit Schematic
![Common Emitter Schematic](bjt%201%20schematic.png)

## Input Characteristics (Ib vs. Vbe)
![Input Characteristics](bjt%20input%20waveform.png)
* **Cutoff (Vbe < 0.6 V):** Negligible base current flows.
* **Forward Active (Vbe >= 0.65 V):** Base-emitter junction turns on, showing exponential diode-like current growth.

## Output Characteristics (Ic vs. Vce)
![Output Characteristics](bjt%20output%20waveform.png)
* **Saturation Region (Vce < 0.8 V):** Collector current rises linearly with Vce.
* **Active Region (Vce > 0.8 V):** Collector current levels off and remains nearly constant (Ic = Beta * Ib).

## How to Run
1. Download `exp 1 analog.asc`.
2. Open in **LTspice** and click **Run**.
