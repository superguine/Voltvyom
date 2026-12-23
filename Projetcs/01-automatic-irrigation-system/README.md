<div align="center">

# 🌿 Project 01 · Automatic Irrigation System

**An Arduino UNO that waters your plant by itself when the soil gets dry.**

![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?style=flat&logo=arduino&logoColor=white)
![Level](https://img.shields.io/badge/level-beginner-brightgreen?style=flat)
![Simulation](https://img.shields.io/badge/Tinkercad-simulation-orange?style=flat)

[Overview](#-overview) · [Parts list](#-parts-list) · [Wiring](#-wiring) · [Code](#-code) · [Run it](https://github.com/superguine/Voltvyom/tree/main/Projetcs/01-automatic-irrigation-system/01-automatic-irrigation-system#%EF%B8%8F-how-to-run-it) · [Notes](https://github.com/superguine/Voltvyom/tree/main/Projetcs/01-automatic-irrigation-system/01-automatic-irrigation-system#%EF%B8%8F-notes-for-a-real-build) · [Links](#-useful-links)

</div>

---

## 📖 Overview

This project reads a **soil moisture sensor** with the Arduino. When the soil is drier than a set threshold, the Arduino switches a **small water pump** on through a **transistor**. When the soil is wet enough, the pump switches off again. A **red LED** follows the output pin so you can see when the pump is being driven.

**Concepts you'll learn**
- Reading an analog sensor with `analogRead()`
- Switching a motor or pump safely with a transistor
- Simple threshold-based (on/off) control
- Debugging with the Serial Monitor

**How it works**

```
Soil moisture sensor ──► A0 ──► Arduino UNO ──► D8 ──► R1 ──► Transistor ──► Pump
                                    │                    └──► LED
                          compares reading with
                           drySoilThreshold (500)
```

---

## 🧰 Parts list

| # | Component | Qty | Specification | Notes |
|---|-----------|-----|---------------|-------|
| 1 | Arduino UNO | 1 | ATmega328P board | Any UNO-compatible board works |
| 2 | USB cable (Type A to B) | 1 | – | Powers the board and uploads code |
| 3 | Soil moisture sensor | 1 | Module with VCC, SIG (or AO) and GND pins | Analog output goes to A0 |
| 4 | Mini water pump (DC) | 1 | 5 V DC | Shown as a DC motor in the Tinkercad model |
| 5 | NPN transistor | 1 | General purpose, e.g. 2N2222 or BC337 | Switches the pump. The Arduino pin can't drive it directly |
| 6 | Resistor (R1) | 1 | 100 Ω (as in the schematic) | Between D8 and the transistor/LED. See [notes](#-notes-for-a-real-build) |
| 7 | LED | 1 | Red, 5 mm | Shows when the pump output is on |
| 8 | Jumper wires | ~10 | Male-to-male | Plus a breadboard for a neat build |
| 9 | Breadboard | 1 | Half-size is enough | Optional but recommended |
| 10 | Water container + tubing | 1 | Small silicone tube for the pump | For the real watering setup |

**Optional but recommended for a real build:** 1N4007 diode (flyback protection for the pump), a 1 kΩ resistor for the transistor base, a separate 220 Ω resistor for the LED, and an external 5 V supply for stronger pumps.

---

## 🔌 Wiring

**Pin connections**

| From | To | Purpose |
|------|----|---------|
| Sensor **VCC** | Arduino **5V** | Power the sensor |
| Sensor **SIG** | Arduino **A0** | Analog moisture reading |
| Sensor **GND** | Arduino **GND** | Ground |
| Arduino **D8** | **R1** (100 Ω) | Control signal |
| **R1** other end | Transistor **base** and LED | Drives the pump transistor and the LED |
| LED cathode (short leg) | **GND** | LED return |
| Pump and transistor | 5 V and GND | Wired as shown in the circuit diagram below |

> ⚠️ Check the pump and transistor wiring against the two images below before building. See the [notes](#-notes-for-a-real-build) for the usual way to wire it on real hardware.

**Circuit diagram (Tinkercad)**

![Circuit diagram](circuit/circuit-diagram.png)

**Schematic**

![Schematic](circuit/schematic.png)

---

## 💻 Code

The sketch is in [`src/automatic_irrigation_system/automatic_irrigation_system.ino`](src/automatic_irrigation_system/automatic_irrigation_system.ino).

```cpp
const int moistureSensorPin = A0;  // Analog pin connected to sensor
const int pumpPin = 8;             // Digital pin that controls the pump

const int drySoilThreshold = 500;  // Adjust based on your sensor readings
```

**Logic in one line:** every second the Arduino reads A0. If the value is **below** `drySoilThreshold`, the pump turns ON. Otherwise it turns OFF. Every reading is also printed to the Serial Monitor.

| Setting | Default | What it does |
|---------|---------|--------------|
| `moistureSensorPin` | `A0` | Where the sensor signal is read |
| `pumpPin` | `8` | Output that drives the transistor |
| `drySoilThreshold` | `500` | Reading that separates dry from wet |
| `delay(1000)` | 1 s | Time between readings |
| `Serial.begin(9600)` | 9600 baud | Serial Monitor speed |

---

## ▶️ How to run it

1. Install the [Arduino IDE](https://www.arduino.cc/en/software/).
2. Clone the repo and open the sketch:
   ```bash
   git clone https://github.com/superguine/voltvyom.git
   cd voltvyom/projects/01-automatic-irrigation-system/src/automatic_irrigation_system
   ```
3. Open `automatic_irrigation_system.ino` in the Arduino IDE. Keep it inside its same-named folder, because the IDE requires that.
4. Build the circuit using the wiring section above.
5. Select **Tools → Board → Arduino UNO** and the correct **Port**, then click **Upload**.
6. Open **Tools → Serial Monitor** at **9600 baud**.

**Expected output**
```
Moisture Level: 312
Pump ON - Soil is dry
Moisture Level: 640
Pump OFF - Soil is wet
```

**Don't have the parts yet?** Try it in the [Tinkercad simulation](https://www.tinkercad.com/things/aTCtjCAXAQF-automatic-irrigation-system-?sharecode=J-MkdbczqK-rJ5YoGgiwsnmg9yBR17qiCJV1PmNJ3Ko) first.

---

## 🎛️ Calibrating the threshold

Sensors differ, so don't trust `500` blindly.

1. Open the Serial Monitor.
2. Hold the sensor in **dry air** and note the number.
3. Put it in **a glass of water** (or wet soil) and note the number.
4. Set `drySoilThreshold` somewhere between the two, closer to the dry value for plants that like dry soil.

> 🔁 **Check the direction.** The code assumes a **lower reading means drier soil**, which matches the Tinkercad sensor. Many real sensor modules do the opposite and read **higher when dry**. If your pump runs when the soil is wet, flip the comparison: change `moistureLevel < drySoilThreshold` to `moistureLevel > drySoilThreshold`.

---

## 🛠️ Notes for a real build

The Tinkercad model is great for learning. A few changes make it safer and more reliable on real hardware:

- **Transistor wiring:** the usual way is a "low-side switch": pump **+** to 5 V, pump **−** to the transistor **collector**, transistor **emitter** to **GND**, and the **base** through a resistor from D8. Compare this with the schematic above and use the layout you trust.
- **Base resistor:** 100 Ω lets roughly 40 mA flow from D8, which is more than the ~20 mA recommended per UNO pin. Use about **1 kΩ** for the base.
- **Separate LED resistor:** give the LED its own **220 Ω** resistor from D8 instead of sharing R1, so it lights properly.
- **Flyback diode:** place a **1N4007** across the pump (stripe towards +) to absorb voltage spikes when it switches off.
- **Power:** a small pump can draw more current than a USB port or the 5 V pin should supply. For anything beyond a tiny pump, use a separate 5 V supply and join its ground to the Arduino GND.
- **Sensor lifespan:** resistive sensors corrode when constantly powered. Power the sensor from a digital pin only when reading, or use a capacitive sensor.
- **Water safety:** keep the Arduino and breadboard well away from the water.

---

## 🚀 Ideas to extend it

- Add an **LCD or OLED** to show the moisture percentage
- Add a **minimum pump time** or hysteresis so it doesn't flicker around the threshold
- Use a **relay module** for a larger pump
- Log readings over time with an **ESP32** or SD card module
- Send a **low water tank** alert with a second sensor

---

## 🔗 Useful links

- [Tinkercad simulation of this project](https://www.tinkercad.com/things/aTCtjCAXAQF-automatic-irrigation-system-?sharecode=J-MkdbczqK-rJ5YoGgiwsnmg9yBR17qiCJV1PmNJ3Ko)
- [Download the Arduino IDE](https://www.arduino.cc/en/software/)

---

<div align="center">

⬅️ [Back to all Voltvyom projects](https://github.com/superguine/Voltvyom#-projects)

**Voltvyom by RoyTech Prototypes** · Released under the [MIT License](../../LICENSE)

</div>
