# 🖐️ Gesture-Controlled Audio Glove

An Arduino project that detects finger bends using flex sensors and plays MP3 audio through a DFPlayer Mini module.

---

## Hardware Required

| Component | Quantity |
|---|---|
| Arduino Uno / Nano | 1 |
| Flex Sensors | 4 |
| DFPlayer Mini MP3 Module | 1 |
| MicroSD Card | 1 |
| Speaker (8Ω) | 1 |
| 10kΩ Resistors | 4 |
| Jumper Wires + Glove | — |

---

## Wiring

### Flex Sensors → Arduino

| Finger | Arduino Pin |
|---|---|
| Thumb | A0 |
| Index | A1 |
| Middle | A2 |
| Ring | A3 |

> Wire each flex sensor as a voltage divider with a 10kΩ resistor to GND.

### DFPlayer Mini → Arduino

| DFPlayer Pin | Arduino Pin |
|---|---|
| TX | D10 (SoftwareSerial RX) |
| RX | D9  (SoftwareSerial TX) |
| VCC | 5V |
| GND | GND |
| SPK_1 / SPK_2 | Speaker |

---

## SD Card Setup

- Format as **FAT32**
- Place MP3 files in the **root directory**, named exactly:

```
0001.mp3  →  Plays when Thumb is bent
0002.mp3  →  Plays when Index finger is bent
0003.mp3  →  Plays when Middle finger is bent
0004.mp3  →  Plays when Ring finger is bent
```

---

## Libraries

Install via Arduino Library Manager:

- `DFRobotDFPlayerMini`
- `SoftwareSerial` *(built-in)*

---

## How It Works

- Flex sensors are read on analog pins A0–A3 every ~300ms
- If a sensor value drops **below 750**, that finger is considered bent
- Only the **first bent finger** in order (Thumb → Index → Middle → Ring) triggers audio
- The matching track plays at **volume 25** (out of 30)
- A 1-second delay follows each play to avoid immediate re-triggering

---

## Gesture Map

| Gesture | Track Played |
|---|---|
| Thumb bent (A0 < 750) | 0001.mp3 |
| Index bent (A1 < 750) | 0002.mp3 |
| Middle bent (A2 < 750) | 0003.mp3 |
| Ring bent (A3 < 750) | 0004.mp3 |

> **Note:** Only one gesture triggers per loop cycle. If the thumb is bent, other fingers are ignored regardless of their state.

---

## Calibration

Open Serial Monitor at **9600 baud** to view live readings:

```
Thumb: 820 | Index: 815 | Middle: 800 | Ring: 810   ← hand open
Thumb: 610 | Index: 814 | Middle: 801 | Ring: 812   ← thumb bent
Gesture: Thumb bent
```

Adjust the threshold `750` in the sketch to match your specific sensors.
