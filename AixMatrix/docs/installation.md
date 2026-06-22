# Installation Guide – AixMatrix

## Project Overview
AixMatrix is an ESP32-based wireless research platform using dual NRF24L01 modules connected via HSPI and VSPI interfaces. The system is designed for embedded systems learning, RF experimentation, and controlled wireless communication studies.

This guide explains how to set up hardware, flash firmware, and run the system.

---

## ⚠️ Important Notice
AixMatrix is intended strictly for:
- Educational purposes  
- Authorized laboratory testing  
- Wireless communication research  

Do NOT use this system on networks or devices you do not own or have explicit permission to test.

The developer is not responsible for any misuse of this project.

---

## Requirements

### Hardware
- ESP32 Development Board
- 2 × NRF24L01 modules
- External antennas (recommended)
- Power supply (USB / Powerbank / DC source)
- Jumper wires

### Software
- Chrome / Edge browser (for web flashing tool)
- AixMatrix firmware (`firmware/main.ino`)
- USB drivers for ESP32 (CP2102 / CH340 depending on board)

---

## Hardware Setup

### ESP32 to NRF24L01 Connections

#### NRF Module 1 (HSPI)
- CE → GPIO 4 (example)
- CSN → GPIO 5
- SCK → GPIO 18
- MOSI → GPIO 23
- MISO → GPIO 19
- VCC → 3.3V
- GND → GND

#### NRF Module 2 (VSPI)
- CE → GPIO 16 (example)
- CSN → GPIO 17
- SCK → GPIO 14
- MOSI → GPIO 13
- MISO → GPIO 12
- VCC → 3.3V
- GND → GND

> Note: Pin mapping may vary depending on your ESP32 board variant. Ensure SPI buses are correctly assigned in firmware.

---

## Power Setup
AixMatrix can be powered using:
- USB cable (recommended for flashing)
- Power bank (portable operation)
- External DC supply (stable long-duration testing)

Ensure stable 3.3V supply for NRF24L01 modules. Avoid powering NRF modules directly from unstable sources.

---

## Firmware Installation

### Step 1: Open Flashing Tool
You used a browser-based flasher (Smoochie tool or similar).

1. Connect ESP32 via USB
2. Open the flashing website in Chrome/Edge
3. Select ESP32 device port

---

### Step 2: Upload Firmware
1. Navigate to:
2. Convert or compile it if required by your flashing tool
3. Upload firmware to ESP32

---

### Step 3: Flash Process
- Click **Connect Device**
- Select correct COM port
- Click **Flash / Upload**
- Wait until completion message appears

---

## Post Installation

After successful flashing:
- Restart ESP32
- Open Serial Monitor (if enabled in firmware)
- Verify both NRF modules are detected
- Check system logs for initialization status

---

## Troubleshooting

### ESP32 not detected
- Check USB cable (must support data transfer)
- Install CP2102 / CH340 drivers
- Try different USB port

---

### NRF module not responding
- Verify 3.3V power supply (NOT 5V)
- Check SPI wiring carefully
- Ensure antennas are properly attached
- Reduce wire length if unstable

---

### Firmware not uploading
- Hold BOOT button during upload
- Lower upload speed in flashing tool
- Reset ESP32 and retry

---

## System Verification Checklist
- [ ] ESP32 powers on correctly
- [ ] Firmware uploads successfully
- [ ] Both NRF modules initialize
- [ ] SPI communication active
- [ ] System logs visible (if enabled)

---

## Development Notes
- Uses HSPI for NRF Module 1
- Uses VSPI for NRF Module 2
- Designed for parallel RF experimentation
- Modular architecture for future expansion

---

## Author
**Devadath C**  
Project: AixMatrix  
Year: 2026