<div align="center">

![PillDispenseBot Banner](docs/images/banner.png)

# 💊 PillDispenseBot

### RFID-Secured Automated Medication Dispenser with Raspberry Pi Touchscreen GUI, Arduino Servo Actuation & Telegram Alerts

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-GUI%20%2B%20IoT-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![Arduino](https://img.shields.io/badge/Arduino-Firmata%20Servos-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Telegram](https://img.shields.io/badge/Alerts-Telegram%20Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=for-the-badge)](LICENSE)

[Features](#-features) • [Architecture](#-system-architecture) • [Hardware](#-hardware-requirements) • [Setup](#-installation--configuration) • [Security Note](#-security-note) • [Author](#-author--license)

</div>

---

## 🎯 Features

- **RFID-Authenticated Access**: Ensures only the authorized patient or caregiver can unlock and dispense scheduled doses.
- **Automated Precision Dispensing**: Raspberry Pi commands an Arduino (running Standard Firmata) to actuate servo-driven pill compartments accurately.
- **Touchscreen Countdown & Alarm GUI (`src/GUI_1.py`)**: Displays network IP, live medication countdown timer, and audible completion alerts.
- **Instant Telegram Caregiver Alerts**: Sends automated notifications via the Telegram Bot API as soon as a dose is ready or dispensed.

---

## 🗺️ System Architecture

```mermaid
flowchart LR
    subgraph AUTH["User Interface"]
        RFID["🪪 RFID Card Reader"]
        GUI["🖥️ Touchscreen GUI<br/>(Tkinter Countdown & Alarm)"]
    end

    subgraph CTRL["Compute & Actuation"]
        RPI["🍓 Raspberry Pi<br/>(Python Controller)"]
        ARD["🔵 Arduino<br/>(Standard Firmata)"]
        SRV["⚙️ Servo Motors<br/>(Pill Compartments)"]
    end

    subgraph CLOUD["Remote Caregiver"]
        TG["✈️ Telegram Bot API<br/>Dose Ready Alerts"]
    end

    RFID -->|"Authenticate"| RPI
    GUI <-->|"Schedule & Timer"| RPI
    RPI -->|"USB Serial (Firmata)"| ARD -->|"PWM Control"| SRV
    RPI -->|"HTTPS Notification"| TG
```

---

## 🔧 Hardware Requirements

- **Raspberry Pi** (with touchscreen display)
- **Arduino Uno / Nano** (flashed with `StandardFirmata`)
- **Servo Motors** (for pill compartment dispensing)
- **RFID Reader + Tags**
- **USB Cable & 5 V Power Supply**

---

## 📂 Repository Structure

```text
PillDispenseBot/
├── docs/images/banner.png     # Project hero banner
├── src/
│   ├── GUI_1.py               # Main Tkinter touchscreen countdown + Telegram alert GUI
│   ├── testMessage_1.py       # Standalone Telegram Bot notification test
│   └── test1.py .. test4.py   # Hardware & servo integration test scripts
└── LICENSE                    # GNU General Public License v3.0
```

---

## 🚀 Installation & Configuration

1. **Clone the repository** on your Raspberry Pi:
   ```bash
   git clone https://github.com/momar82/PillDispenseBot.git
   cd PillDispenseBot
   ```
2. **Flash Arduino**: Open Arduino IDE → *File → Examples → Firmata → StandardFirmata* → Upload to your Arduino, then connect Arduino to the Raspberry Pi via USB.
3. **Install Python dependencies**:
   ```bash
   pip install python-telegram-bot netifaces pyfirmata
   ```
4. **Configure your Telegram Bot**: Create a bot with `@BotFather`, then set your own `TOKEN` and `chat_id` in `src/GUI_1.py` (or load them from environment variables).
5. **Run the application**:
   ```bash
   python3 src/GUI_1.py
   ```

> **🔒 Security Note:** Never commit your live Telegram Bot `TOKEN` or `chat_id` to a public repository. Load them via environment variables (`os.environ["TELEGRAM_BOT_TOKEN"]`) and regenerate tokens via `@BotFather` if ever exposed.

---

## 👤 Author & License

- **Author**: **Dr. Mohammed Salameh** — GitHub [@momar82](https://github.com/momar82) · 📧 `m.omar82@gmail.com`
- **License**: Released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE).
