# Sovol SV06: BLTouch firmware

Marlin firmware for the **stock Sovol SV06 mainboard** with a **BLTouch** in place of the stock inductive probe, and the LCD menu in **English**.

Built on [clmnsr/Optimized-Sovol-SV06-Firmware](https://github.com/clmnsr/Optimized-Sovol-SV06-Firmware) (Marlin 2.0.9.2, based on Sovol's official source). GPL-3.0.

> **Tested on one printer, with one probe:** an SV06 with an ANTCLABS BLTouch Smart V3.x. Deploy, stow and homing work. Nothing else has been tested. Use at your own risk. Sovol states that third-party firmware voids the warranty.

## Download

Get the `.bin` from the [Releases page](../../releases). Use the newest release. No GitHub account is needed.

## Why the stock firmware doesn't work with a BLTouch

The stock firmware is built for a fixed inductive probe. It never sends the BLTouch its deploy and stow command, so the probe powers up and self-tests on its own but never responds. The mainboard already has the right pins. This build just turns the BLTouch support on.

## What changed from the base firmware

`Marlin/Configuration.h`
```cpp
//#define FIX_MOUNTED_PROBE     // stock probe disabled
#define BLTOUCH                 // BLTouch enabled
#define LCD_LANGUAGE en         // was "de"
```

`Marlin/Configuration_adv.h`
```cpp
//#define BLTOUCH_HS_MODE       // high-speed mode off
```

`buildroot/share/PlatformIO/scripts/marlin.py`: one-line fix so the build works with current PlatformIO (`for define in list(env['CPPDEFINES'])`).

`.github/workflows/build-bltouch.yml`: builds the firmware on GitHub and publishes it as a Release.

## Pins (already set in `pins_SOVOL_V131.h`, unchanged)

| Function | Pin |
|---|---|
| BLTouch control (board output, labeled OUT) | `PB0` |
| BLTouch signal (board input, labeled IN) | `PB1` |

The probe header on the mainboard (board version SV_NL_V1.3.1) is silk-screened **G V IN G OUT**.

## Probe wiring: read this before plugging in

Sovol's stock probe drawing shows the toolhead probe connector, pin 1 to pin 5, as:

| Pin | Stock probe wire |
|---|---|
| 1 | signal (labeled IN) |
| 2 | not used by the stock probe |
| 3 | not used by the stock probe |
| 4 | 5V |
| 5 | GND |

A BLTouch needs 5 wires: GND, 5V, control, GND and signal. Its standard cable colors are brown (GND), red (5V), orange (control), black (GND) and white (signal), but replacement cables often use different colors. **Check your own wire order with a multimeter or the probe's documentation before powering up.** Wrong wiring can damage the probe or the board.

Pins 2 and 3 should carry the control wire and a second ground. Which is which depends on how your cable is made.

## Flashing

1. Back up your settings first: send `M503` and save the output.
2. Format an SD card as **FAT32** (16 GB or smaller works best).
3. Copy the `.bin` to the root of the card. The filename must be one the board has not flashed before.
4. Power the printer off, insert the card, and power it on.

## After flashing

1. Test the pin: in the menu, run **BLTouch, Deploy** then **Stow**, or send `M401` and `M402`.
2. Test the signal: with the pin deployed, push it up with a pen and send `M119`. The probe line should change to `TRIGGERED`.
3. Set the probe offset. The firmware still has the **stock probe's** offset (`28, -20, 0`). Measure where your BLTouch sits and set it with `M851 X.. Y.. Z..`, then save with `M500`.
4. Do a first home with your hand on the power switch and the nozzle well above the bed.

## Building it yourself

Fork the repo, then run the **Build SV06 BLTouch firmware** workflow from the Actions tab. The `.bin` appears in Releases. To build locally, use PlatformIO with the `STM32F103RET6_sovol_maple` environment.

## Credits

- Sovol: original firmware source and hardware files ([SV06-Fully-Open-Source](https://github.com/Sovol3d/SV06-Fully-Open-Source))
- clmnsr: Optimized Sovol SV06 Firmware
- The Marlin project

---
The original README of the base firmware is kept in [README_ORIGINAL.md](README_ORIGINAL.md).
