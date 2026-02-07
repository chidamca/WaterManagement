# Smart Home Water Management System
## Database Schema Design

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Database Architecture](#2-database-architecture)
3. [Schema Overview](#3-schema-overview)
4. [Core Tables](#4-core-tables)
5. [Telemetry & Time-Series Data](#5-telemetry--time-series-data)
6. [Analytics Tables](#6-analytics-tables)
7. [Relationships & Constraints](#7-relationships--constraints)
8. [Indexes & Optimization](#8-indexes--optimization)
9. [Sample Queries](#9-sample-queries)
10. [Data Retention & Archival](#10-data-retention--archival)
11. [Migrations & Versioning](#11-migrations--versioning)

---

## 1. Introduction

### 1.1 Overview
This document defines the complete database schema for the Water Management System, supporting user management, device control, telemetry storage, and analytics.

**Database Stack**:
- **PostgreSQL**: User data, devices, zones, alerts, automation
- **InfluxDB**: Time-series sensor data (telemetry)
- **Redis**: Caching, real-time data, session management

### 1.2 Design Principles

✅ **Normalization**: Reduce data redundancy  
✅ **Scalability**: Support millions of sensor readings  
✅ **Performance**: Optimized indexes for fast queries  
✅ **Data Integrity**: Foreign keys and constraints  
✅ **Auditability**: Track all changes with timestamps  
✅ **Privacy**: Secure storage of sensitive data  

---

## 2. Database Architecture

### 2.1 Multi-Database Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
└────────────┬────────────────────┬────────────────┬──────────┘
             │                    │                │
             ▼                    ▼                ▼
      ┌─────────────┐      ┌─────────────┐  ┌─────────────┐
      │ PostgreSQL  │      │  InfluxDB   │  │   Redis     │
      │             │      │             │  │             │
      │ • Users     │      │ • Telemetry │  │ • Sessions  │
      │ • Devices   │      │ • Metrics   │  │ • Cache     │
      │ • Zones     │      │ • Time-     │  │ • Real-time │
      │ • Alerts    │      │   series    │  │   data      │
      │ • Automation│      │             │  │             │
      └─────────────┘      └─────────────┘  └─────────────┘
```

### 2.2 Database Responsibilities

| Database | Purpose | Data Types |
|----------|---------|------------|
| **PostgreSQL** | Transactional data, user management | Users, devices, zones, alerts, automation rules |
| **InfluxDB** | Time-series telemetry | Flow rates, pressure, temperature readings |
| **Redis** | Caching & real-time | Sessions, live sensor data, rate limiting |

---

## 3. Schema Overview

### 3.1 Entity Relationship Diagram (ERD)

```
┌─────────────┐
│   users     │
└──────┬──────┘
       │ 1
       │
       │ N
┌──────▼──────────┐         ┌──────────────┐
│   homes         │────1:N──│   devices    │
└─────────────────┘         └──────┬───────┘
                                   │ 1
                                   │
                                   │ N
                            ┌──────▼───────┐
                            │    zones     │
                            └──────┬───────┘
                                   │ 1
                                   │
                      ┌────────────┼────────────┐
                      │            │            │
                      │ N          │ N          │ N
              ┌───────▼──────┐ ┌──▼─────┐ ┌───▼────────┐
              │   alerts     │ │telemetry│ │ automation │
              └──────────────┘ └─────────┘ └────────────┘
```

### 3.2 Table Categories

**Core Tables** (PostgreSQL):
- `users` - User accounts
- `homes` - Home locations
- `devices` - IoT controllers
- `zones` - Water zones
- `user_preferences` - User settings

**Operational Tables** (PostgreSQL):
- `alerts` - Alert notifications
- `alert_settings` - Alert configuration
- `automations` - Automation rules
- `valve_commands` - Valve operation log
- `system_logs` - System events

**Time-Series Tables** (InfluxDB):
- `telemetry` - Sensor readings
- `analytics_daily` - Daily aggregates
- `analytics_hourly` - Hourly aggregates

**Cache Tables** (Redis):
- `sessions:{user_id}` - User sessions
- `device_status:{device_id}` - Live device status
- `rate_limit:{user_id}` - API rate limits

---

## 4. Core Tables

### 4.1 Users Table

```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    email_verified BOOLEAN DEFAULT FALSE,
    role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'admin', 'support')),
    timezone VARCHAR(50) DEFAULT 'UTC',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    deleted_at TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_is_active ON users(is_active) WHERE is_active = TRUE;

-- Comments
COMMENT ON TABLE users IS 'User accounts and authentication';
COMMENT ON COLUMN users.password_hash IS 'Bcrypt hashed password (cost factor 12)';
COMMENT ON COLUMN users.deleted_at IS 'Soft delete timestamp';
```

### 4.2 Homes Table

```sql
CREATE TABLE homes (
    home_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    address TEXT,
    city VARCHAR(100),
    state VARCHAR(50),
    country VARCHAR(50),
    postal_code VARCHAR(20),
    timezone VARCHAR(50) DEFAULT 'UTC',
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    water_rate DECIMAL(10, 4),  -- Cost per liter/gallon
    sewer_rate DECIMAL(10, 4),
    billing_unit VARCHAR(10) DEFAULT 'liter' CHECK (billing_unit IN ('liter', 'gallon')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_homes_user_id ON homes(user_id);
CREATE INDEX idx_homes_created_at ON homes(created_at);

-- Comments
COMMENT ON TABLE homes IS 'Home locations associated with users';
COMMENT ON COLUMN homes.water_rate IS 'Cost per unit for water billing';
```

### 4.3 Devices Table

```sql
CREATE TABLE devices (
    device_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    home_id UUID NOT NULL REFERENCES homes(home_id) ON DELETE CASCADE,
    device_serial VARCHAR(100) UNIQUE NOT NULL,
    device_secret VARCHAR(255) NOT NULL,  -- Encrypted
    name VARCHAR(100) NOT NULL,
    model VARCHAR(50),
    firmware_version VARCHAR(20),
    hardware_version VARCHAR(20),
    status VARCHAR(20) DEFAULT 'offline' CHECK (status IN ('online', 'offline', 'error')),
    ip_address INET,
    mac_address MACADDR,
    last_seen TIMESTAMP,
    location_name VARCHAR(100),
    capabilities JSONB DEFAULT '{}',
    config JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    paired_at TIMESTAMP
);

-- Indexes
CREATE INDEX idx_devices_home_id ON devices(home_id);
CREATE INDEX idx_devices_serial ON devices(device_serial);
CREATE INDEX idx_devices_status ON devices(status);
CREATE INDEX idx_devices_last_seen ON devices(last_seen);
CREATE INDEX idx_devices_capabilities ON devices USING GIN (capabilities);

-- Comments
COMMENT ON TABLE devices IS 'IoT water control devices';
COMMENT ON COLUMN devices.capabilities IS 'JSON: {zones: 8, flow_sensors: true, ...}';
COMMENT ON COLUMN devices.config IS 'JSON: Device-specific configuration';
```

### 4.4 Zones Table

```sql
CREATE TABLE zones (
    zone_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID NOT NULL REFERENCES devices(device_id) ON DELETE CASCADE,
    zone_identifier VARCHAR(50) NOT NULL,  -- e.g., "kitchen", "main"
    name VARCHAR(100) NOT NULL,
    description TEXT,
    type VARCHAR(20) DEFAULT 'zone' CHECK (type IN ('main', 'zone')),
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'error')),
    
    -- Valve configuration
    valve_type VARCHAR(20) DEFAULT 'motorized' CHECK (valve_type IN ('motorized', 'solenoid')),
    valve_state VARCHAR(20) DEFAULT 'closed' CHECK (valve_state IN ('open', 'closed', 'opening', 'closing', 'error')),
    valve_last_operated TIMESTAMP,
    valve_operation_count INTEGER DEFAULT 0,
    manual_override BOOLEAN DEFAULT FALSE,
    
    -- Sensor configuration
    has_flow_sensor BOOLEAN DEFAULT TRUE,
    has_pressure_sensor BOOLEAN DEFAULT FALSE,
    has_temperature_sensor BOOLEAN DEFAULT FALSE,
    has_leak_detection BOOLEAN DEFAULT TRUE,
    
    -- Leak detection settings
    leak_threshold DECIMAL(10, 2) DEFAULT 15.0,  -- L/min
    leak_duration INTEGER DEFAULT 600,  -- seconds
    leak_sensitivity VARCHAR(10) DEFAULT 'medium' CHECK (leak_sensitivity IN ('low', 'medium', 'high')),
    
    -- Usage tracking
    total_volume_today DECIMAL(15, 3) DEFAULT 0.0,
    total_volume_month DECIMAL(15, 3) DEFAULT 0.0,
    avg_daily_volume DECIMAL(15, 3) DEFAULT 0.0,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(device_id, zone_identifier)
);

-- Indexes
CREATE INDEX idx_zones_device_id ON zones(device_id);
CREATE INDEX idx_zones_status ON zones(status);
CREATE INDEX idx_zones_valve_state ON zones(valve_state);
CREATE INDEX idx_zones_type ON zones(type);

-- Comments
COMMENT ON TABLE zones IS 'Water control zones within a device';
COMMENT ON COLUMN zones.zone_identifier IS 'Unique identifier within device (e.g., main, kitchen)';
COMMENT ON COLUMN zones.valve_operation_count IS 'Total number of valve operations for maintenance tracking';
```

### 4.5 User Preferences Table

```sql
CREATE TABLE user_preferences (
    preference_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    
    -- Unit preferences
    units VARCHAR(10) DEFAULT 'imperial' CHECK (units IN ('imperial', 'metric')),
    temperature_unit VARCHAR(1) DEFAULT 'F' CHECK (temperature_unit IN ('F', 'C')),
    language VARCHAR(10) DEFAULT 'en',
    
    -- Notification preferences
    notifications_email BOOLEAN DEFAULT TRUE,
    notifications_push BOOLEAN DEFAULT TRUE,
    notifications_sms BOOLEAN DEFAULT FALSE,
    
    -- Quiet hours
    quiet_hours_enabled BOOLEAN DEFAULT FALSE,
    quiet_hours_start TIME,
    quiet_hours_end TIME,
    quiet_hours_allow_critical BOOLEAN DEFAULT TRUE,
    
    -- Display preferences
    theme VARCHAR(10) DEFAULT 'light' CHECK (theme IN ('light', 'dark', 'auto')),
    dashboard_layout JSONB DEFAULT '{}',
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_preferences_user_id ON user_preferences(user_id);

-- Comments
COMMENT ON TABLE user_preferences IS 'User-specific preferences and settings';
```

---

## 5. Telemetry & Time-Series Data

### 5.1 PostgreSQL Telemetry Summary Table

```sql
CREATE TABLE telemetry_summary (
    summary_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_id UUID NOT NULL REFERENCES zones(zone_id) ON DELETE CASCADE,
    date DATE NOT NULL,
    hour INTEGER CHECK (hour >= 0 AND hour <= 23),
    
    -- Flow metrics
    total_volume DECIMAL(15, 3),  -- Liters
    avg_flow_rate DECIMAL(10, 2),  -- L/min
    peak_flow_rate DECIMAL(10, 2),
    flow_duration INTEGER,  -- seconds
    
    -- Pressure metrics
    avg_pressure DECIMAL(10, 2),  -- PSI
    min_pressure DECIMAL(10, 2),
    max_pressure DECIMAL(10, 2),
    
    -- Temperature metrics
    avg_temperature DECIMAL(5, 2),  -- Celsius
    min_temperature DECIMAL(5, 2),
    max_temperature DECIMAL(5, 2),
    
    -- Valve operations
    valve_operations INTEGER DEFAULT 0,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(zone_id, date, hour)
);

-- Indexes
CREATE INDEX idx_telemetry_zone_date ON telemetry_summary(zone_id, date DESC);
CREATE INDEX idx_telemetry_date ON telemetry_summary(date DESC);

-- Partitioning by month for better performance
CREATE TABLE telemetry_summary_2026_02 PARTITION OF telemetry_summary
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

-- Comments
COMMENT ON TABLE telemetry_summary IS 'Hourly aggregated telemetry data for fast analytics queries';
```

### 5.2 InfluxDB Schema (Time-Series)

```
# InfluxDB Line Protocol

# Measurement: telemetry
telemetry,device_id=device_xyz789,zone_id=kitchen,home_id=home_123 \
  flow_rate=12.5,pressure=45.2,temperature=22.3,valve_state="open" \
  1707321600000000000

# Measurement: valve_events
valve_events,device_id=device_xyz789,zone_id=kitchen \
  action="close",initiated_by="user_abc123" \
  1707321600000000000

# Measurement: alerts
alerts,home_id=home_123,zone_id=bathroom,type=leak_detected \
  severity="critical",flow_rate=25.8 \
  1707321600000000000
```

**InfluxDB Table Structure**:

```
Measurement: telemetry
├── Tags (indexed):
│   ├── device_id
│   ├── zone_id
│   ├── home_id
│   └── valve_state
├── Fields:
│   ├── flow_rate (float)
│   ├── pressure (float)
│   ├── temperature (float)
│   └── total_volume (float)
└── Timestamp (nanosecond precision)

Retention Policies:
- raw_data: 7 days (1-second interval)
- downsampled_1m: 30 days (1-minute averages)
- downsampled_1h: 1 year (1-hour averages)
- downsampled_1d: forever (1-day averages)
```

---

## 6. Analytics Tables

### 6.1 Alerts Table

```sql
CREATE TABLE alerts (
    alert_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    home_id UUID NOT NULL REFERENCES homes(home_id) ON DELETE CASCADE,
    device_id UUID REFERENCES devices(device_id) ON DELETE SET NULL,
    zone_id UUID REFERENCES zones(zone_id) ON DELETE SET NULL,
    
    type VARCHAR(50) NOT NULL CHECK (type IN (
        'leak_detected', 'high_usage', 'low_pressure', 'high_pressure',
        'device_offline', 'valve_error', 'sensor_error', 'system_error'
    )),
    severity VARCHAR(20) NOT NULL CHECK (severity IN ('info', 'warning', 'critical')),
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'acknowledged', 'resolved', 'dismissed')),
    
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    details JSONB DEFAULT '{}',
    
    -- Acknowledgment info
    acknowledged_at TIMESTAMP,
    acknowledged_by UUID REFERENCES users(user_id),
    acknowledgment_note TEXT,
    
    -- Resolution info
    resolved_at TIMESTAMP,
    resolved_by UUID REFERENCES users(user_id),
    resolution TEXT,
    
    -- Actions taken
    actions_taken JSONB DEFAULT '[]',
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_alerts_home_id ON alerts(home_id);
CREATE INDEX idx_alerts_type ON alerts(type);
CREATE INDEX idx_alerts_severity ON alerts(severity);
CREATE INDEX idx_alerts_status ON alerts(status);
CREATE INDEX idx_alerts_created_at ON alerts(created_at DESC);
CREATE INDEX idx_alerts_active ON alerts(status) WHERE status = 'active';

-- Comments
COMMENT ON TABLE alerts IS 'Alert notifications and their lifecycle';
COMMENT ON COLUMN alerts.details IS 'JSON: alert-specific data (flow_rate, threshold, etc.)';
COMMENT ON COLUMN alerts.actions_taken IS 'JSON array: [{"action": "close_valve", "timestamp": "..."}]';
```

### 6.2 Alert Settings Table

```sql
CREATE TABLE alert_settings (
    setting_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    
    alert_type VARCHAR(50) NOT NULL,
    enabled BOOLEAN DEFAULT TRUE,
    
    -- Notification channels
    notify_email BOOLEAN DEFAULT TRUE,
    notify_push BOOLEAN DEFAULT TRUE,
    notify_sms BOOLEAN DEFAULT FALSE,
    
    -- Thresholds
    threshold_value DECIMAL(15, 3),
    threshold_duration INTEGER,  -- seconds
    
    -- Severity override
    severity VARCHAR(20) CHECK (severity IN ('info', 'warning', 'critical')),
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(user_id, alert_type)
);

-- Indexes
CREATE INDEX idx_alert_settings_user_id ON alert_settings(user_id);

-- Comments
COMMENT ON TABLE alert_settings IS 'User-specific alert configuration';
```

### 6.3 Automations Table

```sql
CREATE TABLE automations (
    automation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    home_id UUID NOT NULL REFERENCES homes(home_id) ON DELETE CASCADE,
    
    name VARCHAR(255) NOT NULL,
    description TEXT,
    enabled BOOLEAN DEFAULT TRUE,
    
    -- Trigger configuration
    trigger_type VARCHAR(50) NOT NULL CHECK (trigger_type IN (
        'manual', 'schedule', 'event', 'threshold'
    )),
    trigger_config JSONB NOT NULL,
    
    -- Conditions (optional)
    conditions JSONB DEFAULT '[]',
    
    -- Actions to execute
    actions JSONB NOT NULL,
    
    -- Statistics
    total_executions INTEGER DEFAULT 0,
    successful_executions INTEGER DEFAULT 0,
    failed_executions INTEGER DEFAULT 0,
    last_executed TIMESTAMP,
    last_status VARCHAR(20) CHECK (last_status IN ('success', 'failed', 'skipped')),
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(user_id)
);

-- Indexes
CREATE INDEX idx_automations_home_id ON automations(home_id);
CREATE INDEX idx_automations_enabled ON automations(enabled) WHERE enabled = TRUE;
CREATE INDEX idx_automations_trigger_type ON automations(trigger_type);

-- Comments
COMMENT ON TABLE automations IS 'Automation rules and configurations';
COMMENT ON COLUMN automations.trigger_config IS 'JSON: {schedule: "0 23 * * *"} or {event: "leak_detected"}';
COMMENT ON COLUMN automations.conditions IS 'JSON: [{field: "weather", op: "!=", value: "rain"}]';
COMMENT ON COLUMN automations.actions IS 'JSON: [{type: "close_valve", zone_id: "garden"}]';
```

### 6.4 Automation History Table

```sql
CREATE TABLE automation_history (
    execution_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    automation_id UUID NOT NULL REFERENCES automations(automation_id) ON DELETE CASCADE,
    
    status VARCHAR(20) NOT NULL CHECK (status IN ('success', 'failed', 'skipped')),
    trigger_data JSONB,
    conditions_met BOOLEAN,
    actions_executed JSONB,
    error_message TEXT,
    duration_ms INTEGER,
    
    executed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_automation_history_automation_id ON automation_history(automation_id);
CREATE INDEX idx_automation_history_executed_at ON automation_history(executed_at DESC);

-- Partitioning by month
CREATE TABLE automation_history_2026_02 PARTITION OF automation_history
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

-- Comments
COMMENT ON TABLE automation_history IS 'Execution log for automation rules';
```

### 6.5 Valve Commands Table

```sql
CREATE TABLE valve_commands (
    command_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    zone_id UUID NOT NULL REFERENCES zones(zone_id) ON DELETE CASCADE,
    
    action VARCHAR(20) NOT NULL CHECK (action IN ('open', 'close', 'toggle')),
    reason TEXT,
    
    initiated_by UUID REFERENCES users(user_id),
    initiated_via VARCHAR(50) CHECK (initiated_via IN ('app', 'api', 'automation', 'local', 'emergency')),
    
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'executing', 'completed', 'failed')),
    result VARCHAR(50),
    error_message TEXT,
    
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    duration_ms INTEGER
);

-- Indexes
CREATE INDEX idx_valve_commands_zone_id ON valve_commands(zone_id);
CREATE INDEX idx_valve_commands_started_at ON valve_commands(started_at DESC);
CREATE INDEX idx_valve_commands_status ON valve_commands(status);

-- Comments
COMMENT ON TABLE valve_commands IS 'Audit log of all valve operations';
```

### 6.6 System Logs Table

```sql
CREATE TABLE system_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id UUID REFERENCES devices(device_id) ON DELETE SET NULL,
    
    level VARCHAR(20) NOT NULL CHECK (level IN ('debug', 'info', 'warning', 'error', 'critical')),
    category VARCHAR(50) NOT NULL,
    message TEXT NOT NULL,
    details JSONB,
    
    user_id UUID REFERENCES users(user_id),
    ip_address INET,
    user_agent TEXT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_system_logs_device_id ON system_logs(device_id);
CREATE INDEX idx_system_logs_level ON system_logs(level);
CREATE INDEX idx_system_logs_created_at ON system_logs(created_at DESC);

-- Partitioning by month
CREATE TABLE system_logs_2026_02 PARTITION OF system_logs
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

-- Comments
COMMENT ON TABLE system_logs IS 'System-wide event and error logs';
```

---

## 7. Relationships & Constraints

### 7.1 Foreign Key Relationships

```sql
-- Cascade delete: when user deleted, delete all their data
ALTER TABLE homes 
    ADD CONSTRAINT fk_homes_user 
    FOREIGN KEY (user_id) REFERENCES users(user_id) 
    ON DELETE CASCADE;

-- Set null: when device deleted, keep alerts but null device reference
ALTER TABLE alerts 
    ADD CONSTRAINT fk_alerts_device 
    FOREIGN KEY (device_id) REFERENCES devices(device_id) 
    ON DELETE SET NULL;

-- Restrict delete: prevent deleting zone if active automation uses it
-- (Can be added if needed)
```

### 7.2 Check Constraints

```sql
-- Ensure water rates are positive
ALTER TABLE homes 
    ADD CONSTRAINT check_water_rate_positive 
    CHECK (water_rate >= 0 AND sewer_rate >= 0);

-- Ensure leak threshold is reasonable
ALTER TABLE zones 
    ADD CONSTRAINT check_leak_threshold 
    CHECK (leak_threshold > 0 AND leak_threshold < 1000);

-- Ensure hour is valid (0-23)
ALTER TABLE telemetry_summary 
    ADD CONSTRAINT check_hour_range 
    CHECK (hour >= 0 AND hour <= 23);

-- Ensure coordinates are valid
ALTER TABLE homes 
    ADD CONSTRAINT check_latitude 
    CHECK (latitude >= -90 AND latitude <= 90);
    
ALTER TABLE homes 
    ADD CONSTRAINT check_longitude 
    CHECK (longitude >= -180 AND longitude <= 180);
```

### 7.3 Triggers for Auto-Update

```sql
-- Auto-update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables with updated_at
CREATE TRIGGER update_users_updated_at 
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_devices_updated_at 
    BEFORE UPDATE ON devices
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_zones_updated_at 
    BEFORE UPDATE ON zones
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- ... (repeat for other tables)
```

### 7.4 Trigger for Valve Operation Counter

```sql
-- Increment valve operation count
CREATE OR REPLACE FUNCTION increment_valve_operations()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.valve_state != OLD.valve_state THEN
        NEW.valve_operation_count = OLD.valve_operation_count + 1;
        NEW.valve_last_operated = CURRENT_TIMESTAMP;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_valve_operations 
    BEFORE UPDATE ON zones
    FOR EACH ROW EXECUTE FUNCTION increment_valve_operations();
```

---

## 8. Indexes & Optimization

### 8.1 Composite Indexes

```sql
-- Frequently queried together
CREATE INDEX idx_zones_device_status ON zones(device_id, status);
CREATE INDEX idx_alerts_home_status ON alerts(home_id, status, created_at DESC);
CREATE INDEX idx_telemetry_zone_date_hour ON telemetry_summary(zone_id, date DESC, hour DESC);

-- Covering index for common query
CREATE INDEX idx_devices_home_status_lastseen 
    ON devices(home_id, status) 
    INCLUDE (last_seen, name);
```

### 8.2 Partial Indexes

```sql
-- Index only active records
CREATE INDEX idx_users_active_email 
    ON users(email) 
    WHERE is_active = TRUE AND deleted_at IS NULL;

CREATE INDEX idx_zones_active 
    ON zones(device_id, status) 
    WHERE status = 'active';

CREATE INDEX idx_alerts_unresolved 
    ON alerts(home_id, created_at DESC) 
    WHERE status IN ('active', 'acknowledged');
```

### 8.3 JSONB Indexes

```sql
-- GIN index for JSONB columns
CREATE INDEX idx_devices_capabilities_gin 
    ON devices USING GIN (capabilities);

CREATE INDEX idx_automations_trigger_config_gin 
    ON automations USING GIN (trigger_config);

-- Specific JSONB path index
CREATE INDEX idx_devices_zones_count 
    ON devices ((capabilities->>'zones'));
```

### 8.4 Full-Text Search

```sql
-- Add tsvector column for full-text search
ALTER TABLE system_logs 
    ADD COLUMN message_vector tsvector;

-- Auto-update tsvector
CREATE OR REPLACE FUNCTION update_message_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.message_vector = to_tsvector('english', NEW.message);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_logs_message_vector 
    BEFORE INSERT OR UPDATE ON system_logs
    FOR EACH ROW EXECUTE FUNCTION update_message_vector();

-- Create GIN index for fast search
CREATE INDEX idx_logs_message_vector 
    ON system_logs USING GIN (message_vector);

-- Search usage:
-- SELECT * FROM system_logs 
-- WHERE message_vector @@ to_tsquery('error & valve');
```

---

## 9. Sample Queries

### 9.1 User & Device Queries

```sql
-- Get user with all their devices and zones
SELECT 
    u.user_id, u.email, u.first_name, u.last_name,
    h.home_id, h.name as home_name,
    d.device_id, d.name as device_name, d.status,
    z.zone_id, z.name as zone_name, z.valve_state
FROM users u
LEFT JOIN homes h ON u.user_id = h.user_id
LEFT JOIN devices d ON h.home_id = d.home_id
LEFT JOIN zones z ON d.device_id = z.device_id
WHERE u.email = 'user@example.com'
ORDER BY h.name, d.name, z.name;

-- Get device with real-time status
SELECT 
    d.device_id,
    d.name,
    d.status,
    d.last_seen,
    COUNT(z.zone_id) as total_zones,
    COUNT(z.zone_id) FILTER (WHERE z.valve_state = 'open') as open_valves,
    COUNT(a.alert_id) FILTER (WHERE a.status = 'active') as active_alerts
FROM devices d
LEFT JOIN zones z ON d.device_id = z.device_id
LEFT JOIN alerts a ON d.device_id = a.device_id
WHERE d.device_id = 'device_xyz789'
GROUP BY d.device_id, d.name, d.status, d.last_seen;
```

### 9.2 Telemetry & Analytics Queries

```sql
-- Get daily usage for a zone
SELECT 
    date,
    SUM(total_volume) as daily_volume,
    AVG(avg_flow_rate) as avg_flow,
    MAX(peak_flow_rate) as peak_flow,
    SUM(valve_operations) as valve_ops
FROM telemetry_summary
WHERE zone_id = 'zone_kitchen'
  AND date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY date
ORDER BY date DESC;

-- Get hourly breakdown for today
SELECT 
    hour,
    total_volume,
    avg_flow_rate,
    peak_flow_rate
FROM telemetry_summary
WHERE zone_id = 'zone_kitchen'
  AND date = CURRENT_DATE
ORDER BY hour;

-- Compare this week vs last week
WITH this_week AS (
    SELECT 
        date_trunc('week', date) as week,
        SUM(total_volume) as volume
    FROM telemetry_summary
    WHERE zone_id = 'zone_kitchen'
      AND date >= date_trunc('week', CURRENT_DATE)
    GROUP BY week
),
last_week AS (
    SELECT 
        date_trunc('week', date) as week,
        SUM(total_volume) as volume
    FROM telemetry_summary
    WHERE zone_id = 'zone_kitchen'
      AND date >= date_trunc('week', CURRENT_DATE) - INTERVAL '1 week'
      AND date < date_trunc('week', CURRENT_DATE)
    GROUP BY week
)
SELECT 
    tw.volume as this_week_volume,
    lw.volume as last_week_volume,
    tw.volume - lw.volume as difference,
    ROUND(((tw.volume - lw.volume) / lw.volume * 100)::numeric, 2) as percent_change
FROM this_week tw
CROSS JOIN last_week lw;
```

### 9.3 Alert Queries

```sql
-- Get active critical alerts
SELECT 
    a.alert_id,
    a.type,
    a.severity,
    a.title,
    a.message,
    z.name as zone_name,
    a.created_at,
    a.details
FROM alerts a
LEFT JOIN zones z ON a.zone_id = z.zone_id
WHERE a.home_id = 'home_123'
  AND a.status = 'active'
  AND a.severity = 'critical'
ORDER BY a.created_at DESC;

-- Alert statistics for home
SELECT 
    type,
    COUNT(*) as total,
    COUNT(*) FILTER (WHERE status = 'active') as active,
    COUNT(*) FILTER (WHERE status = 'resolved') as resolved,
    AVG(EXTRACT(EPOCH FROM (resolved_at - created_at))) / 60 as avg_resolution_time_minutes
FROM alerts
WHERE home_id = 'home_123'
  AND created_at >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY type
ORDER BY total DESC;
```

### 9.4 Automation Queries

```sql
-- Get enabled automations with execution stats
SELECT 
    a.automation_id,
    a.name,
    a.trigger_type,
    a.total_executions,
    a.successful_executions,
    a.failed_executions,
    ROUND((a.successful_executions::numeric / NULLIF(a.total_executions, 0) * 100), 2) as success_rate,
    a.last_executed,
    a.last_status
FROM automations a
WHERE a.home_id = 'home_123'
  AND a.enabled = TRUE
ORDER BY a.name;

-- Get recent automation executions with details
SELECT 
    ah.execution_id,
    a.name,
    ah.status,
    ah.conditions_met,
    ah.duration_ms,
    ah.error_message,
    ah.executed_at
FROM automation_history ah
JOIN automations a ON ah.automation_id = a.automation_id
WHERE a.home_id = 'home_123'
ORDER BY ah.executed_at DESC
LIMIT 50;
```

### 9.5 Cost Calculation Queries

```sql
-- Calculate monthly water cost
SELECT 
    z.zone_id,
    z.name,
    SUM(ts.total_volume) as total_volume,
    h.water_rate,
    h.sewer_rate,
    SUM(ts.total_volume) * h.water_rate as water_cost,
    SUM(ts.total_volume) * h.sewer_rate as sewer_cost,
    SUM(ts.total_volume) * (h.water_rate + h.sewer_rate) as total_cost
FROM zones z
JOIN devices d ON z.device_id = d.device_id
JOIN homes h ON d.home_id = h.home_id
JOIN telemetry_summary ts ON z.zone_id = ts.zone_id
WHERE h.home_id = 'home_123'
  AND ts.date >= date_trunc('month', CURRENT_DATE)
GROUP BY z.zone_id, z.name, h.water_rate, h.sewer_rate
ORDER BY total_cost DESC;
```

---

## 10. Data Retention & Archival

### 10.1 Retention Policies

```sql
-- Archive old telemetry summaries
CREATE TABLE telemetry_summary_archive (
    LIKE telemetry_summary INCLUDING ALL
);

-- Function to archive old data
CREATE OR REPLACE FUNCTION archive_old_telemetry()
RETURNS void AS $$
BEGIN
    -- Move data older than 1 year to archive
    INSERT INTO telemetry_summary_archive
    SELECT * FROM telemetry_summary
    WHERE date < CURRENT_DATE - INTERVAL '1 year';
    
    DELETE FROM telemetry_summary
    WHERE date < CURRENT_DATE - INTERVAL '1 year';
END;
$$ LANGUAGE plpgsql;

-- Schedule monthly archival (using pg_cron or external scheduler)
```

### 10.2 Data Cleanup Procedures

```sql
-- Delete old system logs (keep 90 days)
DELETE FROM system_logs
WHERE created_at < CURRENT_DATE - INTERVAL '90 days';

-- Delete resolved alerts (keep 6 months)
DELETE FROM alerts
WHERE status = 'resolved'
  AND resolved_at < CURRENT_DATE - INTERVAL '6 months';

-- Delete old automation history (keep 3 months)
DELETE FROM automation_history
WHERE executed_at < CURRENT_DATE - INTERVAL '3 months';
```

### 10.3 InfluxDB Retention Policies

```sql
-- InfluxDB retention policies (InfluxQL)

-- Raw data: 7 days
CREATE RETENTION POLICY "raw_data" ON "water_control" 
    DURATION 7d REPLICATION 1 DEFAULT;

-- 1-minute aggregates: 30 days
CREATE RETENTION POLICY "downsampled_1m" ON "water_control" 
    DURATION 30d REPLICATION 1;

-- 1-hour aggregates: 1 year
CREATE RETENTION POLICY "downsampled_1h" ON "water_control" 
    DURATION 365d REPLICATION 1;

-- 1-day aggregates: infinite
CREATE RETENTION POLICY "downsampled_1d" ON "water_control" 
    DURATION INF REPLICATION 1;

-- Continuous queries for downsampling
CREATE CONTINUOUS QUERY "cq_1m_telemetry" ON "water_control"
BEGIN
  SELECT mean("flow_rate") AS "flow_rate",
         mean("pressure") AS "pressure",
         mean("temperature") AS "temperature"
  INTO "downsampled_1m"."telemetry"
  FROM "raw_data"."telemetry"
  GROUP BY time(1m), *
END;

CREATE CONTINUOUS QUERY "cq_1h_telemetry" ON "water_control"
BEGIN
  SELECT mean("flow_rate") AS "flow_rate",
         mean("pressure") AS "pressure",
         mean("temperature") AS "temperature"
  INTO "downsampled_1h"."telemetry"
  FROM "downsampled_1m"."telemetry"
  GROUP BY time(1h), *
END;
```

---

## 11. Migrations & Versioning

### 11.1 Migration Template

```sql
-- Migration: 001_initial_schema.sql
-- Description: Create initial database schema
-- Date: 2026-02-07

BEGIN;

-- Create tables
CREATE TABLE users (...);
CREATE TABLE homes (...);
-- ... etc

-- Create indexes
CREATE INDEX idx_users_email ON users(email);
-- ... etc

-- Create triggers
CREATE TRIGGER update_users_updated_at ...;
-- ... etc

-- Insert version record
INSERT INTO schema_migrations (version, description, applied_at)
VALUES (1, 'Initial schema', CURRENT_TIMESTAMP);

COMMIT;
```

### 11.2 Schema Migrations Table

```sql
CREATE TABLE schema_migrations (
    version INTEGER PRIMARY KEY,
    description TEXT NOT NULL,
    applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    rollback_sql TEXT
);

-- Track current schema version
INSERT INTO schema_migrations (version, description)
VALUES (1, 'Initial schema');
```

### 11.3 Seed Data

```sql
-- seed_data.sql
-- Insert default alert types and settings

INSERT INTO alert_settings (user_id, alert_type, enabled, threshold_value, severity)
SELECT 
    user_id,
    alert_type,
    true as enabled,
    threshold,
    severity
FROM users u
CROSS JOIN (
    VALUES 
        ('leak_detected', 15.0, 'critical'),
        ('high_usage', 150.0, 'warning'),
        ('low_pressure', 20.0, 'warning'),
        ('device_offline', NULL, 'warning')
) AS defaults(alert_type, threshold, severity)
ON CONFLICT (user_id, alert_type) DO NOTHING;
```

---

## Summary

**✅ Complete database schema with**:
- 15+ PostgreSQL tables for transactional data
- InfluxDB for time-series telemetry
- Redis for caching and real-time data
- Comprehensive indexes and optimizations
- Foreign keys and constraints
- Triggers for automation
- Sample queries for common operations
- Data retention and archival strategies
- Migration framework

**Next Steps**:
1. Deploy PostgreSQL and InfluxDB
2. Run migration scripts
3. Seed initial data
4. Connect backend API
5. Monitor performance and optimize

---

*Database Schema Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System*
