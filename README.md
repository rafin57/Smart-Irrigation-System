<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=2ECC71&height=200&section=header&text=Smart%20Irrigation%20System&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=IoT-Powered%20Automated%20Plant%20Watering&descAlignY=58&descFontColor=d0f5e8&animation=fadeIn" width="100%"/>

<br/>

[![ESP32](https://img.shields.io/badge/ESP32-Microcontroller-003580?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Blynk IoT](https://img.shields.io/badge/Blynk-IoT%20Platform-23C48E?style=for-the-badge&logo=blynk&logoColor=white)](https://blynk.io/)
[![C++](https://img.shields.io/badge/C++-Language-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Active-2ECC71?style=for-the-badge)](.)

<br/>

> **An intelligent, IoT-based automated plant watering system** built on a strict multi-tier priority logic hierarchy — ensuring conflict-free operation between scheduled, sensor-driven, and manual watering modes.

<br/>

[Features](#-features) · [Hardware](#-hardware) · [Architecture](#-system-architecture) · [Setup](#-getting-started) · [Blynk Config](#-blynk-configuration) · [How It Works](#-how-it-works)

</div>

---

## 📖 Overview

The **Smart Irrigation System** is a production-ready IoT project designed to fully automate garden/plant watering with zero human intervention. It intelligently manages three distinct control modes under a strict priority ladder — so your plants always get the right amount of water, at the right time, through the right method.

Built on the **ESP32** and the **Blynk IoT** cloud platform, the system is remotely monitored and controlled from anywhere in the world via the Blynk mobile/web dashboard.

---

## ✨ Features

### 🏆 Three-Tier Priority System

The system resolves control conflicts using a strict, deterministic priority ladder:

```
┌─────────────────────────────────────────────────────────┐
│   PRIORITY 1  ──►  🕒 Timer Mode (Cloud Automation)     │
│   PRIORITY 2  ──►  💧 Sensor Auto Mode (Soil Moisture)  │
│   PRIORITY 3  ──►  🖐️  Manual Mode (Dashboard Control)   │
└─────────────────────────────────────────────────────────┘
```

| # | Mode | Trigger | Description |
|---|------|---------|-------------|
| 1 | **⏱️ Timer Mode** | Blynk Cloud Automation | Locks out all other controls. Runs watering on a defined schedule (e.g., daily 8:00 AM). |
| 2 | **💧 Sensor Auto Mode** | Soil Moisture Sensor | Activates pump when moisture drops below threshold. Runs until soil is adequately hydrated. |
| 3 | **🖐️ Manual Mode** | Blynk Dashboard Switch | Gives direct on/off control when automated modes are disabled. |

### ⚡ Additional Capabilities

- 🌐 **Remote Monitoring** — View real-time soil moisture from anywhere via Blynk app
- 🔒 **Conflict-Free Logic** — Higher-priority modes safely lock out lower-priority ones
- 📊 **Live Data Feed** — Continuous sensor readings pushed to Blynk datastreams
- 🔔 **Automation-Ready** — Virtual pin exposed to Blynk Automations for time-based triggers
- 🔌 **Relay-Controlled Pump** — Clean hardware separation between logic and power

---

## 🛠️ Hardware

### Bill of Materials

| Component | Specification | GPIO Pin |
|-----------|--------------|----------|
| **Microcontroller** | ESP32 Development Board | — |
| **Soil Moisture Sensor** | Analog (Capacitive recommended) | `GPIO 34` |
| **Relay Module** | 5V, 1-Channel | `GPIO 2` |
| **Water Pump** | 3V–5V DC Mini Submersible | Via Relay |
| **Power Supply** | 5V USB or battery pack | — |

### 🔌 Wiring Diagram

```
                    ┌──────────────────────┐
                    │        ESP32         │
                    │                      │
Moisture Sensor ────┤ GPIO 34 (ADC Input)  │
                    │                      │
Relay Module    ────┤ GPIO 2  (Output)     │
                    │                      │
                    │ 3V3 / GND ───────────┼──── Sensor VCC / GND
                    └──────────────────────┘
                              │
                         Relay Module
                              │
                         Water Pump ◄──── External 5V Power
```

> ⚠️ **Note:** Always power the water pump from an external 5V source through the relay. Never source pump power directly from the ESP32.

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        BLYNK CLOUD                              │
│  ┌───────────┐  ┌─────────────┐  ┌──────────┐  ┌───────────┐  │
│  │ V5 (Read) │  │ V6 (Manual) │  │ V7(Auto) │  │ V8(Timer) │  │
│  │ Moisture% │  │ Pump Switch │  │  Toggle  │  │  Enable   │  │
│  └─────┬─────┘  └──────┬──────┘  └────┬─────┘  └─────┬─────┘  │
│        │               │              │               │         │
│  ┌─────┴───────────────┴──────────────┴───────────────┘         │
│  │                   V9 (Timer Trigger — Automation)             │
│  └──────────────────────────────────────────────────────────────┘
│                                │
└────────────────────────────────┼────────────────────────────────┘
                                 │ WiFi / MQTT
                    ┌────────────▼────────────┐
                    │        ESP32            │
                    │   ┌─────────────────┐   │
                    │   │  Priority Logic  │   │
                    │   │  1. Timer Mode   │   │
                    │   │  2. Sensor Mode  │   │
                    │   │  3. Manual Mode  │   │
                    │   └────────┬────────┘   │
                    │            │            │
                    │   ┌────────▼────────┐   │
                    │   │  GPIO 34 (ADC)  │   │
                    │   │  GPIO 2 (Relay) │   │
                    └───┴────────┬────────┴───┘
                                 │
              ┌──────────────────┴──────────────────┐
              │                                      │
    ┌─────────▼─────────┐               ┌───────────▼──────────┐
    │  Soil Moisture     │               │   Relay + Water Pump  │
    │  Sensor            │               │                       │
    └────────────────────┘               └───────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software) (v2.x recommended) or [PlatformIO](https://platformio.org/)
- Blynk account — [Sign up free](https://blynk.io/)
- ESP32 board package installed in Arduino IDE

### 1️⃣ Install Required Libraries

In Arduino IDE, go to **Sketch → Include Library → Manage Libraries** and install:

| Library | Version |
|---------|---------|
| `Blynk` | Latest |
| `WiFi` (built-in ESP32) | — |

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/smart-irrigation-system.git
cd smart-irrigation-system
```

### 3️⃣ Configure Credentials

Open `config.h` (or the main `.ino` file) and fill in your details:

```cpp
// ─── Blynk & WiFi Configuration ───────────────────────────────
#define BLYNK_TEMPLATE_ID    "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME  "Smart Irrigation"
#define BLYNK_AUTH_TOKEN     "YOUR_AUTH_TOKEN"

const char* ssid     = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

### 4️⃣ Flash & Run

1. Connect your ESP32 via USB
2. Select the correct **Board** and **Port** in Arduino IDE
3. Click **Upload** ⬆️
4. Open **Serial Monitor** at `115200` baud to verify connection

---

## ⚙️ Blynk Configuration

### Datastream Setup

Navigate to **Blynk Console → Your Template → Datastreams** and create:

| Virtual Pin | Name | Data Type | Range | Notes |
|-------------|------|-----------|-------|-------|
| `V5` | Moisture Level | Integer | `0 – 100` | Displays live sensor % |
| `V6` | Pump Switch | Integer | `0 – 1` | Manual pump ON/OFF |
| `V7` | Auto Toggle | Integer | `0 – 1` | Enable/Disable Sensor Mode |
| `V8` | Timer Enable | Integer | `0 – 1` | Enable/Disable Schedule Mode |
| `V9` | Timer Trigger | Integer | `0 – 1` | **Hidden** — triggered by Automations |

> 🔑 **Important:** For `V9`, check **"Expose to Automations"** in the datastream settings. This allows Blynk Automations to fire the scheduled watering event.

### Automation Setup (Timer Mode)

1. Go to **Blynk Console → Automations → + New Automation**
2. Set **Trigger:** Time-based (e.g., Every day at 08:00 AM)
3. Set **Action:** Set `V9` → `1` (pump ON), then after duration set `V9` → `0` (pump OFF)
4. Enable the automation and sync `V8` toggle to match

### Dashboard Widgets

| Widget | Datastream | Purpose |
|--------|-----------|---------|
| Gauge / Label | `V5` | Live moisture reading |
| Button (Switch) | `V6` | Manual pump control |
| Button (Switch) | `V7` | Toggle Auto Mode |
| Button (Switch) | `V8` | Toggle Timer Mode |

---

## 💡 How It Works

### Priority Logic Flowchart

```
  [Loop Start]
       │
       ▼
  ┌────────────┐    YES   ┌──────────────────────┐
  │ Timer ON?  ├─────────►│ Follow Automation     │
  │  (V8 = 1)  │          │ Trigger (V9). LOCK    │
  └─────┬──────┘          │ Auto + Manual modes.  │
        │ NO              └──────────────────────┘
        ▼
  ┌────────────┐    YES   ┌──────────────────────┐
  │ Auto ON?   ├─────────►│ Read Soil Moisture.   │
  │  (V7 = 1)  │          │ Moisture < threshold? │
  └─────┬──────┘          │  → Pump ON            │
        │ NO              │ Moisture ≥ threshold? │
        ▼                 │  → Pump OFF. LOCK     │
  ┌────────────┐          │    Manual mode.       │
  │ Manual     │          └──────────────────────┘
  │ Mode (V6)  │
  │ Direct     │
  │ pump ctrl  │
  └────────────┘
```

### Moisture Calibration

The raw ADC value from GPIO 34 is mapped to a 0–100% scale:

```cpp
// Example mapping — calibrate these values for your specific sensor
int rawValue  = analogRead(SOIL_SENSOR_PIN);
int moisture  = map(rawValue, DRY_VALUE, WET_VALUE, 0, 100);
moisture      = constrain(moisture, 0, 100);
Blynk.virtualWrite(V5, moisture);
```

> 💡 **Tip:** To calibrate, read the ADC value with the sensor in **dry air** (DRY_VALUE) and fully **submerged in water** (WET_VALUE), then plug those into the `map()` function.

---

## 📁 Project Structure

```
smart-irrigation-system/
│
├── 📄 smart_irrigation.ino     # Main Arduino sketch
├── 📄 config.h                 # WiFi & Blynk credentials (gitignored)
├── 📄 config.example.h         # Credential template
├── 📄 README.md                # This file
└── 📄 LICENSE
```

---

## 🛡️ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

<div align="center">

**Developed with ❤️ by [B.M. Rafin Rahman](https://github.com/your-username)**

*If this project helped you, please consider giving it a ⭐ — it means a lot!*

<img src="https://capsule-render.vercel.app/api?type=waving&color=2ECC71&height=100&section=footer" width="100%"/>

</div>
