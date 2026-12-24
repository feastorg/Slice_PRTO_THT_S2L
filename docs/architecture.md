---
title: "Architecture Overview"
description: "How the THT prototyping slice is built: the slice core and what it adds."
---

The connectors, the pin map and the limits are in the
[README](https://github.com/feastorg/Slice_PRTO_THT_S2L#readme).

## The slice core

- **Supply:** +12V from the bus to +5V through U1, an AP63205 buck. It feeds the
  Nano through its 5V pin, and the status LED D1.
- **Grounds:** the bus ground (GNDPWR) and the logic ground (GND) meet only at NT1,
  beside the buck.
- **E-stop:** the bus line reaches D2 through R1 (1 kΩ). R2 (100 kΩ) pulls D2 low,
  so an open line reads stop. Nothing on the board acts on it by itself: the
  sketch must, and so must any circuit you add that can move, heat or switch.
- **Bus:** I2C (A4, A5), INT (D3) and SYNC (D4) go straight to the bus socket.

## What this board adds

- Two grids of plated holes at 2.54 mm. Four rows of the large one are GND.
- Adapter lands for six 0805, four 1206 and two SOT-23-6 parts, each land with a
  track to its hole.
- J2-J8, header holes for the Nano's free pins, +5V and GND. The Nano's 3V3 and
  VIN pins go nowhere.
- J9 and J10, places for screw terminals, each way tied to a numbered grid pad.
