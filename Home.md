**MicroControllers**

Embedded microcontroller logic (Arduino, micro:bit) for integration into the autonomous vehicle platform and smart city ecosystem.


## Documentation Pages

- [Arduino](https://github.com/SEAME-pt/Team02-MicroControllers/wiki/Arduino) – C++, sensors, LED control, CAN communication.
- [Kitronik / micro:bit](https://github.com/SEAME-pt/Team02-MicroControllers/wiki/Kitronik) – Code for micro:bit ecosystems.
- [Traffic Light Automation](https://github.com/SEAME-pt/Team02-MicroControllers/wiki/StopBit:-Decentralized-Traffic-Light-System-for-Intersections) - Smart Traffic lights using Micro:Bit
- [MicroBit Images](https://github.com/SEAME-pt/Team02-MicroControllers/wiki/MicroBit-Media) - Gallery for Micro:Bit
- [Hardware Interfaces](Hardware-Interfaces) – Pin assignment, wiring diagrams, hardware setup. 
> Esse ultimo fazemos ??? e agora fotos dos testes e assim com can bus metemos e a testar os ecrãs led e outras cenas?

## Contents Table

|  Files               | Purpose |
|----------------------------|---------|
| `Arduino/src/main.cpp`     | Main logic: sensor input, LED control, blinkers, CAN communication |
| `Arduino/platformio.ini`   | PlatformIO configuration for build & deployment |
| `Kitronik/*.py`            | micro:bit Python scripts: barrier, car broadcaster, lamp receiver, stopBit |
| `Kitronik/hex/*.hex`       | Prebuilt HEX binaries for micro:bit – immediate flashing available |


## Technical Highlights

- Unified **PlatformIO environment for Arduino**, simplifying build, testing, and flashing.
- Embedded **LED and blinker control** with **CAN-Bus integration** for synchronized system communication.
- Ready-to-flash **micro:bit Python scripts**: `accessGate`, `car`, `lamp`, `stopBit`.
- Inclusion of **precompiled HEX binaries** for quick hardware deployment.
- Micro:Bit Smart City ecosystem automation for street lamps, traffic lights, proximity, etc.

---

## Repository Structure

```
Team02-MicroControllers/
├── Arduino/
│   ├── include/
│   ├── lib/
│   ├── src/
│   │   └── main.cpp
│   ├── test/
│   └── platformio.ini
├── Kitronik/
│   ├── accessGate/
│   │   └── barrier.py
│   ├── car/
│   │   └── car.py
│   ├── hex/
│   │   ├── microbit-accessGate.hex
│   │   ├── microbit-carBroadcaster.hex
│   │   ├── microbit-lampReceiver.hex
│   │   └── microbit-stopbit.hex
│   ├── lamp/
│   │   └── lamp.py
│   ├── stopBit/
│   │   └── stopbit.py
│   └── images/
│       ├── accessgate.jpg
│       ├── lamp.jpg
│       ├── microbitscheme.png
│       ├── microbitlegend.png
│       └── stop.jpg
├── CMakeLists.txt
└── README.md
```
___

> To navigate use the links above, and side bars.
