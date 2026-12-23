# Prototyping Slice — THT Components (PRTO_THT)

A prototyping slice, made as a protoboard in the Slice form factor: a
socketed Arduino Nano on the slice core, plated through-hole pad grids at
2.54 mm, adapter lands for 0805, 1206 and SOT-23-6 parts, holes for
two screw terminal blocks for field wiring, and header holes that bring
out the Nano's free pins.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_PRTO_THT_S2L/)

## Connections

The board comes with no header or terminal block fitted: solder wires in, or fit
what suits the circuit. For the 2.54 mm headers J2-J8, straight pins are Sullins
PRPC0nnSAAN-RC, with nn the number of pins (PRPC005SAAN-RC for J5). J9 and J10
take 3.5 mm 4UCON blocks, items 19965 (8-way) and 10689 (12-way).

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J9 | 1–8 | 8-way screw terminal block, 3.5 mm, on the right edge; not connected on the board |
| J10 | 9–20 | 12-way screw terminal block, 3.5 mm, on the right edge; not connected on the board |
| J5 | D6 D7 D8 D9 D10 | pin 1 D6 through pin 5 D10 |
| J7 | D11 D12 D13 | pin 1 D11 through pin 3 D13 |
| J3 | RESET | Nano ~RESET on both pins |
| J2 | 5V | +5V from the slice's buck, all 3 pins |
| J6 | A7 A6 A3 A2 A1 A0 | pin 1 A7 through pin 6 A0 |
| J8 | GND | logic ground, all 3 pins |
| J4 | AREF | Nano AREF on both pins |

J9 and J10 connect to nothing, are not on the schematic, and their references
are not printed on the board. Pads numbered 1–20 at the right of the pad grids
carry the same numbers, for wiring a circuit to its terminal by hand. In the large pad grid, the two
rows at its top and the two at its bottom, marked GND, are logic ground;
every other grid and adapter pad is unconnected.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop (1 kΩ in series, 100 kΩ to GND) |
| D3 | INT | bus INT |
| D4 | SYNC | bus SYNC |
| D5 | LED | status LED (WS2812B, D1) |
| D6–D10 | D6–D10 | J5 |
| D11–D13 | D11–D13 | J7 |
| A0–A3, A6, A7 | A0–A3, A6, A7 | J6 |
| A4, A5 | I2C_DAT, I2C_CLK | bus I2C |

The Nano's VIN and 3V3 pins are not connected; it runs from the slice's
+5V.

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Prototyping / THT Components / SLC_PRTO_THT / G3 r1 12-2026".
- Hand parts: A1 (Arduino A000005), D1 and J1 (Sullins PPTC101LGBN-RC).
- Assembly: snap the JLC panel's rails off and sand the edge before soldering
  the hand parts; a break-off tab sits partly in front of D1.
- Tested: none recorded.
- Known issues: [#7](https://github.com/feastorg/Slice_PRTO_THT_S2L/issues/7)
  (the template's input parts, which this board lacks).

## Use

Firmware: none yet. A sketch for this board reads the e-stop (D2) with no
internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
