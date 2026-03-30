# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Converts Kano Wand Bluetooth gestures into USB HID keyboard presses via a Raspberry Pi Zero W to control Hogwarts Legacy on PC. The wand connects to the RPi via Bluetooth, gestures are recognized using moosegesture, and corresponding key presses are sent to the PC through `/dev/hidg0` (USB HID gadget device).

## Running

Requires a Raspberry Pi Zero W configured as a USB HID device, connected to the PC via the data USB port.

```bash
# Must run with sudo (bluepy requires root for BLE)
sudo ./Hogwarts_Legacyv2.py
```

Use `gesture.py` to discover new wand movements (pass `-d` for debug mode):
```bash
sudo python3 gesture.py
```

## Dependencies

Python 3.9+, installed on the RPi:
- `bluepy` - Bluetooth Low Energy
- `moosegesture` - gesture recognition from positional data
- `numpy`
- `kano_wand` - cloned to `/usr/local/lib/python3.9/dist-packages/kano_wand/` (not pip-installable)

No requirements.txt exists; deps are installed manually per README.

## Architecture

### Two versions of the main script

- **Hogwarts_Legacy.py (V1)**: Spells map to number keys 1-4 only. Player must manually switch spell rows in-game using `,`.
- **Hogwarts_Legacyv2.py (V2)**: Each spell sends F1-F4 first (to auto-switch to the correct row), then the number key. Supports 16 unique spells without manual row switching. **V2 is the current/preferred version.**

### Core flow

1. `Shop.scan()` finds and connects to the first Kano Wand via BLE
2. `GestureWand` (extends `Wand`) subscribes to button and position events
3. While button held, `on_position()` accumulates XY coordinates
4. On button release, `on_button()` passes positions to `moosegesture.getGesture()` which returns direction tuples (e.g., `["DR", "R", "UR"]`)
5. `findClosestMatchingGesture()` matches against `self.gestures` dictionary (maxDifference=1)
6. Main loop checks `wand.spell` and calls `write_report()` to send the correct HID key code(s) to `/dev/hidg0`

### USB HID key mapping

Key presses use the USB HID Usage Table (document hut1_12v2.pdf, Table 12). The `write_report()` function writes 8-byte HID reports to `/dev/hidg0`:
- Format: `NULL_CHAR*2 + chr(keycode) + NULL_CHAR*5` (press), then `NULL_CHAR*8` (release)
- Common codes: F1=58, F2=59, F3=60, F4=61, 1=30, 2=31, 3=32, 4=33, Q=20, R=21, B=5, X=27, Z=29

### Gesture directions

8 directions: U, D, L, R, UL, UR, DL, DR. Gestures are tuples of these used as dictionary keys.
