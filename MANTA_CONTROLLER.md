# Manta / DragonRise Generic USB Gamepad

Support for the generic USB gamepad with VID `0x081F` / PID `0xE401` (commonly sold
as "USB Gamepad", "Unlicensed SNES controller", or under the Manta brand).

## Files Changed

- `src/input.h` — added `MANTA_VID`, `MANTA_PID` defines and `input_manta_report()` declaration
- `src/input.c` — added `input_manta_report()` implementation
- `src/main.cpp` — controller report callback routes this VID/PID to the new handler

## Why a Dedicated Handler

The generic `input_gamepad_report()` expects report bytes in the order
`[buttons_lo, buttons_hi, x_axis, y_axis, ...]`. This device sends a different
layout that required mapping through a diagnostic process.

## Confirmed HID Report Layout

Determined empirically using `manta_diag.p8` (a PICO-8 diagnostic cart that called
`input.manta_raw()` to display raw bytes on screen while buttons were pressed).

| Byte | Content |
|------|---------|
| 0 | X axis — d-pad horizontal (0x00=left, 0x7F=center, 0xFF=right) |
| 1 | Y axis — d-pad vertical (0x00=up, 0x7F=center, 0xFF=down) |
| 2 | Z axis (extra axis, ignored) |
| 3 | Rz axis (rests at 0x80, ignored) |
| 4 | Slider axis (rests at 0x80, ignored) |
| 5 | bits 0–3: hat switch (0xF = neutral); bits 4–7: face buttons |
| 6+ | shoulders / start / select (not mapped — PICO-8 only needs O and X) |

### Byte 5 Face Button Bits

| Bit | Mask | Physical button | PICO-8 mapping |
|-----|------|----------------|----------------|
| 5 | `0x20` | A (East face) | O — `btn(4)` |
| 6 | `0x40` | B (South face) | X — `btn(5)` |

## PICO-8 Button Mapping

| PICO-8 | Physical |
|--------|----------|
| D-pad (btn 0–3) | D-pad |
| O / btn(4) | A button |
| X / btn(5) | B button |

Start, Select, and shoulder buttons are not mapped (PICO-8 carts only require
the two face buttons and the d-pad for standard gameplay).
