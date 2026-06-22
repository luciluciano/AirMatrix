# WiFi Basics – Research Notes (AixMatrix)

## Overview
WiFi (Wireless Fidelity) is a wireless networking technology that allows devices to connect to a local network and the internet without physical cables. It operates primarily in the 2.4 GHz, 5 GHz, and 6 GHz frequency bands.

In AixMatrix, WiFi concepts are important for understanding how ESP32 communicates, how wireless packets are structured, and how modern wireless networks manage connectivity and security.

---

## What is WiFi?

WiFi is based on the IEEE 802.11 family of standards. It enables:
- Wireless internet access
- Device-to-device communication
- Local area networking (LAN) without cables

---

## WiFi Frequency Bands

| Band | Frequency Range | Characteristics |
|------|----------------|-----------------|
| 2.4 GHz | 2.412 – 2.484 GHz | Longer range, more interference |
| 5 GHz   | 5.180 – 5.825 GHz | Higher speed, shorter range |
| 6 GHz   | 5.925 – 7.125 GHz | Very high speed, low congestion |

---

## WiFi Standards (802.11)

| Standard | Band | Speed | Notes |
|----------|------|-------|------|
| 802.11b | 2.4 GHz | Low | Legacy |
| 802.11g | 2.4 GHz | Medium | Widely used |
| 802.11n | 2.4/5 GHz | High | MIMO support |
| 802.11ac | 5 GHz | Very high | High throughput |
| 802.11ax (WiFi 6) | 2.4/5/6 GHz | Very high | Efficient & modern |

---

## WiFi Architecture

WiFi networks generally consist of:

- **Access Point (AP):** Central device (router) that provides network access  
- **Station (STA):** Client devices like phones, laptops, ESP32  
- **SSID:** Network name broadcasted by AP  

---

## How WiFi Communication Works

1. **Scanning**
   - Devices search for available networks (SSIDs)

2. **Authentication**
   - Device requests access to a network

3. **Association**
   - Device connects to the access point

4. **Data Transfer**
   - Packets are exchanged between device and AP

---

## WiFi Packet Structure

WiFi communication is based on structured frames:

- **Management Frames**
  - Used for connection setup (beacon, probe requests)

- **Control Frames**
  - Manage data flow (ACK packets)

- **Data Frames**
  - Carry actual user data

---

## ESP32 and WiFi

The ESP32 used in AixMatrix includes built-in WiFi capability:

### Features:
- 2.4 GHz WiFi support
- Station (client) mode
- Access Point mode
- Sniffing (monitoring mode support in research setups)
- TCP/IP networking stack

### Common Use Cases:
- IoT devices
- Wireless sensors
- Embedded web servers
- Remote monitoring systems

---

## WiFi Security Concepts

Modern WiFi networks use encryption and authentication mechanisms:

### 1. WPA2 (WiFi Protected Access 2)
- Uses AES encryption
- Widely deployed standard

### 2. WPA3 (Modern standard)
- Improved encryption
- Better protection against brute-force attacks
- Stronger handshake security

---

## WiFi Security Principles

- **Encryption:** Protects data from interception  
- **Authentication:** Verifies legitimate users  
- **Integrity:** Ensures data is not modified in transit  

---

## Interference in WiFi

WiFi performance can be affected by:

- Other devices using 2.4 GHz band (Bluetooth, RF modules)
- Physical obstacles (walls, metal surfaces)
- Distance from access point
- Channel congestion

---

## Channels

WiFi networks operate on channels within frequency bands:

- 2.4 GHz band typically has 11–14 channels (region dependent)
- Overlapping channels can cause interference
- Proper channel selection improves performance

---

## Relevance to AixMatrix

AixMatrix helps understand WiFi concepts such as:

- ESP32 wireless communication behavior
- RF spectrum sharing with NRF24L01 modules
- Packet-based communication systems
- Wireless interference and coexistence
- Embedded networking fundamentals

---

## Ethical & Responsible Use

WiFi systems must be used responsibly:

- Do not interfere with networks you do not own or control
- Do not disrupt wireless communication systems
- Follow local cybersecurity and telecommunications laws
- Use monitoring tools only in authorized environments

---

## Author
**Devadath C**  
Project: AixMatrix  
Year: 2026