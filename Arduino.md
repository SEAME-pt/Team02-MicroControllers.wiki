# Arduino Folder

This folder contains the **C++ source code** and **configuration** for the microcontroller logic, developed within the **PlatformIO** framework.  
It integrates multiple sensors, controls LEDs (blinkers, beams, fog lights, parking lights), and communicates over the **CAN-Bus** protocol with the rest of the autonomous vehicle platform.

---

## Overview

- **Platform**: [PlatformIO](https://platformio.org/) (Arduino framework)
- **Board**: Arduino **UNO** (`atmelavr`)
- **Main Features**:
  - Reads input from wheel speed and other sensors.
  - Calculates **RPM** using interrupts and smoothing filters.
  - Controls headlights, blinkers, fog lights, and parking lights.
  - Sends calculated speed via **CAN-Bus**.
  - Receives CAN commands to toggle lights and indicators.

---

## Dependencies

Defined in [`platformio.ini`](https://github.com/SEAME-pt/Team02-MicroControllers/blob/main/Arduino/platformio.ini):

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
lib_deps = 
    coryjfowler/mcp_can@^1.5.1
    SimpleTimer
```

**Libraries Used:**
| Library      | Purpose |
|-------------|--------------------------------------|
| [mcp_can](https://github.com/coryjfowler/MCP_CAN_lib) | Handles CAN communication using MCP2515 |
| [SimpleTimer](https://playground.arduino.cc/Code/SimpleTimer/) | Schedules periodic tasks without blocking |
| SPI / Wire  | Native Arduino libraries for MCP2515 and I2C |

---

## Folder Structure

```
Arduino/
├── include/           # Header files (currently empty)
├── lib/               # Custom project libraries (optional)
├── src/
│   └── main.cpp       # Core embedded logic
├── test/              # Reserved for tests (empty for now)
└── platformio.ini     # PlatformIO configuration
```

> **Tip:** You can add custom libraries inside `lib/` and PlatformIO will automatically compile them and handle dependencies.

---

## Main Code Overview (`src/main.cpp`)

The Arduino code handles three main subsystems:  
**1. Sensor reading & RPM calculation**  
**2. CAN-Bus communication**  
**3. Light & blinker control**

### **1. Wheel Speed Sensor & RPM Calculation**
- Uses an **interrupt** to detect pulses from the wheel sensor.
- Applies:
  - **Debouncing** → ignores false triggers.
  - **Exponential moving average** → smooths RPM values.
  - **Circular buffer averaging** → adds extra stability.

```cpp
attachInterrupt(digitalPinToInterrupt(sensorPin), countPulse, FALLING);
```

**Key parameters:**
- `pulsesPerRevolution = 10`
- `wheelDiameter = 67mm`
- Uses both **EMA filtering** (`alpha = 0.1`) and a **moving average** buffer of 5 samples.

### **2. CAN-Bus Communication**
- Uses an **MCP2515** CAN controller (`MCP_CAN CAN(10)`).
- Sends vehicle speed periodically (`sendCANMessage()`).
- Receives commands for:
  - Blinkers
  - High/Low beams
  - Rear fog lights
  - Parking lights

**Message IDs:**
| CAN ID  | Function            |
|---------|---------------------|
| `0x700` | Left blinker        |
| `0x701` | Right blinker       |
| `0x702` | Low beam           |
| `0x703` | High beam          |
| `0x705` | Rear fog light     |
| `0x707` | Parking light      |

---

### **3. Light & Blinker Control**
- Blinkers toggle at fixed intervals using `SimpleTimer`.
- Headlights and fog lights controlled via PWM (`analogWrite()`).
- Parking lights run at reduced brightness.

```cpp
if (parkingLight) {
    analogWrite(leftBeamPin, 64);
    analogWrite(rightBeamPin, 64);
}
```

---

## How to Build & Flash

1. **Install PlatformIO**
   - [VS Code Extension](https://platformio.org/install/ide?install=vscode)
   - Or via CLI:  
     ```bash
     pip install platformio
     ```

2. **Build the Firmware**
   ```bash
   pio run
   ```

3. **Upload to Board**
   ```bash
   pio run --target upload
   ```

4. **Monitor Serial Output**
   ```bash
   pio device monitor
   ```

---

> **Tip:** This Arduino logic is a core component of the vehicle system.
