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
| J9 | 1–8 | 8-way screw terminal block, 3.5 mm, on the right edge; each way wired to the grid pad with its number |
| J10 | 9–20 | 12-way screw terminal block, 3.5 mm, on the right edge; each way wired to the grid pad with its number |
| J5 | D6 D7 D8 D9 D10 | pin 1 D6 through pin 5 D10 |
| J7 | D11 D12 D13 | pin 1 D11 through pin 3 D13 |
| J3 | RESET | Nano ~RESET on both pins |
| J2 | 5V | +5V from the slice's buck, all 3 pins |
| J6 | A7 A6 A3 A2 A1 A0 | pin 1 A7 through pin 6 A0 |
| J8 | GND | logic ground, all 3 pins |
| J4 | AREF | Nano AREF on both pins |

**J9 and J10 are wired to the grid.** Each terminal joins the grid pad with the
same number, 1–20, at the right of the pad grids, by a 1.0 mm track on the back:
about 2 A for a 10 °C rise (IPC-2221, 1 oz). They are not on the schematic, and
their references are not printed on the board.

In the large pad grid, the two rows at its top and the two at its bottom, marked
GND, are logic ground. A grid pad with no number and no mark stands alone.

**The adapters:** each land of the 0805, 1206 and SOT-23-6 adapters goes to its
own hole beside it. The two 1206 places in one adapter are in series, and the
joint between them has no hole.

**30 V DC at most, never mains,** on the grids and the screw terminals.

**The grid holes are 0.76 mm:** they take wire and most component leads, but not
0.64 mm square header pins. J2-J8 and the adapters' holes are 1.0 mm.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | E_STOP_D2 | E-stop input, LOW = stop, through the buffer U2 |
| D3 | INT/D3 | bus INT, through JP3 |
| D4 | SYNC/D4 | bus SYNC, through JP4 |
| D5 | LED | status LED (WS2812B, D1) |
| D6–D10 | D6–D10 | J5 |
| D11–D13 | D11–D13 | J7 |
| A0–A3, A6, A7 | A0–A3, A6, A7 | J6 |
| A4 | I2C_DAT/A4 | bus I2C SDA, through JP2 |
| A5 | I2C_CLK/A5 | bus I2C SCL, through JP1 |

**D2 is the stack's e-stop. Never make it an output and never switch its pull-up on. Do not run
example sketches that use pins 2 to 5:** D3, D4 and D5 are INT, SYNC and the status LED.
U2 keeps such a sketch from holding the other Slices at run, but this Slice would no longer see a stop.

JP1–JP4, named on the silkscreen beside "JP: BUS", are solder jumpers, bridged
as made. Cut one to free its Nano pin from the bus.

The Nano's VIN and 3V3 pins are not connected; it runs from the slice's
+5V.

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Prototyping / THT Components / SLC_PRTO_THT / G3 r1 12-2026".
- Hand parts: A1 (Arduino A000005) in two 1x15 2.54 mm female headers (Sullins PPTC151LFBN-RC or
  equal), D1 and J1 (Sullins PPTC101LGBN-RC). JLC places the other 15 parts, all on the back.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering
  the hand parts; a break-off tab sits partly in front of D1.
- Tested: none recorded.
- Known issues: [#7](https://github.com/feastorg/Slice_PRTO_THT_S2L/issues/7)
  (the template's input parts, which this board lacks).

## Use

**Fit the Loaf's printed guide, supply off, and check that pin 1 meets pin 1.** One pin off puts 12 V
on the bus lines.

**USB does not feed the Loaf.** On USB alone, everything on this Slice's +5V runs from the PC's
port. The Nano's own fuse is 500 mA. D3 keeps USB off the +12V bus, apart from its leakage
(B340A: 0.5 mA at most at 25 °C, 20 mA at 100 °C), and the buck stays off until the bus has 7 to 8 V.

Firmware: only a bench test sketch, a PlatformIO project in `firmware/`. Once a
second it prints the e-stop input on serial and shows it on the status LED, for the
steps of [`docs/testing.md`](docs/testing.md). It has not run on hardware.
Your own sketch must read the e-stop (D2) with no
internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
