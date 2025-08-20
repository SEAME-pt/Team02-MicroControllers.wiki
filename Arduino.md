
This contains the C++ source code and configuration for microcontroller logic, developed within the PlatformIO framework. It handles multiple sensors data, LED controls (including blinkers and headlights), and communication over the CAN-Bus protocol.

## Overview

- **Main Functionality**:
  - Reads input from vehicle sensors.
  - Controls LEDs for headlights and blinkers.
  - Sends and receives messages via **CAN-Bus** for integrated system communication.

---

## Components Table

| Component        | Description                                 |
|------------------|---------------------------------------------|
| `include/`       | Header files  |
| `lib/`           | Placeholder for external libraries |
| `src/main.cpp`   | Embedded controller logic |
| `test/`          | Reserved for testing code (not yet populated) |
| `platformio.ini` | PlatformIO project configuration and environment settings |

---

## Getting Started

1. **Setup**
   - Install PlatformIO, either via VS Code extension or CLI.
   - Navigate to the `Arduino/` folder.

2. **Build & Flash**
   - Run `pio run --target upload` to compile and upload firmware to the microcontroller.

3. **Testing**
   - Test files are not yet defined. Consider adding tests to `test/` for validation of sensor inputs, CAN messaging, and LED behaviors.

4. **Contribute**
   - Use the `include/` and `lib/` directories to organize reusable headers and external library dependencies.
   - Maintain consistent folder structure and keep `platformio.ini` updated with any new build configurations.

---

* To do:
- hardware interfacing
- System conenction
- protocols
- other related important stuff


> **Tip**: This page is designed to serve as a technical guide for developers working on embedded Arduino logic.
