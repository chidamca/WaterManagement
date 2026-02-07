# Smart Home Water Management System
## ESP32 Firmware Development Guide

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure](#3-project-structure)
4. [Required Libraries](#4-required-libraries)
5. [Hardware Abstraction Layer](#5-hardware-abstraction-layer)
6. [Core Modules](#6-core-modules)
7. [Communication Layer](#7-communication-layer)
8. [Application Logic](#8-application-logic)
9. [Complete Code Examples](#9-complete-code-examples)
10. [Testing & Debugging](#10-testing--debugging)
11. [OTA Updates](#11-ota-updates)
12. [Best Practices](#12-best-practices)

---

## 1. Introduction

### 1.1 Overview
This guide provides everything you need to develop firmware for the ESP32-based water management controller.

**Firmware Features**:
- Multi-threaded using FreeRTOS
- WiFi connectivity with auto-reconnect
- MQTT communication with cloud
- Real-time sensor monitoring
- Valve control with safety checks
- Local automation logic
- OTA firmware updates
- Persistent configuration storage

**Development Language**: C++ (Arduino framework)

**Target Platform**: ESP32-WROOM-32

---

## 2. Development Environment Setup

### 2.1 Option 1: Arduino IDE

**Installation Steps**:

1. **Install Arduino IDE**
   - Download from: https://www.arduino.cc/en/software
   - Install version 2.0 or higher

2. **Add ESP32 Board Support**
   - Open Arduino IDE
   - Go to: File → Preferences
   - Add to "Additional Board Manager URLs":
     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```
   - Go to: Tools → Board → Boards Manager
   - Search "ESP32" and install "esp32 by Espressif Systems"

3. **Select Board**
   - Tools → Board → ESP32 Arduino → ESP32 Dev Module

4. **Configure Board Settings**
   ```
   Board: "ESP32 Dev Module"
   Upload Speed: "921600"
   CPU Frequency: "240MHz (WiFi/BT)"
   Flash Frequency: "80MHz"
   Flash Mode: "QIO"
   Flash Size: "4MB (32Mb)"
   Partition Scheme: "Default 4MB with spiffs"
   Core Debug Level: "None"
   ```

### 2.2 Option 2: PlatformIO (Recommended for Advanced Users)

**Installation Steps**:

1. **Install VS Code**
   - Download from: https://code.visualstudio.com/

2. **Install PlatformIO Extension**
   - Open VS Code
   - Go to Extensions (Ctrl+Shift+X)
   - Search "PlatformIO IDE"
   - Install

3. **Create New Project**
   - PlatformIO → New Project
   - Board: "Espressif ESP32 Dev Module"
   - Framework: "Arduino"

4. **platformio.ini Configuration**:
   ```ini
   [env:esp32dev]
   platform = espressif32
   board = esp32dev
   framework = arduino
   monitor_speed = 115200
   upload_speed = 921600
   lib_deps = 
       knolleary/PubSubClient@^2.8
       bblanchon/ArduinoJson@^6.21.3
       me-no-dev/AsyncTCP@^1.1.1
       me-no-dev/ESPAsyncWebServer@^1.2.3
   build_flags = 
       -DCORE_DEBUG_LEVEL=0
       -DBOARD_HAS_PSRAM
   ```

### 2.3 Required Tools

**Serial Monitor**: 
- Arduino IDE Serial Monitor
- PlatformIO Serial Monitor
- PuTTY (Windows) or screen (Linux/Mac)

**USB Driver**:
- CP2102 or CH340 driver (depends on your dev board)
- Download from chip manufacturer's website

---

## 3. Project Structure

### 3.1 Directory Structure

```
WaterControl_Firmware/
├── src/
│   ├── main.cpp                    # Main entry point
│   ├── config.h                    # Configuration constants
│   ├── credentials.h               # WiFi/MQTT credentials (gitignored)
│   │
│   ├── hal/                        # Hardware Abstraction Layer
│   │   ├── gpio_config.h
│   │   ├── flow_sensor.h
│   │   ├── flow_sensor.cpp
│   │   ├── pressure_sensor.h
│   │   ├── pressure_sensor.cpp
│   │   ├── valve_controller.h
│   │   ├── valve_controller.cpp
│   │   ├── leak_detector.h
│   │   └── leak_detector.cpp
│   │
│   ├── communication/              # Communication Layer
│   │   ├── wifi_manager.h
│   │   ├── wifi_manager.cpp
│   │   ├── mqtt_client.h
│   │   ├── mqtt_client.cpp
│   │   ├── web_server.h
│   │   └── web_server.cpp
│   │
│   ├── core/                       # Core Logic
│   │   ├── zone_manager.h
│   │   ├── zone_manager.cpp
│   │   ├── telemetry.h
│   │   ├── telemetry.cpp
│   │   ├── automation.h
│   │   └── automation.cpp
│   │
│   └── utils/                      # Utilities
│       ├── logger.h
│       ├── logger.cpp
│       ├── storage.h
│       └── storage.cpp
│
├── data/                           # SPIFFS data (web interface)
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── platformio.ini                  # PlatformIO config
└── README.md
```

---

## 4. Required Libraries

### 4.1 Core Libraries (Built-in)

```cpp
#include <WiFi.h>              // WiFi connectivity
#include <WiFiClient.h>        // WiFi client
#include <WebServer.h>         // HTTP web server
#include <ESPmDNS.h>           // mDNS for local discovery
#include <Update.h>            // OTA updates
#include <SPIFFS.h>            // File system
#include <Preferences.h>       // Non-volatile storage
#include <esp_task_wdt.h>      // Watchdog timer
```

### 4.2 External Libraries (Install via Library Manager)

**MQTT Communication**:
```cpp
#include <PubSubClient.h>      // MQTT client
// Install: "PubSubClient" by Nick O'Leary
```

**JSON Parsing**:
```cpp
#include <ArduinoJson.h>       // JSON serialization
// Install: "ArduinoJson" by Benoit Blanchon (v6.x)
```

**Async Web Server** (Optional, for better performance):
```cpp
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>
// Install: "ESP Async WebServer" and "AsyncTCP"
```

**Time & NTP**:
```cpp
#include <time.h>              // Built-in time functions
// No installation needed
```

### 4.3 Library Installation

**Arduino IDE**:
- Tools → Manage Libraries
- Search and install each library

**PlatformIO**:
- Add to `platformio.ini` under `lib_deps`
- Or use: PlatformIO → Libraries → Search

---

## 5. Hardware Abstraction Layer

### 5.1 GPIO Configuration (gpio_config.h)

```cpp
#ifndef GPIO_CONFIG_H
#define GPIO_CONFIG_H

// Flow Sensors (Pulse Inputs)
#define FLOW_SENSOR_MAIN    12
#define FLOW_SENSOR_ZONE1   13
#define FLOW_SENSOR_ZONE2   14
#define FLOW_SENSOR_ZONE3   27
#define FLOW_SENSOR_ZONE4   26

// Pressure Sensors (Analog Inputs)
#define PRESSURE_SENSOR_MAIN    32  // ADC1_CH4
#define PRESSURE_SENSOR_SYSTEM  33  // ADC1_CH5

// Valve Control (via Relay)
#define RELAY_VALVE_MAIN    0
#define RELAY_VALVE_ZONE1   2
#define RELAY_VALVE_ZONE2   4
#define RELAY_VALVE_ZONE3   5
#define RELAY_VALVE_ZONE4   18

// Leak Detection Sensors
#define LEAK_SENSOR_1       25
#define LEAK_SENSOR_2       26

// Temperature Sensors (1-Wire)
#define TEMP_SENSOR_PIN     23

// Status Indicators
#define LED_STATUS          21
#define BUZZER_PIN          22

// Manual Override Button
#define BUTTON_OVERRIDE     15

// Total number of zones
#define NUM_ZONES           5

#endif
```

### 5.2 Flow Sensor Class (flow_sensor.h)

```cpp
#ifndef FLOW_SENSOR_H
#define FLOW_SENSOR_H

#include <Arduino.h>

class FlowSensor {
private:
    uint8_t pin;
    volatile unsigned long pulseCount;
    unsigned long lastTime;
    float flowRate;          // L/min
    float totalVolume;       // Liters
    
    const float CALIBRATION_FACTOR = 4.5; // pulses per L/min
    
    static void IRAM_ATTR pulseISR();
    static FlowSensor* instances[5];
    static uint8_t instanceCount;
    
public:
    FlowSensor(uint8_t sensorPin);
    
    void begin();
    void update();
    float getFlowRate();
    float getTotalVolume();
    void resetVolume();
    
    unsigned long getPulseCount() { return pulseCount; }
};

#endif
```

### 5.3 Flow Sensor Implementation (flow_sensor.cpp)

```cpp
#include "flow_sensor.h"

// Static members
FlowSensor* FlowSensor::instances[5] = {nullptr};
uint8_t FlowSensor::instanceCount = 0;

FlowSensor::FlowSensor(uint8_t sensorPin) 
    : pin(sensorPin), pulseCount(0), lastTime(0), 
      flowRate(0.0), totalVolume(0.0) {
    
    // Store instance for ISR access
    if (instanceCount < 5) {
        instances[instanceCount++] = this;
    }
}

void FlowSensor::begin() {
    pinMode(pin, INPUT_PULLUP);
    
    // Attach interrupt based on pin number
    switch(pin) {
        case 12: attachInterrupt(digitalPinToInterrupt(pin), []() { 
            if(instances[0]) instances[0]->pulseCount++; 
        }, FALLING); break;
        case 13: attachInterrupt(digitalPinToInterrupt(pin), []() { 
            if(instances[1]) instances[1]->pulseCount++; 
        }, FALLING); break;
        case 14: attachInterrupt(digitalPinToInterrupt(pin), []() { 
            if(instances[2]) instances[2]->pulseCount++; 
        }, FALLING); break;
        case 27: attachInterrupt(digitalPinToInterrupt(pin), []() { 
            if(instances[3]) instances[3]->pulseCount++; 
        }, FALLING); break;
        case 26: attachInterrupt(digitalPinToInterrupt(pin), []() { 
            if(instances[4]) instances[4]->pulseCount++; 
        }, FALLING); break;
    }
    
    lastTime = millis();
}

void FlowSensor::update() {
    unsigned long currentTime = millis();
    unsigned long elapsed = currentTime - lastTime;
    
    // Update every 1 second
    if (elapsed >= 1000) {
        // Disable interrupts during calculation
        noInterrupts();
        unsigned long pulses = pulseCount;
        pulseCount = 0;
        interrupts();
        
        // Calculate flow rate: L/min = pulses / CALIBRATION_FACTOR
        flowRate = (float)pulses / CALIBRATION_FACTOR;
        
        // Add to total volume (convert to liters)
        totalVolume += (flowRate * elapsed) / 60000.0;
        
        lastTime = currentTime;
    }
}

float FlowSensor::getFlowRate() {
    return flowRate;
}

float FlowSensor::getTotalVolume() {
    return totalVolume;
}

void FlowSensor::resetVolume() {
    totalVolume = 0.0;
}
```

### 5.4 Pressure Sensor Class (pressure_sensor.h)

```cpp
#ifndef PRESSURE_SENSOR_H
#define PRESSURE_SENSOR_H

#include <Arduino.h>

class PressureSensor {
private:
    uint8_t pin;
    float pressure;          // PSI
    
    // Sensor specifications: 0-1.2 MPa (0-174 PSI)
    // Output: 0.5V - 4.5V
    const float V_MIN = 0.5;
    const float V_MAX = 4.5;
    const float P_MIN = 0.0;   // PSI
    const float P_MAX = 174.0; // PSI
    const float V_REF = 3.3;   // ESP32 ADC reference voltage
    const int ADC_MAX = 4095;  // 12-bit ADC
    
public:
    PressureSensor(uint8_t analogPin);
    
    void begin();
    void update();
    float getPressure();
};

#endif
```

### 5.5 Pressure Sensor Implementation (pressure_sensor.cpp)

```cpp
#include "pressure_sensor.h"

PressureSensor::PressureSensor(uint8_t analogPin) 
    : pin(analogPin), pressure(0.0) {}

void PressureSensor::begin() {
    pinMode(pin, INPUT);
    analogReadResolution(12);  // 12-bit resolution (0-4095)
    analogSetAttenuation(ADC_11db);  // 0-3.3V range
}

void PressureSensor::update() {
    // Read ADC value
    int rawValue = analogRead(pin);
    
    // Convert to voltage
    float voltage = (rawValue / (float)ADC_MAX) * V_REF;
    
    // Convert voltage to pressure (linear interpolation)
    if (voltage < V_MIN) {
        pressure = P_MIN;
    } else if (voltage > V_MAX) {
        pressure = P_MAX;
    } else {
        pressure = ((voltage - V_MIN) / (V_MAX - V_MIN)) * (P_MAX - P_MIN) + P_MIN;
    }
}

float PressureSensor::getPressure() {
    return pressure;
}
```

### 5.6 Valve Controller Class (valve_controller.h)

```cpp
#ifndef VALVE_CONTROLLER_H
#define VALVE_CONTROLLER_H

#include <Arduino.h>

enum ValveState {
    VALVE_OPEN,
    VALVE_CLOSED,
    VALVE_OPENING,
    VALVE_CLOSING,
    VALVE_ERROR
};

class ValveController {
private:
    uint8_t relayPin;
    ValveState state;
    bool isMotorized;
    unsigned long operationStartTime;
    const unsigned long OPERATION_TIMEOUT = 10000; // 10 seconds
    
public:
    ValveController(uint8_t pin, bool motorized = true);
    
    void begin();
    bool open();
    bool close();
    void toggle();
    void update();
    
    ValveState getState() { return state; }
    const char* getStateString();
    bool isOperating();
};

#endif
```

### 5.7 Valve Controller Implementation (valve_controller.cpp)

```cpp
#include "valve_controller.h"

ValveController::ValveController(uint8_t pin, bool motorized)
    : relayPin(pin), state(VALVE_CLOSED), 
      isMotorized(motorized), operationStartTime(0) {}

void ValveController::begin() {
    pinMode(relayPin, OUTPUT);
    digitalWrite(relayPin, HIGH);  // Relay off (valve closed)
    state = VALVE_CLOSED;
}

bool ValveController::open() {
    if (state == VALVE_OPEN || state == VALVE_OPENING) {
        return false;  // Already open or opening
    }
    
    digitalWrite(relayPin, LOW);  // Activate relay
    state = VALVE_OPENING;
    operationStartTime = millis();
    
    return true;
}

bool ValveController::close() {
    if (state == VALVE_CLOSED || state == VALVE_CLOSING) {
        return false;  // Already closed or closing
    }
    
    digitalWrite(relayPin, LOW);  // Activate relay
    state = VALVE_CLOSING;
    operationStartTime = millis();
    
    return true;
}

void ValveController::toggle() {
    if (state == VALVE_OPEN) {
        close();
    } else if (state == VALVE_CLOSED) {
        open();
    }
}

void ValveController::update() {
    if (state == VALVE_OPENING || state == VALVE_CLOSING) {
        unsigned long elapsed = millis() - operationStartTime;
        
        if (isMotorized && elapsed >= 5000) {
            // Motorized valve takes ~5 seconds
            digitalWrite(relayPin, HIGH);  // Deactivate relay
            state = (state == VALVE_OPENING) ? VALVE_OPEN : VALVE_CLOSED;
        } else if (!isMotorized && elapsed >= 100) {
            // Solenoid valve is instant
            state = (state == VALVE_OPENING) ? VALVE_OPEN : VALVE_CLOSED;
        }
        
        // Timeout check
        if (elapsed >= OPERATION_TIMEOUT) {
            digitalWrite(relayPin, HIGH);
            state = VALVE_ERROR;
            Serial.println("ERROR: Valve operation timeout");
        }
    }
}

const char* ValveController::getStateString() {
    switch(state) {
        case VALVE_OPEN: return "open";
        case VALVE_CLOSED: return "closed";
        case VALVE_OPENING: return "opening";
        case VALVE_CLOSING: return "closing";
        case VALVE_ERROR: return "error";
        default: return "unknown";
    }
}

bool ValveController::isOperating() {
    return (state == VALVE_OPENING || state == VALVE_CLOSING);
}
```

---

## 6. Core Modules

### 6.1 Zone Manager (zone_manager.h)

```cpp
#ifndef ZONE_MANAGER_H
#define ZONE_MANAGER_H

#include <Arduino.h>
#include "hal/flow_sensor.h"
#include "hal/pressure_sensor.h"
#include "hal/valve_controller.h"

struct Zone {
    String id;
    String name;
    FlowSensor* flowSensor;
    PressureSensor* pressureSensor;
    ValveController* valve;
    bool enabled;
};

class ZoneManager {
private:
    Zone zones[NUM_ZONES];
    int zoneCount;
    
public:
    ZoneManager();
    
    void begin();
    void update();
    
    bool addZone(String id, String name, uint8_t flowPin, 
                 uint8_t pressurePin, uint8_t valvePin);
    
    Zone* getZone(String id);
    Zone* getZoneByIndex(int index);
    int getZoneCount() { return zoneCount; }
    
    bool openValve(String zoneId);
    bool closeValve(String zoneId);
    void closeAllValves();
    
    String getTelemetryJSON();
};

#endif
```

### 6.2 Zone Manager Implementation (zone_manager.cpp)

```cpp
#include "zone_manager.h"
#include <ArduinoJson.h>

ZoneManager::ZoneManager() : zoneCount(0) {}

void ZoneManager::begin() {
    // Initialize all zones
    for (int i = 0; i < zoneCount; i++) {
        if (zones[i].flowSensor) {
            zones[i].flowSensor->begin();
        }
        if (zones[i].pressureSensor) {
            zones[i].pressureSensor->begin();
        }
        if (zones[i].valve) {
            zones[i].valve->begin();
        }
    }
}

void ZoneManager::update() {
    for (int i = 0; i < zoneCount; i++) {
        if (zones[i].enabled) {
            if (zones[i].flowSensor) {
                zones[i].flowSensor->update();
            }
            if (zones[i].pressureSensor) {
                zones[i].pressureSensor->update();
            }
            if (zones[i].valve) {
                zones[i].valve->update();
            }
        }
    }
}

bool ZoneManager::addZone(String id, String name, uint8_t flowPin, 
                          uint8_t pressurePin, uint8_t valvePin) {
    if (zoneCount >= NUM_ZONES) {
        return false;
    }
    
    zones[zoneCount].id = id;
    zones[zoneCount].name = name;
    zones[zoneCount].flowSensor = new FlowSensor(flowPin);
    zones[zoneCount].pressureSensor = (pressurePin > 0) ? 
        new PressureSensor(pressurePin) : nullptr;
    zones[zoneCount].valve = new ValveController(valvePin);
    zones[zoneCount].enabled = true;
    
    zoneCount++;
    return true;
}

Zone* ZoneManager::getZone(String id) {
    for (int i = 0; i < zoneCount; i++) {
        if (zones[i].id == id) {
            return &zones[i];
        }
    }
    return nullptr;
}

Zone* ZoneManager::getZoneByIndex(int index) {
    if (index >= 0 && index < zoneCount) {
        return &zones[index];
    }
    return nullptr;
}

bool ZoneManager::openValve(String zoneId) {
    Zone* zone = getZone(zoneId);
    if (zone && zone->valve) {
        return zone->valve->open();
    }
    return false;
}

bool ZoneManager::closeValve(String zoneId) {
    Zone* zone = getZone(zoneId);
    if (zone && zone->valve) {
        return zone->valve->close();
    }
    return false;
}

void ZoneManager::closeAllValves() {
    for (int i = 0; i < zoneCount; i++) {
        if (zones[i].valve) {
            zones[i].valve->close();
        }
    }
}

String ZoneManager::getTelemetryJSON() {
    DynamicJsonDocument doc(2048);
    JsonArray zonesArray = doc.createNestedArray("zones");
    
    for (int i = 0; i < zoneCount; i++) {
        JsonObject zoneObj = zonesArray.createNestedObject();
        zoneObj["id"] = zones[i].id;
        zoneObj["name"] = zones[i].name;
        
        if (zones[i].flowSensor) {
            zoneObj["flow_rate"] = zones[i].flowSensor->getFlowRate();
            zoneObj["total_volume"] = zones[i].flowSensor->getTotalVolume();
        }
        
        if (zones[i].pressureSensor) {
            zoneObj["pressure"] = zones[i].pressureSensor->getPressure();
        }
        
        if (zones[i].valve) {
            zoneObj["valve_state"] = zones[i].valve->getStateString();
        }
    }
    
    doc["timestamp"] = millis();
    
    String output;
    serializeJson(doc, output);
    return output;
}
```

---

## 7. Communication Layer

### 7.1 WiFi Manager (wifi_manager.h)

```cpp
#ifndef WIFI_MANAGER_H
#define WIFI_MANAGER_H

#include <WiFi.h>

class WiFiManager {
private:
    String ssid;
    String password;
    bool connected;
    unsigned long lastReconnectAttempt;
    const unsigned long RECONNECT_INTERVAL = 30000; // 30 seconds
    
public:
    WiFiManager(const char* wifiSSID, const char* wifiPassword);
    
    void begin();
    void update();
    bool isConnected();
    String getIPAddress();
    int getRSSI();
};

#endif
```

### 7.2 WiFi Manager Implementation (wifi_manager.cpp)

```cpp
#include "wifi_manager.h"

WiFiManager::WiFiManager(const char* wifiSSID, const char* wifiPassword)
    : ssid(wifiSSID), password(wifiPassword), 
      connected(false), lastReconnectAttempt(0) {}

void WiFiManager::begin() {
    WiFi.mode(WIFI_STA);
    WiFi.begin(ssid.c_str(), password.c_str());
    
    Serial.print("Connecting to WiFi");
    int attempts = 0;
    while (WiFi.status() != WL_CONNECTED && attempts < 20) {
        delay(500);
        Serial.print(".");
        attempts++;
    }
    
    if (WiFi.status() == WL_CONNECTED) {
        connected = true;
        Serial.println("\nWiFi connected!");
        Serial.print("IP Address: ");
        Serial.println(WiFi.localIP());
    } else {
        Serial.println("\nWiFi connection failed!");
        connected = false;
    }
}

void WiFiManager::update() {
    if (WiFi.status() != WL_CONNECTED) {
        connected = false;
        
        // Try to reconnect every 30 seconds
        if (millis() - lastReconnectAttempt >= RECONNECT_INTERVAL) {
            Serial.println("Attempting to reconnect to WiFi...");
            WiFi.disconnect();
            WiFi.begin(ssid.c_str(), password.c_str());
            lastReconnectAttempt = millis();
        }
    } else {
        if (!connected) {
            Serial.println("WiFi reconnected!");
            Serial.print("IP Address: ");
            Serial.println(WiFi.localIP());
        }
        connected = true;
    }
}

bool WiFiManager::isConnected() {
    return connected;
}

String WiFiManager::getIPAddress() {
    return WiFi.localIP().toString();
}

int WiFiManager::getRSSI() {
    return WiFi.RSSI();
}
```

### 7.3 MQTT Client (mqtt_client.h)

```cpp
#ifndef MQTT_CLIENT_H
#define MQTT_CLIENT_H

#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>

typedef void (*MQTTCallback)(String topic, String payload);

class MQTTClientManager {
private:
    WiFiClient wifiClient;
    PubSubClient mqttClient;
    
    String broker;
    int port;
    String deviceId;
    String homeId;
    String username;
    String password;
    
    MQTTCallback messageCallback;
    
    unsigned long lastReconnectAttempt;
    const unsigned long RECONNECT_INTERVAL = 5000;
    
    void reconnect();
    static void staticCallback(char* topic, byte* payload, unsigned int length);
    static MQTTClientManager* instance;
    
public:
    MQTTClientManager(const char* mqttBroker, int mqttPort, 
                      const char* deviceID, const char* homeID);
    
    void begin(const char* user, const char* pass);
    void setCallback(MQTTCallback callback);
    void update();
    
    bool publish(String topic, String payload);
    bool subscribe(String topic);
    
    bool isConnected();
};

#endif
```

### 7.4 MQTT Client Implementation (mqtt_client.cpp)

```cpp
#include "mqtt_client.h"

MQTTClientManager* MQTTClientManager::instance = nullptr;

MQTTClientManager::MQTTClientManager(const char* mqttBroker, int mqttPort,
                                     const char* deviceID, const char* homeID)
    : mqttClient(wifiClient), broker(mqttBroker), port(mqttPort),
      deviceId(deviceID), homeId(homeID), lastReconnectAttempt(0) {
    instance = this;
}

void MQTTClientManager::begin(const char* user, const char* pass) {
    username = user;
    password = pass;
    
    mqttClient.setServer(broker.c_str(), port);
    mqttClient.setCallback(staticCallback);
    mqttClient.setBufferSize(2048);
    
    reconnect();
}

void MQTTClientManager::setCallback(MQTTCallback callback) {
    messageCallback = callback;
}

void MQTTClientManager::reconnect() {
    if (!mqttClient.connected()) {
        Serial.print("Connecting to MQTT broker...");
        
        String clientId = "device_" + deviceId;
        
        if (mqttClient.connect(clientId.c_str(), 
                              username.c_str(), 
                              password.c_str())) {
            Serial.println("connected!");
            
            // Subscribe to command topics
            String commandTopic = "home/" + homeId + "/devices/" + 
                                 deviceId + "/commands";
            subscribe(commandTopic);
            
            // Publish online status
            String statusTopic = "home/" + homeId + "/devices/" + 
                                deviceId + "/status";
            publish(statusTopic, "{\"status\":\"online\"}");
            
        } else {
            Serial.print("failed, rc=");
            Serial.println(mqttClient.state());
        }
    }
}

void MQTTClientManager::update() {
    if (!mqttClient.connected()) {
        unsigned long now = millis();
        if (now - lastReconnectAttempt > RECONNECT_INTERVAL) {
            lastReconnectAttempt = now;
            reconnect();
        }
    } else {
        mqttClient.loop();
    }
}

bool MQTTClientManager::publish(String topic, String payload) {
    if (mqttClient.connected()) {
        return mqttClient.publish(topic.c_str(), payload.c_str());
    }
    return false;
}

bool MQTTClientManager::subscribe(String topic) {
    if (mqttClient.connected()) {
        return mqttClient.subscribe(topic.c_str());
    }
    return false;
}

bool MQTTClientManager::isConnected() {
    return mqttClient.connected();
}

void MQTTClientManager::staticCallback(char* topic, byte* payload, 
                                       unsigned int length) {
    if (instance && instance->messageCallback) {
        String topicStr = String(topic);
        String payloadStr = "";
        for (unsigned int i = 0; i < length; i++) {
            payloadStr += (char)payload[i];
        }
        instance->messageCallback(topicStr, payloadStr);
    }
}
```

---

## 8. Application Logic

### 8.1 Leak Detection (leak_detector.h)

```cpp
#ifndef LEAK_DETECTOR_H
#define LEAK_DETECTOR_H

#include <Arduino.h>

class LeakDetector {
private:
    float flowThreshold;        // L/min
    unsigned long duration;     // milliseconds
    unsigned long flowStartTime;
    bool flowDetected;
    bool leakDetected;
    
public:
    LeakDetector(float threshold = 15.0, unsigned long durationMs = 600000);
    
    void update(float currentFlow);
    bool isLeakDetected() { return leakDetected; }
    void reset();
    unsigned long getFlowDuration();
};

#endif
```

### 8.2 Leak Detection Implementation (leak_detector.cpp)

```cpp
#include "leak_detector.h"

LeakDetector::LeakDetector(float threshold, unsigned long durationMs)
    : flowThreshold(threshold), duration(durationMs),
      flowStartTime(0), flowDetected(false), leakDetected(false) {}

void LeakDetector::update(float currentFlow) {
    if (currentFlow > flowThreshold) {
        if (!flowDetected) {
            // Flow just started
            flowDetected = true;
            flowStartTime = millis();
        } else {
            // Check if flow has been continuous for duration
            if (millis() - flowStartTime >= duration) {
                if (!leakDetected) {
                    leakDetected = true;
                    Serial.println("LEAK DETECTED!");
                }
            }
        }
    } else {
        // No flow or below threshold
        flowDetected = false;
        flowStartTime = 0;
    }
}

void LeakDetector::reset() {
    leakDetected = false;
    flowDetected = false;
    flowStartTime = 0;
}

unsigned long LeakDetector::getFlowDuration() {
    if (flowDetected) {
        return millis() - flowStartTime;
    }
    return 0;
}
```

---

## 9. Complete Code Examples

### 9.1 Configuration File (config.h)

```cpp
#ifndef CONFIG_H
#define CONFIG_H

// Device Information
#define DEVICE_ID           "device_abc123"
#define HOME_ID             "home_xyz789"
#define FIRMWARE_VERSION    "1.0.0"

// WiFi Configuration (use credentials.h for actual values)
// #define WIFI_SSID        "YourSSID"
// #define WIFI_PASSWORD    "YourPassword"

// MQTT Configuration
#define MQTT_BROKER         "mqtt.watercontrol.com"
#define MQTT_PORT           8883
#define MQTT_USERNAME       DEVICE_ID
#define MQTT_PASSWORD       "device_secret_key"

// Sensor Update Intervals
#define SENSOR_UPDATE_INTERVAL      1000    // 1 second
#define TELEMETRY_PUBLISH_INTERVAL  5000    // 5 seconds
#define ANALYTICS_UPDATE_INTERVAL   60000   // 1 minute

// Leak Detection Parameters
#define LEAK_THRESHOLD      15.0    // L/min
#define LEAK_DURATION       600000  // 10 minutes in ms

// Safety Parameters
#define MAX_PRESSURE        100.0   // PSI
#define MIN_PRESSURE        10.0    // PSI

// Watchdog Timeout
#define WDT_TIMEOUT         30      // seconds

#endif
```

### 9.2 Credentials File (credentials.h) - GITIGNORE THIS!

```cpp
#ifndef CREDENTIALS_H
#define CREDENTIALS_H

// WiFi Credentials
#define WIFI_SSID       "YourWiFiSSID"
#define WIFI_PASSWORD   "YourWiFiPassword"

// MQTT Device Secret
#define DEVICE_SECRET   "your_device_secret_from_pairing"

#endif
```

### 9.3 Main Application (main.cpp)

```cpp
#include <Arduino.h>
#include <ArduinoJson.h>
#include "config.h"
#include "credentials.h"
#include "hal/gpio_config.h"
#include "core/zone_manager.h"
#include "communication/wifi_manager.h"
#include "communication/mqtt_client.h"
#include "hal/leak_detector.h"

// Global objects
ZoneManager zoneManager;
WiFiManager wifiManager(WIFI_SSID, WIFI_PASSWORD);
MQTTClientManager mqttClient(MQTT_BROKER, MQTT_PORT, DEVICE_ID, HOME_ID);
LeakDetector leakDetector(LEAK_THRESHOLD, LEAK_DURATION);

// Timing variables
unsigned long lastSensorUpdate = 0;
unsigned long lastTelemetryPublish = 0;
unsigned long lastAnalyticsUpdate = 0;

// Function declarations
void setupZones();
void handleMQTTMessage(String topic, String payload);
void publishTelemetry();
void checkLeaks();
void handleLeakDetected();

void setup() {
    Serial.begin(115200);
    Serial.println("\n\n=================================");
    Serial.println("Water Control System v" FIRMWARE_VERSION);
    Serial.println("=================================\n");
    
    // Initialize WiFi
    wifiManager.begin();
    
    // Initialize MQTT
    mqttClient.begin(MQTT_USERNAME, DEVICE_SECRET);
    mqttClient.setCallback(handleMQTTMessage);
    
    // Setup zones
    setupZones();
    zoneManager.begin();
    
    // Initialize watchdog
    esp_task_wdt_init(WDT_TIMEOUT, true);
    esp_task_wdt_add(NULL);
    
    // Status LED
    pinMode(LED_STATUS, OUTPUT);
    digitalWrite(LED_STATUS, HIGH);
    
    Serial.println("System initialized successfully!");
}

void loop() {
    unsigned long currentMillis = millis();
    
    // Reset watchdog
    esp_task_wdt_reset();
    
    // Update WiFi connection
    wifiManager.update();
    
    // Update MQTT connection
    mqttClient.update();
    
    // Update sensors (every 1 second)
    if (currentMillis - lastSensorUpdate >= SENSOR_UPDATE_INTERVAL) {
        zoneManager.update();
        checkLeaks();
        lastSensorUpdate = currentMillis;
    }
    
    // Publish telemetry (every 5 seconds)
    if (currentMillis - lastTelemetryPublish >= TELEMETRY_PUBLISH_INTERVAL) {
        if (mqttClient.isConnected()) {
            publishTelemetry();
        }
        lastTelemetryPublish = currentMillis;
    }
    
    // Update analytics (every 1 minute)
    if (currentMillis - lastAnalyticsUpdate >= ANALYTICS_UPDATE_INTERVAL) {
        // Perform analytics calculations
        lastAnalyticsUpdate = currentMillis;
    }
    
    // Small delay to prevent WDT issues
    delay(10);
}

void setupZones() {
    // Add zones with their sensor and valve pins
    zoneManager.addZone("main", "Main Line", 
                        FLOW_SENSOR_MAIN, PRESSURE_SENSOR_MAIN, 
                        RELAY_VALVE_MAIN);
    
    zoneManager.addZone("kitchen", "Kitchen", 
                        FLOW_SENSOR_ZONE1, 0, 
                        RELAY_VALVE_ZONE1);
    
    zoneManager.addZone("bathroom", "Bathroom", 
                        FLOW_SENSOR_ZONE2, 0, 
                        RELAY_VALVE_ZONE2);
    
    zoneManager.addZone("garden", "Garden", 
                        FLOW_SENSOR_ZONE3, 0, 
                        RELAY_VALVE_ZONE3);
    
    zoneManager.addZone("utility", "Utility Room", 
                        FLOW_SENSOR_ZONE4, 0, 
                        RELAY_VALVE_ZONE4);
}

void handleMQTTMessage(String topic, String payload) {
    Serial.println("MQTT Message received:");
    Serial.println("Topic: " + topic);
    Serial.println("Payload: " + payload);
    
    // Parse JSON payload
    DynamicJsonDocument doc(512);
    DeserializationError error = deserializeJson(doc, payload);
    
    if (error) {
        Serial.println("JSON parsing failed!");
        return;
    }
    
    // Handle valve control commands
    if (doc.containsKey("command")) {
        String command = doc["command"].as<String>();
        String zoneId = doc["zone_id"].as<String>();
        
        if (command == "valve_control") {
            String action = doc["action"].as<String>();
            
            if (action == "open") {
                if (zoneManager.openValve(zoneId)) {
                    Serial.println("Opening valve: " + zoneId);
                    
                    // Publish confirmation
                    String topic = "home/" + String(HOME_ID) + 
                                  "/zones/" + zoneId + "/valve";
                    mqttClient.publish(topic, "{\"state\":\"opening\"}");
                }
            } else if (action == "close") {
                if (zoneManager.closeValve(zoneId)) {
                    Serial.println("Closing valve: " + zoneId);
                    
                    String topic = "home/" + String(HOME_ID) + 
                                  "/zones/" + zoneId + "/valve";
                    mqttClient.publish(topic, "{\"state\":\"closing\"}");
                }
            }
        } else if (command == "emergency_shutoff") {
            Serial.println("EMERGENCY SHUTOFF!");
            zoneManager.closeAllValves();
            
            String topic = "home/" + String(HOME_ID) + "/alerts/emergency";
            mqttClient.publish(topic, "{\"status\":\"all_valves_closed\"}");
        }
    }
}

void publishTelemetry() {
    // Get telemetry JSON from zone manager
    String telemetryJSON = zoneManager.getTelemetryJSON();
    
    // Publish to MQTT
    String topic = "home/" + String(HOME_ID) + "/devices/" + 
                  String(DEVICE_ID) + "/telemetry";
    
    if (mqttClient.publish(topic, telemetryJSON)) {
        Serial.println("Telemetry published");
    }
}

void checkLeaks() {
    // Get main line flow rate
    Zone* mainZone = zoneManager.getZone("main");
    if (mainZone && mainZone->flowSensor) {
        float flowRate = mainZone->flowSensor->getFlowRate();
        leakDetector.update(flowRate);
        
        if (leakDetector.isLeakDetected()) {
            handleLeakDetected();
        }
    }
}

void handleLeakDetected() {
    Serial.println("⚠️  LEAK DETECTED - Taking action!");
    
    // Close all valves
    zoneManager.closeAllValves();
    
    // Sound alarm
    pinMode(BUZZER_PIN, OUTPUT);
    digitalWrite(BUZZER_PIN, HIGH);
    delay(1000);
    digitalWrite(BUZZER_PIN, LOW);
    
    // Publish alert
    DynamicJsonDocument doc(256);
    doc["alert_type"] = "leak_detected";
    doc["severity"] = "critical";
    doc["timestamp"] = millis();
    doc["action_taken"] = "all_valves_closed";
    
    String payload;
    serializeJson(doc, payload);
    
    String topic = "home/" + String(HOME_ID) + "/alerts/leak";
    mqttClient.publish(topic, payload);
    
    // Reset leak detector (requires manual intervention to restart)
    // leakDetector.reset();
}
```

---

## 10. Testing & Debugging

### 10.1 Serial Debugging

```cpp
// Enable debug output
#define DEBUG_MODE

#ifdef DEBUG_MODE
  #define DEBUG_PRINT(x) Serial.print(x)
  #define DEBUG_PRINTLN(x) Serial.println(x)
#else
  #define DEBUG_PRINT(x)
  #define DEBUG_PRINTLN(x)
#endif

// Usage
DEBUG_PRINTLN("Flow rate: " + String(flowRate));
```

### 10.2 Test Functions

```cpp
void testFlowSensor() {
    Serial.println("\n=== Flow Sensor Test ===");
    Zone* zone = zoneManager.getZone("main");
    if (zone && zone->flowSensor) {
        for (int i = 0; i < 10; i++) {
            zone->flowSensor->update();
            Serial.print("Flow: ");
            Serial.print(zone->flowSensor->getFlowRate());
            Serial.println(" L/min");
            delay(1000);
        }
    }
}

void testValve() {
    Serial.println("\n=== Valve Test ===");
    
    Serial.println("Opening valve...");
    zoneManager.openValve("main");
    delay(6000);
    
    Serial.println("Closing valve...");
    zoneManager.closeValve("main");
    delay(6000);
}
```

---

## 11. OTA Updates

### 11.1 OTA Setup

```cpp
#include <ArduinoOTA.h>

void setupOTA() {
    ArduinoOTA.setHostname("water-controller");
    ArduinoOTA.setPassword("admin");  // Change this!
    
    ArduinoOTA.onStart([]() {
        String type;
        if (ArduinoOTA.getCommand() == U_FLASH) {
            type = "sketch";
        } else {
            type = "filesystem";
        }
        Serial.println("Start updating " + type);
    });
    
    ArduinoOTA.onEnd([]() {
        Serial.println("\nEnd");
    });
    
    ArduinoOTA.onProgress([](unsigned int progress, unsigned int total) {
        Serial.printf("Progress: %u%%\r", (progress / (total / 100)));
    });
    
    ArduinoOTA.onError([](ota_error_t error) {
        Serial.printf("Error[%u]: ", error);
        if (error == OTA_AUTH_ERROR) Serial.println("Auth Failed");
        else if (error == OTA_BEGIN_ERROR) Serial.println("Begin Failed");
        else if (error == OTA_CONNECT_ERROR) Serial.println("Connect Failed");
        else if (error == OTA_RECEIVE_ERROR) Serial.println("Receive Failed");
        else if (error == OTA_END_ERROR) Serial.println("End Failed");
    });
    
    ArduinoOTA.begin();
    Serial.println("OTA ready");
}

// In loop():
void loop() {
    ArduinoOTA.handle();
    // ... rest of code
}
```

---

## 12. Best Practices

### 12.1 Memory Management

```cpp
// Use const for strings stored in flash
const char* MESSAGE = "Hello";

// Prefer F() macro for string literals
Serial.println(F("This saves RAM"));

// Free memory check
void printFreeHeap() {
    Serial.print("Free heap: ");
    Serial.println(ESP.getFreeHeap());
}
```

### 12.2 Power Management

```cpp
// Deep sleep example (not suitable for our use case, but good to know)
void enterDeepSleep(uint64_t sleepTimeSeconds) {
    esp_sleep_enable_timer_wakeup(sleepTimeSeconds * 1000000ULL);
    esp_deep_sleep_start();
}

// Light sleep (better for quick power savings)
void lightSleep(uint32_t ms) {
    esp_sleep_enable_timer_wakeup(ms * 1000);
    esp_light_sleep_start();
}
```

### 12.3 Error Handling

```cpp
// Always check return values
if (!wifiManager.isConnected()) {
    Serial.println("WiFi not connected - skipping MQTT");
    return;
}

// Use timeout for blocking operations
unsigned long startTime = millis();
while (condition && millis() - startTime < 5000) {
    // Wait with timeout
}
```

---

## Next Steps

**✅ You now have**:
1. Complete hardware abstraction layer
2. Zone management system
3. WiFi & MQTT communication
4. Leak detection algorithm
5. Full working example

**🔨 To implement**:
1. Flash this code to your ESP32
2. Update credentials.h with your WiFi/MQTT info
3. Test each component individually
4. Integrate with your backend
5. Deploy!

**📚 Additional Resources**:
- ESP32 Documentation: https://docs.espressif.com/
- Arduino Reference: https://www.arduino.cc/reference/en/
- PubSubClient: https://pubsubclient.knolleary.net/

---

*Firmware Guide Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System*
