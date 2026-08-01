# Marlin Custom Firmware for Ender 3 (Arduino Mega)

This repository contains a customized version of [Marlin Firmware](https://marlinfw.org/) specifically configured for the Creality Ender 3 3D printer, modified to run on an Arduino Mega 2560 control board.

## 📌 Overview

Upgrading or replacing the stock Ender 3 mainboard with an Arduino Mega (typically paired with a RAMPS shield) offers greater flexibility, more pin availability for upgrades, and easier driver replacements. This configuration files in this repository have been pre-edited to ensure compatibility between the Ender 3's hardware geometry and the Arduino Mega's architecture.

## ⚙️ Hardware Requirements
*   **Printer:** Creality Ender 3 (Standard geometry: 235x235x250mm)
*   **Mainboard:** Arduino Mega 2560
*   **Shield:** RAMPS 1.4 / 1.6 (or similar compatible shield)
*   **Stepper Drivers:** A4988, DRV8825, TMC2208, or TMC2209 (Verify your specific driver steps/mm in `Configuration.h`)

## 🛠️ Installation & Flashing

You can compile and flash this firmware using either **PlatformIO** (recommended) or the **Arduino IDE**.

### Using PlatformIO (VS Code)
1. Download and install [Visual Studio Code](https://code.visualstudio.com/).
2. Install the **PlatformIO IDE** extension within VS Code.
3. Clone or download this repository and open the folder in VS Code.
4. Open `platformio.ini` and ensure the default environment is set to `mega2560` (`default_envs = mega2560`).
5. Connect your Arduino Mega via USB.
6. Click the **Build** (checkmark) icon, then the **Upload** (right arrow) icon at the bottom of the window.

### Using Arduino IDE
1. Download and install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open the `Marlin.ino` file located inside the `Marlin` folder.
3. Go to **Tools > Board** and select **Arduino Mega or Mega 2560**.
4. Go to **Tools > Processor** and select **ATmega2560 (Mega 2560)**.
5. Select the correct COM port under **Tools > Port**.
6. Click **Verify** to compile, then **Upload** to flash the board.

## 📝 Key Modifications
*   **Motherboard defined as:** `BOARD_RAMPS_14_EFB` (Extruder, Fan, Bed) - *Adjust in `Configuration.h` if using a different shield.*
*   **Baudrate:** 115200 or 250000
*   **Thermistors:** Configured for standard Ender 3 hotend and heated bed.
*   **Steps/mm:** Baseline Ender 3 calibration settings included.

## ⚠️ Disclaimer
Always verify your specific hardware setup (especially stepper driver types and endstop logic) before flashing. Keep your finger on the power switch during the first homing sequence to prevent mechanical damage if the axes move in the wrong direction.
