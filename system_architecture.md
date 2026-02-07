# Smart Home Water Management System
## System Architecture Documentation

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Hardware Architecture](#2-hardware-architecture)
3. [Software Architecture](#3-software-architecture)
4. [Communication Architecture](#4-communication-architecture)
5. [Data Flow](#5-data-flow)
6. [Network Architecture](#6-network-architecture)
7. [Security Architecture](#7-security-architecture)
8. [Deployment Architecture](#8-deployment-architecture)
9. [Wiring Diagrams](#9-wiring-diagrams)
10. [System States & Logic](#10-system-states--logic)

---

## 1. Architecture Overview

### 1.1 High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ Mobile App   │  │  Web App     │  │ Voice Assistant│        │
│  │ (iOS/Android)│  │  (Browser)   │  │ (Future)      │        │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└────────────┬────────────────┬────────────────┬─────────────────┘
             │                │                │
             │    HTTPS/WSS   │                │
             ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CLOUD LAYER                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Backend Server / API Gateway                │  │
│  │  ┌─────────────┐ ┌──────────┐ ┌────────────┐           │  │
│  │  │ REST API    │ │ WebSocket│ │ Auth Service│           │  │
│  │  └─────────────┘ └──────────┘ └────────────┘           │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   Database Layer                         │  │
│  │  ┌─────────────┐ ┌──────────┐ ┌────────────┐           │  │
│  │  │ User DB     │ │ Sensor DB│ │ Analytics DB│           │  │
│  │  │ (PostgreSQL)│ │(TimeSeries)│ │ (MongoDB)  │          │  │
│  │  └─────────────┘ └──────────┘ └────────────┘           │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────┬────────────────────────────────────────────────────┘
             │
             │    MQTT/HTTP
             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EDGE LAYER (Home)                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              ESP32 Controller Hub                        │  │
│  │  ┌─────────────┐ ┌──────────┐ ┌────────────┐           │  │
│  │  │WiFi Module  │ │MQTT Client│ │Local Logic │           │  │
│  │  └─────────────┘ └──────────┘ └────────────┘           │  │
│  └──────────────────────────────────────────────────────────┘  │
│           │              │              │                      │
│           ▼              ▼              ▼                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐             │
│  │  Sensors    │ │   Valves    │ │ Relay Module│             │
│  │             │ │             │ │             │             │
│  │ • Flow      │ │ • Zone 1-5  │ │ • 8-Channel │             │
│  │ • Pressure  │ │ • Motorized │ │ • 12V DC    │             │
│  │ • Leak Det. │ │ • NC Type   │ │             │             │
│  │ • Temp      │ │             │ │             │             │
│  └─────────────┘ └─────────────┘ └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                     ┌─────────────────┐
                     │  Physical Water │
                     │  Distribution   │
                     │  System         │
                     └─────────────────┘
```

---

## 2. Hardware Architecture

### 2.1 Controller Hub Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32 CONTROLLER HUB                     │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           ESP32-WROOM-32 Module                      │  │
│  │                                                      │  │
│  │  Core 0:              Core 1:                       │  │
│  │  • WiFi Handler       • Sensor Reading             │  │
│  │  • MQTT Client        • Valve Control              │  │
│  │  • Web Server         • Local Automation           │  │
│  │                                                      │  │
│  │  Memory:                                            │  │
│  │  • SRAM: 520KB                                      │  │
│  │  • Flash: 4MB (firmware + local config)            │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  GPIO Pin Assignments:                                      │
│  ┌────────────┬──────────────────────────────────────────┐ │
│  │ GPIO 0-7   │ Relay Control (Valve 1-8)               │ │
│  │ GPIO 12-16 │ Flow Sensor Inputs (Pulse counting)     │ │
│  │ GPIO 32-35 │ Analog Inputs (Pressure sensors)        │ │
│  │ GPIO 21,22 │ I2C (SDA, SCL) - Future expansion       │ │
│  │ GPIO 18-23 │ SPI - LCD display (optional)            │ │
│  │ GPIO 25-26 │ Leak detection sensors                  │ │
│  │ GPIO 4     │ 1-Wire (Temperature sensors)            │ │
│  └────────────┴──────────────────────────────────────────┘ │
│                                                             │
│  Power Management:                                          │
│  • Input: 12V DC @ 5A                                      │
│  • Regulation: 12V → 5V → 3.3V                            │
│  • Backup: Optional battery monitoring on GPIO 36          │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Sensor Network Topology

```
                    ┌────────────────┐
                    │  ESP32 Hub     │
                    └────────┬───────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│ Main Line     │    │  Zone 1       │    │  Zone 2       │
│               │    │  (Kitchen)    │    │  (Bathroom)   │
│ • Flow Sensor │    │ • Flow Sensor │    │ • Flow Sensor │
│ • Pressure    │    │ • Valve       │    │ • Valve       │
│ • Valve       │    │ • Leak Detect │    │ • Leak Detect │
│ • Temp Sensor │    └───────────────┘    └───────────────┘
└───────────────┘            
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  Zone 3       │    │  Zone 4       │    │  Zone 5       │
│  (Bathroom 2) │    │  (Garden)     │    │  (Utility)    │
│ • Flow Sensor │    │ • Flow Sensor │    │ • Flow Sensor │
│ • Valve       │    │ • Valve       │    │ • Valve       │
│ • Leak Detect │    │ • Temp Sensor │    │ • Leak Detect │
└───────────────┘    └───────────────┘    └───────────────┘
```

### 2.3 Power Distribution

```
┌──────────────────────────────────────────────────────────┐
│                   POWER SYSTEM                           │
└──────────────────────────────────────────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │ 110-240V AC       │
                    │ Wall Outlet       │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │ 12V 5A DC         │
                    │ Power Adapter     │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │  Distribution     │
                    │  Block            │
                    └─────────┬─────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼
    ┌─────────┐         ┌─────────┐         ┌─────────┐
    │ 12V Bus │         │ 5V Rail │         │ 3.3V Rail│
    │         │         │         │         │         │
    │ Valves  │         │ Sensors │         │ ESP32   │
    │ Relays  │         │ Relay   │         │ Logic   │
    └─────────┘         └─────────┘         └─────────┘
         │                    │                    
         │              ┌─────▼─────┐             
         │              │ LM7805 or │             
         │              │ Buck Conv.│             
         │              └─────┬─────┘             
         │                    │                    
         │              ┌─────▼─────┐             
         └──────────────│ AMS1117   │             
                        │ 3.3V Reg  │             
                        └───────────┘             

Optional Battery Backup:
    ┌─────────────────┐
    │ 12V 7Ah Battery │──┐
    └─────────────────┘  │
    ┌─────────────────┐  │
    │ Charge Control  │──┤
    │ Module          │  │
    └─────────────────┘  │
                         ▼
                    (to 12V bus)
```

---

## 3. Software Architecture

### 3.1 Firmware Architecture (ESP32)

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32 FIRMWARE LAYERS                    │
├─────────────────────────────────────────────────────────────┤
│                    Application Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ Automation   │  │ Analytics    │  │ Notification    │  │
│  │ Engine       │  │ Engine       │  │ Manager         │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    Business Logic Layer                     │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ Valve        │  │ Sensor       │  │ Leak Detection  │  │
│  │ Controller   │  │ Manager      │  │ Algorithm       │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    Communication Layer                      │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ MQTT Client  │  │ HTTP Client  │  │ WebSocket       │  │
│  │ (PubSubClient│  │ (HTTPClient) │  │ Server          │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    Hardware Abstraction Layer               │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ GPIO Driver  │  │ ADC Driver   │  │ I2C/SPI Driver  │  │
│  │              │  │              │  │                 │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    Operating System (FreeRTOS)              │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ Task         │  │ Memory       │  │ Timer           │  │
│  │ Scheduler    │  │ Management   │  │ Management      │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Firmware Tasks (FreeRTOS)

```
┌──────────────────────────────────────────────────────────┐
│                   FREERTOS TASKS                         │
├─────────────┬──────────────┬──────────┬─────────────────┤
│ Task Name   │ Priority     │ Period   │ Core Assignment │
├─────────────┼──────────────┼──────────┼─────────────────┤
│ WiFi Task   │ High (4)     │ Event    │ Core 0          │
│ MQTT Task   │ High (4)     │ Event    │ Core 0          │
│ Sensor Read │ Medium (3)   │ 1 sec    │ Core 1          │
│ Flow Calc   │ High (4)     │ 100ms    │ Core 1          │
│ Valve Ctrl  │ High (4)     │ Event    │ Core 1          │
│ Leak Detect │ Critical (5) │ 500ms    │ Core 1          │
│ Analytics   │ Low (1)      │ 60 sec   │ Core 1          │
│ Watchdog    │ Critical (5) │ 10 sec   │ Core 0          │
│ OTA Update  │ Low (1)      │ Event    │ Core 0          │
└─────────────┴──────────────┴──────────┴─────────────────┘
```

### 3.3 Backend Server Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLOUD BACKEND SERVER                     │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              API Gateway / Load Balancer             │  │
│  │                    (NGINX / AWS ALB)                 │  │
│  └──────────────────┬───────────────────────────────────┘  │
│                     │                                       │
│  ┌──────────────────▼───────────────────────────────────┐  │
│  │                Application Servers                   │  │
│  │              (Node.js / Python / Go)                 │  │
│  │                                                      │  │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │  │
│  │  │ REST API   │  │ WebSocket  │  │ MQTT Broker  │  │  │
│  │  │ Service    │  │ Service    │  │ (Mosquitto)  │  │  │
│  │  └────────────┘  └────────────┘  └──────────────┘  │  │
│  │                                                      │  │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │  │
│  │  │ Auth       │  │ Device     │  │ Analytics    │  │  │
│  │  │ Service    │  │ Manager    │  │ Service      │  │  │
│  │  └────────────┘  └────────────┘  └──────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│                     │                                       │
│  ┌──────────────────▼───────────────────────────────────┐  │
│  │                  Database Layer                      │  │
│  │                                                      │  │
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │  │
│  │  │ PostgreSQL │  │ InfluxDB   │  │ Redis Cache  │  │  │
│  │  │ (Users,    │  │ (Time-     │  │ (Sessions,   │  │  │
│  │  │  Devices,  │  │  Series    │  │  Real-time   │  │  │
│  │  │  Config)   │  │  Data)     │  │  Data)       │  │  │
│  │  └────────────┘  └────────────┘  └──────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│                     │                                       │
│  ┌──────────────────▼───────────────────────────────────┐  │
│  │              External Services                       │  │
│  │  • Email (SendGrid)                                  │  │
│  │  • Push Notifications (Firebase)                     │  │
│  │  • SMS (Twilio)                                      │  │
│  │  • Analytics (Google Analytics)                      │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3.4 Mobile App Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    MOBILE APPLICATION                       │
│                 (React Native / Flutter)                    │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                Presentation Layer                    │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │  │
│  │  │Dashboard │  │ Controls │  │ Settings Screen  │  │  │
│  │  │ Screen   │  │ Screen   │  │                  │  │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │               Business Logic Layer                   │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │  │
│  │  │ State    │  │ Valve    │  │ Analytics        │  │  │
│  │  │ Manager  │  │ Control  │  │ Engine           │  │  │
│  │  │ (Redux)  │  │ Logic    │  │                  │  │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │               Data Access Layer                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │  │
│  │  │ API      │  │ WebSocket│  │ Local Storage    │  │  │
│  │  │ Client   │  │ Client   │  │ (SQLite/Realm)   │  │  │
│  │  └──────────┘  └──────────┘  └──────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                   Services                           │  │
│  │  • Push Notifications                                │  │
│  │  • Background Tasks                                  │  │
│  │  • Biometric Authentication                          │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Communication Architecture

### 4.1 Communication Protocols

```
┌──────────────┐                          ┌──────────────┐
│  Mobile App  │                          │ Cloud Server │
└──────┬───────┘                          └──────┬───────┘
       │                                         │
       │  1. HTTPS REST API                     │
       │     (Commands, Config, User Data)      │
       │────────────────────────────────────────▶│
       │                                         │
       │  2. WebSocket                           │
       │     (Real-time updates, Live data)      │
       │◀───────────────────────────────────────▶│
       │                                         │
                                                 │
                                                 │
                                    3. MQTT      │
                                    (Device Comms)│
                                                 │
                                                 ▼
                                         ┌───────────────┐
                                         │ MQTT Broker   │
                                         │ (Mosquitto)   │
                                         └───────┬───────┘
                                                 │
                                    4. MQTT      │
                                    (Sub/Pub)    │
                                                 │
                                                 ▼
                                         ┌───────────────┐
                                         │  ESP32 Hub    │
                                         └───────────────┘
```

### 4.2 MQTT Topic Structure

```
Topics Hierarchy:

home/{home_id}/devices/{device_id}/status
  └─ Publishes: Device online/offline status

home/{home_id}/devices/{device_id}/telemetry
  └─ Publishes: Sensor data (flow, pressure, temp)

home/{home_id}/devices/{device_id}/commands
  └─ Subscribes: Commands from server (valve control)

home/{home_id}/zones/{zone_id}/flow
  └─ Publishes: Flow rate per zone

home/{home_id}/zones/{zone_id}/valve
  └─ Subscribes: Valve control commands
  └─ Publishes: Valve state updates

home/{home_id}/alerts/leak
  └─ Publishes: Leak detection alerts

home/{home_id}/alerts/pressure
  └─ Publishes: Pressure anomaly alerts

home/{home_id}/system/config
  └─ Subscribes: Configuration updates (OTA, settings)


Example Messages:

Telemetry (Published by ESP32):
{
  "timestamp": 1707321600,
  "zone_id": "main",
  "flow_rate": 12.5,
  "pressure": 45.2,
  "temperature": 22.3,
  "valve_state": "open"
}

Command (Published by Server, consumed by ESP32):
{
  "command": "valve_control",
  "zone_id": "kitchen",
  "action": "close",
  "timestamp": 1707321610
}

Alert (Published by ESP32):
{
  "alert_type": "leak_detected",
  "zone_id": "bathroom",
  "severity": "high",
  "flow_rate": 25.8,
  "threshold": 15.0,
  "timestamp": 1707321620
}
```

### 4.3 REST API Endpoints

```
Authentication:
POST   /api/v1/auth/register          - Register new user
POST   /api/v1/auth/login             - User login
POST   /api/v1/auth/refresh           - Refresh token
POST   /api/v1/auth/logout            - User logout

User Management:
GET    /api/v1/users/profile          - Get user profile
PUT    /api/v1/users/profile          - Update profile
DELETE /api/v1/users/account          - Delete account

Device Management:
GET    /api/v1/devices                - List all devices
GET    /api/v1/devices/{id}           - Get device details
POST   /api/v1/devices                - Register new device
PUT    /api/v1/devices/{id}           - Update device config
DELETE /api/v1/devices/{id}           - Remove device

Zone Management:
GET    /api/v1/zones                  - List all zones
GET    /api/v1/zones/{id}             - Get zone details
POST   /api/v1/zones                  - Create new zone
PUT    /api/v1/zones/{id}             - Update zone config
DELETE /api/v1/zones/{id}             - Delete zone

Valve Control:
POST   /api/v1/zones/{id}/valve/open  - Open valve
POST   /api/v1/zones/{id}/valve/close - Close valve
GET    /api/v1/zones/{id}/valve       - Get valve status

Telemetry & Analytics:
GET    /api/v1/telemetry/current      - Current readings
GET    /api/v1/telemetry/history      - Historical data
  Query params: ?from=timestamp&to=timestamp&zone_id=X
  
GET    /api/v1/analytics/usage/daily  - Daily usage stats
GET    /api/v1/analytics/usage/weekly - Weekly stats
GET    /api/v1/analytics/usage/monthly- Monthly stats
GET    /api/v1/analytics/cost         - Cost estimation

Alerts & Notifications:
GET    /api/v1/alerts                 - List alerts
GET    /api/v1/alerts/{id}            - Get alert details
PUT    /api/v1/alerts/{id}/acknowledge- Acknowledge alert
DELETE /api/v1/alerts/{id}            - Dismiss alert

Automation:
GET    /api/v1/automations            - List automations
POST   /api/v1/automations            - Create automation
PUT    /api/v1/automations/{id}       - Update automation
DELETE /api/v1/automations/{id}       - Delete automation

System:
GET    /api/v1/system/health          - System health check
GET    /api/v1/system/version         - API version
POST   /api/v1/system/feedback        - Submit feedback
```

---

## 5. Data Flow

### 5.1 Sensor Data Flow (Telemetry)

```
┌─────────────┐
│Flow Sensor  │ Sends pulse signal (GPIO interrupt)
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│ ESP32 - Sensor Read Task            │
│ • Count pulses over 1 sec           │
│ • Calculate: flow_rate = pulses/4.5 │
│ • Read pressure (ADC)               │
│ • Read temperature (1-Wire)         │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│ ESP32 - Analytics Task              │
│ • Aggregate data                    │
│ • Detect anomalies                  │
│ • Check thresholds                  │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│ ESP32 - MQTT Task                   │
│ Publish to:                         │
│ home/{id}/zones/{zone}/telemetry    │
└──────┬──────────────────────────────┘
       │
       ▼ (MQTT over WiFi)
┌─────────────────────────────────────┐
│ Cloud - MQTT Broker                 │
│ • Receive message                   │
│ • Route to subscribers              │
└──────┬──────────────────────────────┘
       │
       ├──────────────┐
       │              │
       ▼              ▼
┌─────────────┐  ┌─────────────────┐
│ Backend API │  │ Mobile App      │
│ • Store DB  │  │ • Update UI     │
│ • Analytics │  │ • Show alert    │
│ • Alerts    │  │   if needed     │
└─────────────┘  └─────────────────┘
```

### 5.2 Valve Control Flow (Command)

```
┌─────────────┐
│ Mobile App  │ User taps "Close Kitchen Valve"
└──────┬──────┘
       │
       ▼ (HTTPS POST)
┌─────────────────────────────────────┐
│ Backend API                         │
│ POST /api/v1/zones/kitchen/valve/   │
│       close                         │
│ • Validate user auth                │
│ • Check permissions                 │
│ • Log command                       │
└──────┬──────────────────────────────┘
       │
       ▼ (MQTT Publish)
┌─────────────────────────────────────┐
│ MQTT Broker                         │
│ Topic: home/{id}/zones/kitchen/valve│
│ Payload: {"action": "close"}        │
└──────┬──────────────────────────────┘
       │
       ▼ (MQTT Subscribe)
┌─────────────────────────────────────┐
│ ESP32 - MQTT Task                   │
│ • Receive command                   │
│ • Validate message                  │
│ • Queue for execution               │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│ ESP32 - Valve Control Task          │
│ • Set GPIO LOW (activate relay)     │
│ • Wait for motor to complete (~5s)  │
│ • Read valve position sensor        │
│ • Confirm state change              │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────┐
│ ESP32 - MQTT Task                   │
│ Publish confirmation:               │
│ home/{id}/zones/kitchen/valve       │
│ Payload: {"state": "closed"}        │
└──────┬──────────────────────────────┘
       │
       ▼
┌─────────────┐  ┌─────────────────┐
│ Backend API │  │ Mobile App      │
│ • Update DB │  │ • Update button │
│ • Log event │  │ • Show "Closed" │
└─────────────┘  └─────────────────┘
```

### 5.3 Leak Detection Flow (Alert)

```
┌─────────────┐
│Flow Sensor  │ Detects continuous flow for 10+ minutes
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│ ESP32 - Leak Detection Task         │
│ • Monitor flow patterns             │
│ • Check: flow > 0 AND no valve ops  │
│ • Timer: 10 min continuous flow     │
│ • TRIGGER: Leak detected!           │
└──────┬──────────────────────────────┘
       │
       ├──────────────┐
       │              │
       ▼              ▼
┌─────────────┐  ┌─────────────────────┐
│ Local Action│  │ Alert Notification  │
│ • Close all │  │ • Publish to MQTT   │
│   valves    │  │   alerts/leak       │
│ • Sound     │  └──────┬──────────────┘
│   buzzer    │         │
└─────────────┘         │
                        ▼
              ┌──────────────────────┐
              │ Cloud - Alert Service│
              │ • Store alert in DB  │
              │ • Send push notif    │
              │ • Send email         │
              │ • Send SMS (critical)│
              └──────┬───────────────┘
                     │
                     ▼
              ┌─────────────────┐
              │ Mobile App      │
              │ • Push notif    │
              │ • In-app alert  │
              │ • Vibrate/Sound │
              └─────────────────┘
```

---

## 6. Network Architecture

### 6.1 Network Topology

```
                    ┌──────────────┐
                    │   Internet   │
                    └──────┬───────┘
                           │
                           │
                    ┌──────▼───────┐
                    │  Cloud VPC   │
                    │              │
                    │ ┌──────────┐ │
                    │ │ Web      │ │
                    │ │ Server   │ │
                    │ └────┬─────┘ │
                    │      │       │
                    │ ┌────▼─────┐ │
                    │ │ App      │ │
                    │ │ Server   │ │
                    │ └────┬─────┘ │
                    │      │       │
                    │ ┌────▼─────┐ │
                    │ │ Database │ │
                    │ └──────────┘ │
                    └──────┬───────┘
                           │
                           │ Firewall
                           │
    ┌──────────────────────┴──────────────────────┐
    │                                             │
    ▼                                             ▼
┌─────────┐                                 ┌──────────┐
│ Mobile  │                                 │  Home    │
│ Network │                                 │ Network  │
│ (4G/5G) │                                 │          │
└─────────┘                                 └────┬─────┘
                                                 │
                                          ┌──────▼──────┐
                                          │ WiFi Router │
                                          │ (2.4GHz)    │
                                          └──────┬──────┘
                                                 │
                                          ┌──────▼──────┐
                                          │  ESP32 Hub  │
                                          │ 192.168.1.X │
                                          └─────────────┘
```

### 6.2 IP Addressing & Ports

```
ESP32 Device:
• IP: DHCP assigned (recommend static reservation)
• Ports:
  - 1883: MQTT (outbound)
  - 8883: MQTT over TLS (outbound)
  - 80: HTTP (local web interface, optional)
  - 443: HTTPS (API calls, outbound)

Cloud Server:
• IP: Static (via cloud provider)
• Ports:
  - 443: HTTPS (REST API, WebSocket)
  - 1883: MQTT (if using direct connect)
  - 8883: MQTT over TLS (recommended)
  - 22: SSH (admin only, restricted IP)
```

### 6.3 Firewall Rules

```
ESP32 Outbound (Home Router):
✓ Allow: TCP 443 (HTTPS)
✓ Allow: TCP 1883/8883 (MQTT)
✓ Allow: UDP 53 (DNS)
✓ Allow: UDP 123 (NTP - time sync)
✗ Block: All other outbound

ESP32 Inbound:
✗ Block: All inbound connections
  (Device initiates all connections)

Cloud Server Inbound:
✓ Allow: TCP 443 from 0.0.0.0/0 (public HTTPS)
✓ Allow: TCP 1883/8883 from device IPs (MQTT)
✓ Allow: TCP 22 from admin IPs only (SSH)
✗ Block: All other inbound
```

---

## 7. Security Architecture

### 7.1 Security Layers

```
┌─────────────────────────────────────────────────────────┐
│                    SECURITY LAYERS                      │
├─────────────────────────────────────────────────────────┤
│ 1. Application Security                                │
│    • JWT tokens (15min access, 7day refresh)           │
│    • Role-based access control (RBAC)                  │
│    • Input validation & sanitization                   │
│    • Rate limiting (100 req/min per user)              │
├─────────────────────────────────────────────────────────┤
│ 2. Transport Security                                  │
│    • TLS 1.3 for all connections                       │
│    • Certificate pinning (mobile app)                  │
│    • MQTT over TLS (port 8883)                         │
├─────────────────────────────────────────────────────────┤
│ 3. Device Security                                     │
│    • Unique device ID & secret key                     │
│    • Secure boot (ESP32)                               │
│    • Encrypted firmware storage                        │
│    • OTA signature verification                        │
├─────────────────────────────────────────────────────────┤
│ 4. Data Security                                       │
│    • Encryption at rest (AES-256)                      │
│    • Encryption in transit (TLS)                       │
│    • Password hashing (bcrypt, cost 12)                │
│    • PII data masking in logs                          │
├─────────────────────────────────────────────────────────┤
│ 5. Network Security                                    │
│    • Firewall rules (whitelist only)                   │
│    • DDoS protection (CloudFlare/AWS Shield)           │
│    • VPC isolation (cloud resources)                   │
│    • Intrusion detection (IDS/IPS)                     │
└─────────────────────────────────────────────────────────┘
```

### 7.2 Authentication Flow

```
User Registration:
1. User submits email + password
2. Server validates input
3. Server generates salt, hashes password (bcrypt)
4. Server creates user record in DB
5. Server sends verification email
6. User clicks link to verify
7. Account activated

Device Pairing:
1. User scans QR code on device (contains device_id)
2. App requests pairing: POST /api/v1/devices
3. Server generates device_secret
4. Server stores mapping: user_id ↔ device_id
5. App displays device_secret
6. User enters secret into ESP32 (via web interface)
7. ESP32 stores credentials in flash (encrypted)
8. Pairing complete

User Login:
1. User submits credentials
2. Server validates username/password
3. Server generates:
   • access_token (JWT, 15min expiry)
   • refresh_token (JWT, 7day expiry)
4. Server returns tokens to app
5. App stores tokens in secure storage

API Request:
1. App includes: Authorization: Bearer {access_token}
2. Server validates JWT signature
3. Server checks expiry
4. If valid: process request
5. If expired: return 401, app uses refresh_token

Device Authentication (MQTT):
1. ESP32 connects to MQTT broker
2. Client ID: device_{device_id}
3. Username: device_id
4. Password: device_secret (HMAC of device_id + timestamp)
5. Broker validates credentials
6. Connection established
```

---

## 8. Deployment Architecture

### 8.1 Cloud Deployment (AWS Example)

```
┌─────────────────────────────────────────────────────────┐
│                      AWS CLOUD                          │
│                                                         │
│  ┌───────────────────────────────────────────────────┐ │
│  │          Route 53 (DNS)                           │ │
│  │          api.watercontrol.com                     │ │
│  └─────────────────┬─────────────────────────────────┘ │
│                    │                                    │
│  ┌─────────────────▼─────────────────────────────────┐ │
│  │  CloudFront (CDN) + WAF                           │ │
│  │  • DDoS protection                                │ │
│  │  • SSL termination                                │ │
│  └─────────────────┬─────────────────────────────────┘ │
│                    │                                    │
│  ┌─────────────────▼─────────────────────────────────┐ │
│  │  Application Load Balancer                        │ │
│  │  • Health checks                                  │ │
│  │  • Auto-scaling trigger                           │ │
│  └─────────────────┬─────────────────────────────────┘ │
│                    │                                    │
│       ┌────────────┴────────────┐                      │
│       │                         │                      │
│  ┌────▼─────┐            ┌─────▼────┐                 │
│  │ ECS/EC2  │            │ ECS/EC2  │                 │
│  │ Instance │            │ Instance │                 │
│  │ (App)    │            │ (App)    │                 │
│  └────┬─────┘            └─────┬────┘                 │
│       │                        │                       │
│       └────────────┬───────────┘                       │
│                    │                                    │
│  ┌─────────────────▼─────────────────────────────────┐ │
│  │                  VPC                              │ │
│  │                                                   │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │ │
│  │  │ RDS      │  │ ElastiCache│ │ IoT Core     │  │ │
│  │  │(Postgres)│  │ (Redis)   │  │ (MQTT)       │  │ │
│  │  └──────────┘  └──────────┘  └──────────────┘  │ │
│  │                                                   │ │
│  │  ┌──────────────────────────────────────────┐   │ │
│  │  │          S3 Buckets                      │   │ │
│  │  │  • Firmware files (OTA)                  │   │ │
│  │  │  • User uploads                          │   │ │
│  │  │  • Logs & backups                        │   │ │
│  │  └──────────────────────────────────────────┘   │ │
│  └───────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### 8.2 Scaling Strategy

```
Traffic Level: 
  100 users     → 1 EC2 instance (t3.small)
  1,000 users   → 2-3 instances (auto-scale)
  10,000 users  → 5-10 instances + CDN
  100,000 users → 20+ instances + read replicas

Database:
  < 1K users    → Single RDS instance
  < 10K users   → RDS with read replicas
  > 10K users   → Sharding by region/user_id

MQTT Broker:
  < 5K devices  → Single Mosquitto instance
  < 50K devices → Mosquitto cluster (3-5 nodes)
  > 50K devices → AWS IoT Core (managed, scales auto)
```

---

## 9. Wiring Diagrams

### 9.1 Main Controller Wiring

```
ESP32 PIN CONNECTIONS:

Power:
  VIN (5V)    ────────┬────── +5V Rail
  GND         ────────┴────── Ground Rail
  3V3         ───────────────  3.3V Output (max 600mA)

Flow Sensors (Pulse Inputs):
  GPIO 12     ───────────────  Main Line Flow Sensor (signal)
  GPIO 13     ───────────────  Zone 1 Flow Sensor
  GPIO 14     ───────────────  Zone 2 Flow Sensor
  GPIO 27     ───────────────  Zone 3 Flow Sensor
  GPIO 26     ───────────────  Zone 4 Flow Sensor

Pressure Sensors (Analog):
  GPIO 32 (ADC1_4)  ──────────  Main Pressure Sensor (0-4.5V)
  GPIO 33 (ADC1_5)  ──────────  System Pressure Sensor

Relay Module (Valve Control):
  GPIO 0      ───────────────  Relay CH1 (Main Valve)
  GPIO 2      ───────────────  Relay CH2 (Zone 1 Valve)
  GPIO 4      ───────────────  Relay CH3 (Zone 2 Valve)
  GPIO 5      ───────────────  Relay CH4 (Zone 3 Valve)
  GPIO 18     ───────────────  Relay CH5 (Zone 4 Valve)
  GPIO 19     ───────────────  Relay CH6 (Zone 5 Valve)

Leak Detection Sensors (Digital):
  GPIO 25     ───────────────  Leak Sensor 1
  GPIO 26     ───────────────  Leak Sensor 2

Temperature Sensors (1-Wire):
  GPIO 23     ───────────────  DS18B20 Data Line (w/ 4.7kΩ pullup)

Status Indicators:
  GPIO 21     ───────────────  LED (System Status)
  GPIO 22     ───────────────  Buzzer (Alerts)

Optional:
  GPIO 15     ───────────────  Manual Override Button (INPUT_PULLUP)
  GPIO 16, 17 ───────────────  I2C (Future: LCD Display)
```

### 9.2 Flow Sensor Wiring (per sensor)

```
YF-S201 Flow Sensor Connections:

  ┌─────────────────┐
  │  Flow Sensor    │
  │   (YF-S201)     │
  │                 │
  │  RED  ──────────┼───────  +5V
  │  BLACK ─────────┼───────  GND
  │  YELLOW ────────┼───────  Signal → ESP32 GPIO (via 1kΩ resistor)
  └─────────────────┘

Note: Add 10kΩ pull-down resistor from signal line to GND for stability
```

### 9.3 Motorized Valve Wiring (per valve)

```
12V Motorized Ball Valve (2-wire type):

  ┌─────────────────┐
  │  Relay Module   │     ┌──────────────┐
  │                 │     │ Valve Motor  │
  │  COM ───────────┼─────┤ Wire 1       │
  │  NO  ───────────┼─────┤ Wire 2       │
  └─────────────────┘     └──────────────┘
          │
  ┌───────┴────────┐
  │  12V Power     │
  │  Supply        │
  └────────────────┘

Control Logic:
• Relay OFF (GPIO HIGH): Valve remains in current position
• Relay ON (GPIO LOW for 5 sec): Motor runs → Valve toggles
  - If open → closes
  - If closed → opens

For 3-wire valve (with position feedback):
  Wire 1: Power (+12V)
  Wire 2: Ground
  Wire 3: Position feedback → ESP32 ADC
```

### 9.4 Complete System Wiring Diagram

```
                    12V 5A POWER SUPPLY
                    │
                    ├──────────────┬────────────────┐
                    │              │                │
                ┌───▼───┐      ┌───▼───┐       ┌───▼───┐
                │ 12V   │      │ 5V    │       │ 3.3V  │
                │ Rail  │      │ Reg   │       │ Reg   │
                └───┬───┘      └───┬───┘       └───┬───┘
                    │              │               │
            ┌───────┴──────┐   ┌───┴────┐      ┌───▼────┐
            ▼              ▼   ▼        ▼      │ ESP32  │
    ┌──────────┐   ┌──────────────┐   │       │ Module │
    │ Valve 1  │   │   Valve 5    │   │       └────┬───┘
    │ Relay 1  │   │   Relay 8    │   │            │
    └────┬─────┘   └──────┬───────┘   │      ┌─────┴──────┐
         │                │           │      │            │
         └────────────────┴───────────┘      │            │
                      ▲                      ▼            ▼
              Control signals          Flow Sensors  Pressure
              from ESP32 GPIO          (GPIO 12-27)  (GPIO 32-33)
```

---

## 10. System States & Logic

### 10.1 System State Machine

```
┌──────────────┐
│ POWER ON     │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ INITIALIZING │ ← Check sensors, load config, connect WiFi
└──────┬───────┘
       │
       ├─── WiFi Failed ──→ [OFFLINE MODE]
       │
       ▼
┌──────────────┐
│ CONNECTING   │ ← Connect to MQTT broker
└──────┬───────┘
       │
       ├─── Connection Failed ──→ [RETRY] → [OFFLINE MODE]
       │
       ▼
┌──────────────┐
│ ONLINE       │ ← Normal operation
└──────┬───────┘
       │
       ├─── Leak Detected ──→ [EMERGENCY SHUTDOWN]
       ├─── Manual Override ──→ [MANUAL MODE]
       ├─── WiFi Lost ──→ [OFFLINE MODE]
       │
       ▼
[Continue monitoring...]


State Descriptions:

OFFLINE MODE:
• Continue sensor monitoring
• Execute local automations
• Store commands in queue
• Retry connection every 60 sec
• Manual override always works

EMERGENCY SHUTDOWN:
• Close all valves immediately
• Sound alarm (buzzer)
• Flash LED rapidly
• Send alert (if online)
• Require manual reset

MANUAL MODE:
• Disable remote commands
• Only physical button works
• Can still read sensors
• Timeout after 30 minutes → AUTO
```

### 10.2 Leak Detection Algorithm

```
LEAK DETECTION LOGIC:

Variables:
• flow_threshold: Minimum flow to consider (0.5 L/min)
• leak_duration: Continuous flow time (10 minutes)
• no_activity_window: Check if no valve operations (30 min)

Pseudocode:

IF (flow_rate > flow_threshold) {
  continuous_flow_timer += 1 second
  
  IF (continuous_flow_timer > leak_duration) {
    IF (no_valve_operations_in_last(no_activity_window)) {
      IF (NOT user_acknowledged_flow) {
        // LEAK DETECTED
        trigger_leak_alert()
        if (auto_shutoff_enabled) {
          close_all_valves()
        }
      }
    }
  }
} ELSE {
  continuous_flow_timer = 0
}

Advanced Detection:
• Compare current flow pattern with historical usage
• Use machine learning for anomaly detection (future)
• Check for flow during unusual hours (2am-5am)
• Detect sudden pressure drops (pipe burst)
```

### 10.3 Valve Control Safety Logic

```
VALVE CONTROL SAFETY:

Before executing any valve command:

1. Verify command source (authenticated user/automation)
2. Check if in EMERGENCY mode → Reject if true
3. Check if in MANUAL mode → Reject remote commands
4. Check pressure limits:
   IF (pressure < 10 PSI) → Alert: Low pressure
   IF (pressure > 100 PSI) → Alert: High pressure, deny open
5. Log command (user, timestamp, zone)
6. Execute command with timeout:
   • Set GPIO
   • Wait max 10 seconds
   • Verify position (if sensor available)
   • Report status
7. Update system state
8. Publish confirmation to cloud

Rate Limiting:
• Max 1 command per valve per 10 seconds
• Max 10 commands per user per minute
• Deny if rate exceeded
```

---

## 11. Next Steps

**✅ Completed**:
1. Product Overview & Features
2. Hardware Components Specification
3. System Architecture

**⬜ To Create**:
1. API Documentation (detailed endpoint specs)
2. Firmware Development Guide (ESP32 code structure)
3. Mobile App Design Specifications
4. Database Schema Design
5. PCB Layout Design (if going custom board)
6. Installation Manual
7. Testing & QA Plan

**Recommended Next**: **API Documentation** - This will define the exact contract between mobile app and backend server.

---

*Document Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System*
