# Smart Energy Meter with Load Monitoring

## Project Overview

Smart Energy Meter with Load Monitoring is an ESP32-based IoT energy monitoring and load control system designed to measure electrical parameters, monitor energy consumption, calculate electricity cost, and provide remote load control through a web dashboard.

The project combines embedded firmware development, hardware prototyping, custom PCB design, and web-based monitoring into a complete smart energy management solution.

This is the flagship project of my portfolio because it demonstrates skills in embedded systems, PCB design, IoT communication, firmware development, hardware prototyping, and system integration.

---

## Development Workflow

The project was developed using the following workflow:

### 1. Circuit Validation on Zero PCB Prototype

- Hardware prototype assembled on Zero PCB
- Sensor interfaces validated
- Relay control tested
- LCD display tested
- Firmware debugging performed

### 2. Firmware Development

- ESP32 firmware developed
- Voltage monitoring implemented
- Current monitoring implemented
- Power calculation implemented
- Energy calculation implemented
- Cost calculation implemented
- Relay control implemented

### 3. Web Dashboard Development

- Real-time monitoring interface developed
- Remote load control implemented
- WiFi communication integrated

### 4. Custom PCB Design

- Complete PCB designed in KiCad 10
- Component placement completed
- Routing completed
- Ground plane implementation completed
- ERC verification completed
- DRC verification completed
- Manufacturing files generated

---

## System Architecture

```text
AC Load
   │
   ▼
Voltage Sensor (ZMPT101B)
   │
   ▼
Current Sensors (ACS712)
   │
   ▼
ESP32 Controller
   │
   ├── LCD Display
   │
   ├── Relay Control
   │
   └── WiFi Communication
            │
            ▼
      Web Dashboard
```

---

## Hardware Specifications

| Parameter | Value |
|------------|---------|
| Controller | ESP32 |
| Voltage Sensor | ZMPT101B |
| Current Sensors | ACS712 × 2 |
| Display | 16×2 LCD |
| LCD Interface | I2C |
| Relay Module | 2-Channel |
| PCB Software | KiCad 10 |
| PCB Size | 155.5 mm × 107.5 mm |
| PCB Layers | 2 Layer |
| Verification | ERC Passed, DRC Passed |

---

## Features

### Electrical Monitoring

- Voltage Measurement
- Current Measurement
- Power Monitoring
- Energy Monitoring
- Electricity Cost Calculation

### Load Management

- Load-Wise Monitoring
- Manual Load Control
- Remote Load Control
- Relay Switching

### Protection

- High Voltage Detection
- Automatic Load Disconnection
- Status Indication

### User Interface

- LCD Display
- Real-Time Dashboard
- Web-Based Access
- WiFi Connectivity

---

## ESP32 GPIO Mapping

| Function | GPIO |
|-----------|------|
| Relay 1 | GPIO26 |
| Relay 2 | GPIO27 |
| Voltage Sensor | GPIO34 |
| Current Sensor 1 | GPIO35 |
| Current Sensor 2 | GPIO22 |
| LCD SDA | GPIO21 |
| LCD SCL | GPIO22 |
| Green LED | GPIO2 |
| Red LED | GPIO4 |
| Switch 1 | GPIO13 |
| Switch 2 | GPIO14 |

---

## PCB Layout

### Top View

![Top View](TOP_VIEW.png)

---

### Bottom View

![Bottom View](BOTTOM_VIEW.png)

---

### Complete PCB View

![Final View](FINAL_VIEW.png)

---

## 3D Views

### 3D Front View

![3D Front](3D_FRONT_VIEW.png)

---

### 3D Back View

![3D Back](3D_BACK_VIEW.png)

---

## PCB Design Activities

The following PCB design activities were completed:

- Schematic Analysis
- Datasheet Review
- Footprint Verification
- Component Placement
- Routing
- Ground Plane Implementation
- ERC Verification
- DRC Verification
- 3D Verification
- BOM Generation
- Gerber Generation
- Manufacturing File Preparation

---

## Design Verification

### ERC (Electrical Rule Check)

- ERC Performed
- Schematic Verified

### DRC (Design Rule Check)

- DRC Performed
- PCB Layout Verified

---

## Manufacturing Outputs

Available manufacturing outputs:

- Gerber Package
- Drill Files
- Bill of Materials (BOM)
- ERC Report
- DRC Report
- KiCad Project Files
- PCB Images
- 3D Views

---

## Repository Contents

### Hardware

- Schematic PDF
- PCB Layout Files
- KiCad Project Files

### Manufacturing

- Gerber Files
- Drill Files
- BOM

### Documentation

- ERC Report
- DRC Report
- PCB Images
- 3D Render Images

---

## Skills Demonstrated

### PCB Design

- KiCad 10
- Component Placement
- PCB Routing
- Ground Plane Design
- ERC Verification
- DRC Verification
- Gerber Generation

### Embedded Systems

- ESP32 Integration
- Sensor Interfacing
- Relay Interfacing
- LCD Interfacing

### Firmware Development

- Sensor Data Processing
- Energy Monitoring Algorithms
- Protection Logic
- WiFi Communication

### Hardware Prototyping

- Zero PCB Prototyping
- Circuit Validation
- Hardware Debugging

### IoT Systems

- Web Dashboard Development
- Real-Time Monitoring
- Remote Load Control

### System Integration

- Sensor Integration
- ESP32 Integration
- Relay Integration
- LCD Integration
- PCB Hardware Integration

---

## Future Improvements

- Hardware Validation on Fabricated PCB
- Cloud Connectivity
- Mobile Application
- Data Logging
- Measurement Accuracy Improvements
- Advanced Energy Analytics

---

## Author

**Moksh Prajapati**

Electronics Engineering Student

PCB Design | Embedded Systems | IoT | KiCad | Altium Designer
