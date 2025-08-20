**Micro:bit Smart City ecosystem Project**

Simulation of a **Smart City** system using **BBC Micro:bit devices** for smart lamps, automatic gates, and automated decentralized traffic light system.
Devices communicate via **radio signals** based on **RSSI** (signal strength) to coordinate behaviors in real time.

---

# Overview
**Purpose:**
- Create an autonomous, radio-based infrastructure for testing smart mobility concepts.

**Features:**
- Automatic streetlamp control.
- Automatic gate opening/closing.
- Car broadcasting for dynamic detection.
- Optional decentralized traffic light controller.

**Radio Communication**
- Micro:bit v1 supports **only one Bluetooth pairing** at a time, which disables the radio.
- Therefore, this implementation uses **RSSI-based communication** for simplicity.
- No identification protocol implemented (kept lightweight for faster detection).

---

*Organization**

| File / Folder   | Purpose |
|-----------------|--------------------------------------|
| `car.py`       | Sends periodic broadcast signal `"on"` to nearby devices. |
| `lamps.py`     | Controls lamps; turns them on/off based on proximity. |
| `barrier.py`   | Controls gate servo motor; opens and closes automatically. |
| `hex/`         | Precompiled `.hex` files for direct flashing (optional). |

---

# Car Micro:bit

**Purpose:** Act as a mobile broadcasting unit ("car").  
Sends `"on"` messages continuously to nearby devices.

## Process
- Sets **radio group = 7**.
- Sets **transmit power = 7** *(maximum, default = 6)*.
- Broadcasts `"on"` signal at constant intervals.
- No additional identification or handshake required.

**Output**
- Triggers **lamp** and **gate** devices within RSSI range.

---

# Lamp Micro:bit

**Purpose:** Act as a streetlamp controller, reacting to nearby cars.

## Process
- Listens on **radio group 7**.
- Checks **RSSI threshold = -50 dBm**:
  - If stronger, turns lamp **ON**.
  - Keeps lamp on for **2 seconds**.
  - Turns lamp **OFF** automatically.
- Includes a **luminosity sensor** for better control (optional).

**Output**
- Visual feedback on the LED matrix.
- Automatic lamp shutdown after timeout.

---

# Gate Micro:bit

**Purpose:** Control automatic gates using a servo motor.

## Process
- Listens on **radio group 7**.
- When RSSI threshold exceeded:
  - Opens gate → servo set to **0°**.
  - Waits **2 seconds**.
  - Closes gate → servo set to **90°**.
- LED icons show the current state:
  - **Gate Open** → Up arrow.
  - **Gate Closed** → Door icon.

---

# StopBit – Traffic Lights System
**Purpose:**
-Decentralized traffic light coordination for intersections.

See the dedicated wiki page:  
[**StopBit: Decentralized Traffic Light System**](https://github.com/SEAME-pt/Team02-MicroControllers/wiki/StopBit:-Decentralized-Traffic-Light-System-for-Intersections)

---

# Instructions

**Option 1 — Microsoft MakeCode**
1. Go to [MakeCode for Micro:bit](https://makecode.microbit.org/).
2. Create a **New Project**.
3. Paste the contents of `car.py`, `lamps.py`, or `barrier.py`.
4. Adjust configurable values (`lamp_id`, `rssi_thr`, etc.).
5. Download the generated `.hex` file.
6. Connect your Micro:bit via USB.
7. Drag and drop the `.hex` file onto the **MICROBIT** drive.

**Option 2 — Precompiled HEX Files**
1. Open the [`hex/`](../hex) folder.
2. Select the required `.hex` file (e.g., `car.hex`, `lamp.hex`, `gate.hex`).
3. Connect your Micro:bit via USB.
4. Drag and drop onto the **MICROBIT** drive.

---

# Technicals

| Setting          | Default | Description |
|------------------|--------|-------------|
| **Radio Group**  | `7`    | Use different groups for parallel setups. |
| **RSSI Threshold** | `-45` dBm | Higher = closer detection; lower = farther detection. |
| **Lamp IDs**    | `"01"` | Assign unique IDs for each lamp for logs and future expansions. |

___

| Component       | Qty | Purpose |
|---------------|-----|-----------------------|
| BBC Micro:bit | 3   | Car, Lamp, Gate roles |
| Servo Motor   | 1   | Opens/closes gate     |
| LED (optional)| 1+  | Lamp simulation       |
| USB Cables    | 3   | Firmware flashing     |
| Battery Packs | 3   | Mobile operation      |

---

Visual Indicators

| State            | LED Matrix Indicator |
|------------------|-----------------------|
| Lamp Off        | Square border         |
| Lamp On         | All LEDs lit          |
| Gate Closed     | Door icon             |
| Gate Open       | Up arrow              |

---

# Reference Images

### Access Gate
<img src="https://github.com/SEAME-pt/Team02-MicroControllers/raw/main/Kitronik/images/accessgate.jpg.webp" width="300" alt="Access Gate" />

### Stop:bit
<img src="https://github.com/SEAME-pt/Team02-MicroControllers/raw/main/Kitronik/images/stop.jpg.webp" width="300" alt="StopBit" />

### Lamp
<img src="https://github.com/SEAME-pt/Team02-MicroControllers/raw/main/Kitronik/images/lamp.webp" width="300" alt="Lamp" />

### Micro:bit Legend
<img src="https://github.com/SEAME-pt/Team02-MicroControllers/raw/main/Kitronik/images/mirobitlegend.png" width="600" alt="Micro:bit Legend" />

### Micro:bit Setup
<img src="https://github.com/SEAME-pt/Team02-MicroControllers/raw/main/Kitronik/images/microbitscheme.png" width="600" alt="Micro:bit Setup" />
