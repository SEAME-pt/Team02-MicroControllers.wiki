
Here we find the microcontroller logic in **C++**, developed within the **PlatformIO** framework. It integrates multiple sensors, controls LEDs (blinkers, beams, fog lights, parking lights) and **CAN-Bus** protocol used in the vehicle.

---

## Overview

- **Board**: Arduino **UNO** (`atmelavr`)
- **Arduino Framework**: [PlatformIO](https://platformio.org/)
  - Dependencies in the `platformio.ini` file 
- **Main Features**:
  - Reads input from wheel speed and other sensors.
  - Calculates **RPM** using interrupts and smoothing filters.
  - Controls headlights, blinkers, fog lights, and parking lights.
  - Sends calculated speed via **CAN-Bus**.
  - Receives CAN messages that toggle lights and indicators.

---

**Libraries Used:**
| Library      | Purpose |
|-------------|--------------------------------------|
| [mcp_can](https://github.com/coryjfowler/MCP_CAN_lib) | Handles CAN communication using MCP2515 |
| [SimpleTimer](https://playground.arduino.cc/Code/SimpleTimer/) | Schedules periodic tasks without blocking |
| SPI / Wire  | Native Arduino libraries for MCP2515 and I2C |

> **Tip:** You can add custom libraries inside `lib/` and PlatformIO will handle it.

---

## Main Code Overview (`src/main.cpp`)

**The Arduino code handles three main subsystems:**  
1. Sensor reading & RPM calculation  
2. CAN-Bus communication
3. Light & blinker control

**1. Wheel Speed Sensor & RPM Calculation**
- Uses an **interrupt** to detect pulses from the wheel sensor.
- Applies:
  - Debouncing** → ignores false triggers.
  - Exponential moving average → smooths RPM values.
  - Circular buffer averaging → adds extra stability.

```cpp
attachInterrupt(digitalPinToInterrupt(sensorPin), countPulse, FALLING);
```

**Key parameters:**
- `pulsesPerRevolution = 10`
- `wheelDiameter = 67mm`
- Uses both **EMA filtering** (`alpha = 0.1`) and a **moving average** buffer of 5 samples.

___

**2. CAN-Bus Communication**
- Uses an **MCP2515** CAN controller (`MCP_CAN CAN(10)`).
- Sends vehicle speed periodically (`sendCANMessage()`).
- Receives messages for:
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

**3. Light & Blinker Control**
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

## Instructions

1. **Install PlatformIO**
   - [VS Code Extension](https://platformio.org/install/ide?install=vscode) and read instructions.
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
