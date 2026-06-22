# Hardware Documentation

# AixMatrix Hardware Overview

## Introduction

AixMatrix is built using a compact hardware architecture centered around an ESP32 microcontroller and two NRF24L01 wireless transceiver modules.

The hardware configuration was designed to provide a portable platform for wireless communication research, RF experimentation, embedded systems learning, and cybersecurity education.

---

# Hardware Components

## 1. ESP32 Development Board

### Description

The ESP32 serves as the main controller of the AixMatrix platform.

### Functions

* System control
* Firmware execution
* SPI communication management
* Peripheral control
* Data processing
* Device coordination

### Specifications

* Dual-Core Processor
* Built-in Wi-Fi
* Built-in Bluetooth
* Multiple GPIO Pins
* HSPI Interface
* VSPI Interface
* USB Programming Support

---

## 2. NRF24L01 Module #1

### Connection Type

HSPI Interface

### Purpose

The first NRF24L01 module is connected to the ESP32 using the HSPI bus.

### Functions

* RF communication experiments
* Packet transmission studies
* Wireless protocol learning
* Signal reception analysis

---

## 3. NRF24L01 Module #2

### Connection Type

VSPI Interface

### Purpose

The second NRF24L01 module is connected using the VSPI bus.

### Functions

* Parallel RF experimentation
* Independent wireless communication testing
* Multi-channel studies
* Comparative signal analysis

---

## 4. External Antennas

### Description

Each NRF24L01 module is equipped with an external antenna.

### Purpose

* Improved signal strength
* Increased communication range
* Better reception performance
* Enhanced RF experimentation

---

## 5. Power Supply

AixMatrix can be powered using:

### Power Bank

Advantages:

* Portable
* Rechargeable
* Convenient for field testing

### USB Power

Advantages:

* Easy programming
* Stable operation
* Direct connection to computer

### External DC Power Supply

Advantages:

* Long-duration operation
* Reliable power delivery
* Suitable for laboratory environments

---

# System Wiring Overview

ESP32

├── HSPI → NRF24L01 #1

├── VSPI → NRF24L01 #2

├── USB / DC Input

└── Power Distribution

---

# Development and Flashing

The firmware is flashed onto the ESP32 using browser-based flashing tools.

Development Setup:

* ESP32 Development Board
* USB Cable
* Computer
* Browser-Based Flashing Tool

---

# Advantages of the Hardware Design

* Low-cost platform
* Portable design
* Easy to modify
* Open-source friendly
* Suitable for learning embedded systems
* Suitable for wireless communication research
* Expandable architecture

---

# Future Hardware Improvements

Potential upgrades include:

* OLED Display
* Battery Monitoring Circuit
* GPS Module
* SD Card Storage
* Status LEDs
* Additional RF Modules
* Protective Enclosure

---

# Author

Devadath C

Project: AixMatrix

Year: 2026

