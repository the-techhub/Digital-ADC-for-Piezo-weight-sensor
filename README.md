Digital ADC for a Piezoelectric Weight Sensor

A microcontroller-free dual-slope analog-to-digital converter designed and simulated in Proteus for reading out a piezoelectric weight sensor. The design uses only discrete building blocks: an integrator, a comparator, counters, and logic gates. Results appear on a 3-digit display.

How it works: The integrator ramps up on the input signal for a fixed time, then ramps down against a reference. The counter measures the ramp-down time, which is proportional to the input, and the result is displayed as a digital value.

Simulation results

Linearity within ±1.6 counts
0.7% gain error
Reading drift under 400 counts for a 20% change in capacitor value

Tools: Proteus

Contents: Proteus project, schematic, simulation waveforms, and measurement data.
