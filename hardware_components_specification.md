# Smart Home Water Management System
## Hardware Components Specification

---

## Table of Contents
1. [System Overview](#1-system-overview)
2. [Core Components](#2-core-components)
3. [Sensors](#3-sensors)
4. [Actuators & Control](#4-actuators--control)
5. [Communication & Processing](#5-communication--processing)
6. [Power System](#6-power-system)
7. [Enclosures & Mounting](#7-enclosures--mounting)
8. [Bill of Materials (BOM)](#8-bill-of-materials-bom)
9. [Installation Requirements](#9-installation-requirements)

---

## 1. System Overview

### 1.1 System Architecture (Hardware)
```
[Sensors] → [Controller Hub] → [Cloud Server] → [Mobile App]
                ↓
            [Valves]
```

### 1.2 Zone Configuration (Typical Home)
- **Zone 1**: Main water supply line
- **Zone 2**: Kitchen
- **Zone 3**: Bathroom(s)
- **Zone 4**: Garden/Outdoor
- **Zone 5**: Washing machine/Utility

*Note: System is modular - can start with main line only and add zones later*

---

## 2. Core Components

### 2.1 Central Controller Hub (Brain of the System)

#### Option A: ESP32-Based Custom Board (Recommended for Production)
**Component**: ESP32-WROOM-32 Development Board

**Specifications**:
- **Processor**: Dual-core Xtensa 32-bit LX6, up to 240 MHz
- **Memory**: 520 KB SRAM, 4 MB Flash
- **Connectivity**: 
  - WiFi: 802.11 b/g/n (2.4 GHz)
  - Bluetooth: v4.2 BR/EDR and BLE
- **GPIO Pins**: 34 programmable pins
- **ADC**: 18 channels, 12-bit resolution
- **Communication**: UART, SPI, I2C, PWM
- **Operating Voltage**: 3.3V
- **Power Consumption**: 
  - Active: ~160-260 mA
  - Sleep: <5 mA

**Why ESP32?**
- Low cost ($5-10)
- Built-in WiFi and Bluetooth
- Enough pins for multiple sensors/valves
- Large community support
- OTA (Over-The-Air) update capability

**Quantity**: 1 per home installation

**Estimated Cost**: $8-12

---

#### Option B: Raspberry Pi 4 (For Advanced Features)
**Component**: Raspberry Pi 4 Model B (2GB RAM minimum)

**Specifications**:
- **Processor**: Quad-core ARM Cortex-A72, 1.5 GHz
- **Memory**: 2GB/4GB/8GB RAM options
- **Storage**: MicroSD card (32GB recommended)
- **Connectivity**: 
  - WiFi: 802.11ac (2.4/5 GHz)
  - Bluetooth: 5.0
  - Ethernet: Gigabit
- **GPIO**: 40-pin header
- **USB**: 2x USB 3.0, 2x USB 2.0
- **Power**: 5V/3A via USB-C

**Use Case**: If you need local AI processing, database storage, or advanced analytics

**Quantity**: 1 per installation (alternative to ESP32)

**Estimated Cost**: $45-75

---

### 2.2 Backup Communication Module (Optional)

**Component**: SIM800L GSM/GPRS Module

**Specifications**:
- **Network**: GSM/GPRS 850/900/1800/1900 MHz
- **Data**: GPRS Class 10
- **Interface**: UART (Serial)
- **Power**: 3.7-4.2V
- **Current**: 2A peak (during transmission)

**Purpose**: Backup connectivity when WiFi is down

**Quantity**: 1 (optional)

**Estimated Cost**: $10-15

---

## 3. Sensors

### 3.1 Flow Sensors (Water Usage Measurement)

**Component**: YF-S201 Hall Effect Water Flow Sensor

**Specifications**:
- **Flow Range**: 1-30 L/min
- **Operating Voltage**: 5-24V DC
- **Output**: Pulse signal (frequency proportional to flow)
- **Accuracy**: ±10%
- **Pipe Diameter**: 1/2 inch (DN15)
- **Material**: Food-grade plastic (PVC)
- **Operating Temperature**: -25°C to +80°C
- **Thread**: G1/2"
- **Pulse Rate**: ~4.5 pulses/second per liter/minute

**Installation Points**:
- Main water line: 1 sensor
- Each zone: 1 sensor per zone

**Quantity**: 
- Minimum: 1 (main line only)
- Standard: 5 (one per zone)
- Maximum: 10+ (individual tap monitoring)

**Estimated Cost**: $5-8 per sensor

---

#### Alternative: High-Precision Flow Sensor

**Component**: FS300A G3/4" Flow Sensor

**Specifications**:
- **Flow Range**: 1-60 L/min
- **Accuracy**: ±3%
- **Pipe Diameter**: 3/4 inch
- **Better for**: Higher flow areas (main line)

**Estimated Cost**: $12-18 per sensor

---

### 3.2 Pressure Sensors

**Component**: 0-1.2MPa Pressure Transducer Sensor

**Specifications**:
- **Pressure Range**: 0-1.2 MPa (0-174 PSI)
- **Operating Voltage**: 5V DC
- **Output**: 0.5-4.5V analog signal
- **Accuracy**: ±1.5% FS
- **Thread**: G1/4"
- **Material**: Stainless steel
- **Operating Temperature**: -20°C to +85°C
- **Response Time**: <2ms

**Installation Points**:
- Main line inlet: 1 sensor (monitors incoming pressure)
- Optional: After main valve (monitors system pressure)

**Quantity**: 
- Minimum: 1
- Recommended: 2

**Estimated Cost**: $15-25 per sensor

---

### 3.3 Leak Detection Sensors (Optional but Recommended)

**Component**: Water Leak Detection Sensor Module

**Specifications**:
- **Type**: Resistive/Capacitive sensor
- **Operating Voltage**: 3.3-5V DC
- **Output**: Digital (HIGH when dry, LOW when wet)
- **Response Time**: Immediate
- **Detection**: Conductive liquid contact

**Installation Points**:
- Under sinks
- Near water heater
- Basement floor
- Washing machine area
- Bathroom floors

**Quantity**: 3-8 sensors (based on home layout)

**Estimated Cost**: $2-5 per sensor

---

### 3.4 Temperature Sensors (Optional)

**Component**: DS18B20 Waterproof Temperature Sensor

**Specifications**:
- **Temperature Range**: -55°C to +125°C
- **Accuracy**: ±0.5°C (-10°C to +85°C)
- **Interface**: 1-Wire (one pin communication)
- **Operating Voltage**: 3.0-5.5V
- **Cable Length**: 1-3 meters
- **Probe**: Stainless steel, waterproof

**Purpose**: 
- Detect freezing conditions
- Monitor water heater temperature
- Prevent pipe freezing

**Quantity**: 2-4 (optional)

**Estimated Cost**: $3-6 per sensor

---

## 4. Actuators & Control

### 4.1 Motorized Ball Valves (Primary Control)

**Component**: DN15/DN20 Motorized Ball Valve (Normally Closed)

**Specifications**:
- **Valve Type**: 2-way ball valve, brass body
- **Actuator**: Electric motor (CR01/CR02)
- **Operating Voltage**: 
  - AC 220V version OR
  - DC 12V version (recommended for IoT)
- **Pipe Size Options**:
  - DN15 (1/2 inch) - for zones
  - DN20 (3/4 inch) - for main line
  - DN25 (1 inch) - for large homes
- **Opening Time**: 5-10 seconds
- **Control Signal**: 
  - 2-wire (open/close)
  - 3-wire (open/close/common)
  - 5-wire with position feedback
- **Torque**: 2.5-3.5 Nm
- **Material**: 
  - Body: Brass (lead-free)
  - Ball: Chrome-plated brass
  - Seal: PTFE
- **Pressure Rating**: PN25 (25 bar / 362 PSI)
- **Thread Type**: NPT or BSP
- **Manual Override**: Yes (lever on top)
- **Position**: Normally Closed (NC) - fails closed on power loss
- **Lifespan**: 50,000+ cycles

**Installation Points**:
- Main water line: 1 valve (DN20 or DN25)
- Each zone: 1 valve (DN15)

**Quantity**:
- Minimum: 1 (main line only)
- Standard: 5 (one per zone)

**Estimated Cost**: 
- DN15 (12V DC): $25-40
- DN20 (12V DC): $35-50

**Power Requirement**: 
- Operating: 3-5W per valve
- Standby: <0.5W

---

#### Alternative: Solenoid Valves (Lower Cost Option)

**Component**: 1/2" 12V DC Solenoid Valve

**Specifications**:
- **Type**: 2-way normally closed
- **Voltage**: 12V DC
- **Power**: 6-8W
- **Opening Time**: <1 second
- **Material**: Plastic body, rubber seal

**Pros**: 
- Cheaper ($8-15)
- Faster operation
- Lower power

**Cons**: 
- Less durable
- No manual override
- Not food-grade

**Use Case**: Budget builds or non-potable water (garden irrigation)

---

### 4.2 Relay Module (Valve Control)

**Component**: 8-Channel 5V Relay Module

**Specifications**:
- **Channels**: 8 relays (one per valve)
- **Control Voltage**: 5V DC (for ESP32 GPIO)
- **Load**: 10A 250VAC / 10A 30VDC
- **Trigger**: Active LOW or HIGH (configurable)
- **Isolation**: Optocoupler isolation
- **Indicators**: LED per channel
- **Mounting**: PCB with mounting holes

**Purpose**: 
- Interface between low-voltage controller (ESP32) and valves
- Protects ESP32 from valve back-EMF
- Allows control of AC or DC valves

**Quantity**: 1 module (supports up to 8 valves)

**Estimated Cost**: $8-12

---

## 5. Communication & Processing

### 5.1 WiFi Router/Access Point (User-Provided)

**Requirements**:
- **Frequency**: 2.4 GHz (ESP32 compatible)
- **Security**: WPA2 minimum
- **Bandwidth**: Standard home internet sufficient

**Note**: User's existing router - no additional cost

---

### 5.2 Cloud Server (Backend Infrastructure)

**Component**: Cloud hosting service

**Options**:
- **AWS EC2/Lambda**: Scalable, pay-as-you-go
- **Google Cloud**: Firebase for real-time database
- **Azure IoT Hub**: Microsoft ecosystem
- **DigitalOcean**: Simple, fixed pricing

**Estimated Monthly Cost**: $10-50 (scales with users)

---

## 6. Power System

### 6.1 Main Power Supply

**Component**: 12V DC Power Adapter (Wall Plug)

**Specifications**:
- **Input**: 100-240V AC, 50/60 Hz
- **Output**: 12V DC, 5A (60W)
- **Connector**: DC barrel jack (5.5mm x 2.1mm)
- **Protection**: Over-current, over-voltage, short-circuit
- **Cable Length**: 1.5-2 meters
- **Certification**: UL/CE certified

**Purpose**: Power ESP32, relays, valves, and sensors

**Quantity**: 1 per installation

**Estimated Cost**: $10-15

---

### 6.2 Voltage Regulators

#### For ESP32 (3.3V)
**Component**: AMS1117-3.3V Linear Regulator

**Specifications**:
- **Input**: 4.5-12V
- **Output**: 3.3V, 1A
- **Package**: TO-220 or SOT-223

**Quantity**: 1 (usually built into ESP32 dev board)

**Estimated Cost**: $0.50

---

#### For Sensors (5V)
**Component**: LM7805 or Buck Converter

**Specifications**:
- **Input**: 7-35V
- **Output**: 5V, 3A
- **Efficiency**: 85%+ (buck converter)

**Quantity**: 1

**Estimated Cost**: $2-5

---

### 6.3 Battery Backup (Optional)

**Component**: 12V 7Ah Rechargeable Battery + Charging Module

**Specifications**:
- **Type**: Sealed Lead Acid (SLA) or Li-ion
- **Voltage**: 12V
- **Capacity**: 7Ah (provides ~3-5 hours backup)
- **Charging**: Automatic trickle charge

**Purpose**: Keep system running during power outages

**Quantity**: 1 (optional)

**Estimated Cost**: $20-30

---

## 7. Enclosures & Mounting

### 7.1 Controller Enclosure

**Component**: Waterproof Junction Box (IP65)

**Specifications**:
- **Size**: 200mm x 120mm x 75mm
- **Material**: ABS plastic
- **Rating**: IP65 (dust-tight, water-resistant)
- **Mounting**: Wall-mount with screws
- **Cable Entries**: Waterproof cable glands

**Purpose**: House ESP32, relays, power supply

**Quantity**: 1

**Estimated Cost**: $10-15

---

### 7.2 Sensor/Valve Mounting

**Components Needed**:
- **Pipe fittings**: T-joints, elbows, adapters
- **Thread tape**: PTFE tape for sealing
- **Pipe clamps**: Secure sensors in place
- **Cable ties**: Wire management

**Estimated Cost**: $20-30 (miscellaneous)

---

## 8. Bill of Materials (BOM)

### 8.1 Starter Kit (Main Line Control Only)

| Component | Quantity | Unit Price | Total |
|-----------|----------|------------|-------|
| ESP32 Dev Board | 1 | $10 | $10 |
| Flow Sensor (YF-S201) | 1 | $6 | $6 |
| Pressure Sensor | 1 | $20 | $20 |
| Motorized Valve DN20 (12V) | 1 | $40 | $40 |
| Relay Module (8-ch) | 1 | $10 | $10 |
| 12V Power Supply (5A) | 1 | $12 | $12 |
| Enclosure (IP65) | 1 | $12 | $12 |
| Leak Sensors | 3 | $3 | $9 |
| Wiring & Connectors | - | - | $15 |
| Pipe Fittings & Hardware | - | - | $20 |
| **TOTAL** | | | **$154** |

---

### 8.2 Standard Kit (5 Zones)

| Component | Quantity | Unit Price | Total |
|-----------|----------|------------|-------|
| ESP32 Dev Board | 1 | $10 | $10 |
| Flow Sensors (YF-S201) | 5 | $6 | $30 |
| Pressure Sensors | 2 | $20 | $40 |
| Motorized Valves DN15 (12V) | 4 | $30 | $120 |
| Motorized Valve DN20 (12V) | 1 | $40 | $40 |
| Relay Module (8-ch) | 1 | $10 | $10 |
| 12V Power Supply (5A) | 1 | $12 | $12 |
| Enclosure (IP65) | 1 | $12 | $12 |
| Leak Sensors | 6 | $3 | $18 |
| Temperature Sensors | 2 | $5 | $10 |
| Wiring & Connectors | - | - | $30 |
| Pipe Fittings & Hardware | - | - | $50 |
| **TOTAL** | | | **$382** |

---

### 8.3 Premium Kit (5 Zones + Backup)

Add to Standard Kit:
- SIM800L GSM Module: $12
- Battery Backup System: $25
- High-precision flow sensors: +$40 (upgrade)

**TOTAL: ~$459**

---

## 9. Installation Requirements

### 9.1 Tools Needed

**For Installation**:
- Pipe wrench or adjustable wrench
- Pipe cutter or hacksaw
- Screwdriver set (Phillips & flathead)
- Drill with bits (for mounting)
- Wire strippers & crimpers
- Multimeter (for testing)
- Teflon/PTFE tape
- Soldering iron (for custom connections)

---

### 9.2 Plumbing Requirements

**Access Points**:
- Main water shutoff valve location
- Access to pipes for each zone
- Minimum 12 inches clearance for valve installation
- Drain access for initial testing

**Pipe Compatibility**:
- Works with: PVC, CPVC, PEX, copper, galvanized steel
- Thread adapters may be needed for different pipe types

---

### 9.3 Electrical Requirements

**Power**:
- Standard 110-240V AC outlet near controller location
- Grounded outlet recommended
- Surge protector recommended

**Wiring**:
- 22-24 AWG wire for sensor connections
- 18-20 AWG for valve power
- CAT5/CAT6 cable for long runs (optional)
- Max recommended cable length: 10 meters per sensor

---

### 9.4 Network Requirements

**WiFi**:
- 2.4 GHz WiFi network
- WPA2/WPA3 security
- Router within 15 meters of controller (or WiFi extender)
- Static IP reservation recommended (via router DHCP)

**Internet**:
- Minimum 1 Mbps upload/download
- Port forwarding capability (for remote access)
- Cloud service requires continuous internet

---

## 10. Technical Considerations

### 10.1 Scalability

**Starting Small**:
- Begin with main line valve only ($154)
- Add zones incrementally as budget allows
- Controller supports up to 8 zones without hardware changes

**Expanding**:
- Additional relay modules can daisy-chain
- ESP32 GPIO expansion via I2C/SPI expanders
- Multiple controller hubs for very large properties

---

### 10.2 Maintenance Requirements

**Regular Maintenance**:
- Flow sensor cleaning: Every 6 months
- Valve cycling test: Monthly
- Battery check: Every 3 months (if using backup)
- Firmware updates: As released

**Expected Lifespan**:
- Flow sensors: 3-5 years
- Motorized valves: 5-10 years (50,000+ cycles)
- Controller: 5-7 years
- Power supply: 3-5 years

---

### 10.3 Safety & Compliance

**Certifications Needed** (for commercial sale):
- **UL Listing**: Electrical safety
- **NSF/ANSI 61**: Drinking water components
- **FCC**: Wireless communications
- **CE Marking**: European compliance (if selling in EU)

**Safety Features**:
- Fail-safe valve design (closes on power loss)
- Over-current protection on power supply
- Waterproof enclosures for electronics
- Manual override on all valves

---

## 11. Sourcing Components

### 11.1 Recommended Suppliers

**Online Retailers**:
- **AliExpress/Alibaba**: Bulk orders, cheapest (2-4 week shipping)
- **Amazon**: Fast shipping, higher prices, good for prototyping
- **DigiKey/Mouser**: Quality components, reliable, technical support
- **Adafruit/SparkFun**: Developer-friendly, tutorials included

**Local**:
- Home Depot/Lowe's: Plumbing fittings, basic hardware
- Electronics stores: Wire, connectors, tools

---

### 11.2 Cost Optimization Tips

**Reduce Costs**:
1. Buy in bulk (10+ units = 20-30% savings)
2. Use solenoid valves instead of motorized ($120 → $50)
3. Single zone initially, expand later
4. 3D print custom enclosures
5. Use NodeMCU instead of ESP32 ($4 vs $10)

**Don't Skimp On**:
- Valves (reliability critical)
- Power supply (cheap ones fail)
- Pressure sensors (accuracy matters)

---

## 12. Next Steps

With this hardware specification, you can:

1. ✅ Order components for a prototype
2. ✅ Design PCB layout (if going custom board route)
3. ⬜ Create wiring diagrams
4. ⬜ Design system architecture
5. ⬜ Develop firmware for ESP32
6. ⬜ Build mobile app
7. ⬜ Create API documentation

**Recommended Next Document**: System Architecture & Wiring Diagrams

---

*Document Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System - Hardware Specification*
