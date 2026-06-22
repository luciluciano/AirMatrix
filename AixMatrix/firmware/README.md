# Firmware – AixMatrix

## Overview
This directory contains the core firmware for the AixMatrix system.

AixMatrix is an ESP32-based embedded research platform designed for wireless communication experiments using dual NRF24L01 modules connected via HSPI and VSPI interfaces.

The firmware manages system initialization, SPI communication, and coordinated operation between both RF modules for controlled laboratory-based experimentation and learning.

---

## ⚠️ Important Notice
This firmware is intended strictly for:

- Educational purposes  
- Authorized laboratory environments  
- Wireless communication research  
- Embedded systems learning and prototyping  

It must NOT be used for any unauthorized, harmful, or illegal interference with wireless networks or communication systems.

The developer assumes no responsibility for misuse of this software.

---

## File Structure

---

## Features (High-Level)

The firmware provides a structured environment for:

- ESP32 system initialization and control  
- Dual SPI bus configuration (HSPI and VSPI)  
- Communication with two NRF24L01 modules  
- RF packet transmission and reception experiments (controlled environment)  
- System status monitoring and debugging via serial output  
- Modular architecture for future expansion  

---

## Hardware Dependency

This firmware is designed specifically for:

- ESP32 Development Board  
- 2 × NRF24L01 wireless transceiver modules  
- External antennas (recommended for stable RF performance)  
- Proper regulated 3.3V power supply for RF modules  

---

## How to Use the Firmware

### 1. Open the Project
Open the main firmware file:

You can use:

- Arduino IDE  
- PlatformIO (VS Code)  
- Compatible ESP32 flashing tools  

---

### 2. Configure Board Settings

Ensure the correct board configuration:

- Board: ESP32 Dev Module  
- Flash Mode: Default (QIO/DIO depending on board)  
- Upload Speed: 115200 or stable higher value  
- Partition Scheme: Default recommended  

---

### 3. Upload Firmware

Upload the firmware using:

- USB cable connection  
- ESP32 programming mode (BOOT + RESET if required)  
- Supported browser-based flashing tools (if used in setup)  

---

### 4. System Startup

After successful upload:

- Restart the ESP32  
- Open Serial Monitor (if enabled)  
- Verify initialization messages  
- Confirm both NRF modules are detected and active  

---

## Configuration Notes

Depending on your setup, you may need to adjust:

- GPIO pin assignments for HSPI and VSPI  
- Debug/serial output settings  
- NRF module initialization parameters  
- Timing or loop intervals for experiments  

All modifications should be made carefully inside `main.ino`.

---

## Debugging Guide

### ESP32 Not Responding
- Check USB cable (must support data transfer)  
- Verify correct COM port selection  
- Install required ESP32 drivers (CP2102 / CH340)  
- Hold BOOT button during upload if needed  

---

### NRF Module Issues
- Ensure stable 3.3V power supply (critical)  
- Verify SPI wiring connections (HSPI and VSPI separation)  
- Check antenna attachment and module orientation  
- Reduce wire length for stability if needed  

---

### Upload Failure
- Lower upload speed  
- Press RESET before retrying  
- Reconnect USB cable or change port  
- Restart flashing tool or IDE  

---

## Development Notes

- Built for dual-channel RF experimentation  
- Supports parallel wireless module operation  
- Designed for modular expansion and research use  
- Focused on embedded systems learning and prototyping  

---

## Ethical & Responsible Use

This firmware must only be used in controlled environments where:

- You have explicit permission to perform wireless experiments  
- No external networks or users are impacted  
- All local laws and regulations are strictly followed  
- Testing is conducted ethically and responsibly  

---

## Author

**Devadath C**  
Project: AixMatrix  
Year: 2026