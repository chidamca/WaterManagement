# Smart Home Water Management System
## API Documentation v1.0

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Getting Started](#2-getting-started)
3. [Authentication](#3-authentication)
4. [Common Patterns](#4-common-patterns)
5. [API Endpoints](#5-api-endpoints)
   - [Authentication](#authentication-endpoints)
   - [User Management](#user-management-endpoints)
   - [Device Management](#device-management-endpoints)
   - [Zone Management](#zone-management-endpoints)
   - [Valve Control](#valve-control-endpoints)
   - [Telemetry & Monitoring](#telemetry--monitoring-endpoints)
   - [Analytics](#analytics-endpoints)
   - [Alerts & Notifications](#alerts--notifications-endpoints)
   - [Automation](#automation-endpoints)
   - [System](#system-endpoints)
6. [WebSocket API](#6-websocket-api)
7. [MQTT API](#7-mqtt-api)
8. [Error Handling](#8-error-handling)
9. [Rate Limiting](#9-rate-limiting)
10. [Webhooks](#10-webhooks)
11. [SDK Examples](#11-sdk-examples)

---

## 1. Introduction

### 1.1 Overview
The Water Management API provides programmatic access to control and monitor water usage in your home. This RESTful API uses standard HTTP methods and returns JSON responses.

**Base URL**: `https://api.watercontrol.com/v1`

**API Version**: 1.0  
**Last Updated**: February 2026

### 1.2 Key Features
- ✅ RESTful design with intuitive endpoints
- ✅ JWT-based authentication
- ✅ Real-time updates via WebSocket
- ✅ Comprehensive error messages
- ✅ Rate limiting to prevent abuse
- ✅ Webhook support for events
- ✅ MQTT for device communication

### 1.3 API Architecture

```
Mobile App / Web App
        ↓
   HTTPS/WSS
        ↓
   API Gateway (NGINX/CloudFront)
        ↓
   Backend Server (Node.js/Python)
        ↓
   ┌────────┬──────────┬────────────┐
   ↓        ↓          ↓            ↓
Database  MQTT     Cache      External
          Broker   (Redis)    Services
```

---

## 2. Getting Started

### 2.1 API Access
1. Create an account at `https://app.watercontrol.com`
2. Verify your email address
3. Pair your IoT device
4. Use your credentials to obtain an access token
5. Include the token in all API requests

### 2.2 Quick Start Example

```bash
# 1. Login to get access token
curl -X POST https://api.watercontrol.com/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "securepassword"
  }'

# Response:
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 900
}

# 2. Use token to get devices
curl -X GET https://api.watercontrol.com/v1/devices \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# 3. Control a valve
curl -X POST https://api.watercontrol.com/v1/zones/kitchen/valve/close \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### 2.3 Development vs Production

| Environment | Base URL | Purpose |
|-------------|----------|---------|
| Development | `https://api-dev.watercontrol.com/v1` | Testing & development |
| Staging | `https://api-staging.watercontrol.com/v1` | Pre-production testing |
| Production | `https://api.watercontrol.com/v1` | Live production use |

---

## 3. Authentication

### 3.1 Authentication Methods

The API uses **JWT (JSON Web Tokens)** for authentication.

**Token Types**:
- **Access Token**: Short-lived (15 minutes), used for API requests
- **Refresh Token**: Long-lived (7 days), used to obtain new access tokens

### 3.2 Authentication Flow

```
1. User Login
   POST /auth/login
   ↓
2. Receive Tokens
   { access_token, refresh_token }
   ↓
3. Use Access Token
   Authorization: Bearer {access_token}
   ↓
4. Token Expires (15 min)
   ↓
5. Refresh Token
   POST /auth/refresh
   ↓
6. New Access Token
   { access_token }
```

### 3.3 Including Authentication

**Header Format**:
```
Authorization: Bearer {access_token}
```

**Example**:
```bash
curl -X GET https://api.watercontrol.com/v1/devices \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
```

### 3.4 Token Payload Structure

```json
{
  "sub": "user_12345",           // User ID
  "email": "user@example.com",
  "role": "user",                // user | admin
  "iat": 1707321600,            // Issued at (Unix timestamp)
  "exp": 1707322500             // Expires at (Unix timestamp)
}
```

---

## 4. Common Patterns

### 4.1 Request Format

**Headers**:
```
Content-Type: application/json
Authorization: Bearer {access_token}
X-Request-ID: {unique_id}      // Optional: for request tracking
```

**Body** (for POST/PUT):
```json
{
  "field1": "value1",
  "field2": "value2"
}
```

### 4.2 Response Format

**Success Response** (200 OK):
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "timestamp": 1707321600
}
```

**Error Response** (4xx/5xx):
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "timestamp": 1707321600
}
```

### 4.3 Pagination

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)
- `sort`: Sort field (e.g., `created_at`)
- `order`: Sort order (`asc` | `desc`)

**Example Request**:
```
GET /api/v1/telemetry/history?page=2&limit=50&sort=timestamp&order=desc
```

**Paginated Response**:
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "current_page": 2,
    "total_pages": 10,
    "total_items": 487,
    "items_per_page": 50,
    "has_next": true,
    "has_prev": true
  }
}
```

### 4.4 Filtering & Search

**Query Parameters**:
```
GET /api/v1/telemetry/history?zone_id=kitchen&from=1707321600&to=1707408000
```

Supported operators:
- `eq`: Equals (default)
- `gt`: Greater than
- `lt`: Less than
- `gte`: Greater than or equal
- `lte`: Less than or equal

**Example**:
```
GET /api/v1/analytics/usage/daily?flow_rate[gte]=10&flow_rate[lt]=50
```

---

## 5. API Endpoints

---

## Authentication Endpoints

### POST /auth/register
Register a new user account.

**Request**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890"        // Optional
}
```

**Validation**:
- Email: Valid format, unique
- Password: Min 8 chars, 1 uppercase, 1 lowercase, 1 number, 1 special char
- First/Last name: 2-50 characters

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "user_id": "user_abc123",
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "email_verified": false,
    "created_at": "2026-02-07T10:30:00Z"
  },
  "message": "Verification email sent to user@example.com"
}
```

**Errors**:
- `400`: Validation error
- `409`: Email already exists

---

### POST /auth/login
Authenticate user and receive tokens.

**Request**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user": {
      "user_id": "user_abc123",
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "role": "user"
    },
    "tokens": {
      "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "token_type": "Bearer",
      "expires_in": 900
    }
  }
}
```

**Errors**:
- `401`: Invalid credentials
- `403`: Email not verified
- `429`: Too many login attempts (rate limited)

---

### POST /auth/refresh
Obtain a new access token using refresh token.

**Request**:
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_in": 900
  }
}
```

**Errors**:
- `401`: Invalid or expired refresh token

---

### POST /auth/logout
Invalidate current tokens.

**Headers**:
```
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Successfully logged out"
}
```

---

### POST /auth/forgot-password
Request password reset email.

**Request**:
```json
{
  "email": "user@example.com"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "If an account exists with this email, a password reset link has been sent."
}
```

*Note: Always returns success to prevent email enumeration*

---

### POST /auth/reset-password
Reset password using token from email.

**Request**:
```json
{
  "token": "reset_token_from_email",
  "new_password": "NewSecurePassword123!"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Password successfully reset"
}
```

**Errors**:
- `400`: Invalid or expired token
- `400`: Password doesn't meet requirements

---

## User Management Endpoints

### GET /users/profile
Get current user's profile.

**Headers**:
```
Authorization: Bearer {access_token}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user_id": "user_abc123",
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "phone": "+1234567890",
    "timezone": "America/New_York",
    "preferences": {
      "units": "imperial",              // imperial | metric
      "notifications": {
        "email": true,
        "push": true,
        "sms": false
      },
      "language": "en"
    },
    "created_at": "2026-01-15T10:30:00Z",
    "updated_at": "2026-02-07T10:30:00Z"
  }
}
```

---

### PUT /users/profile
Update user profile.

**Request**:
```json
{
  "first_name": "John",
  "last_name": "Smith",
  "phone": "+1234567890",
  "timezone": "America/Los_Angeles",
  "preferences": {
    "units": "metric",
    "notifications": {
      "email": true,
      "push": true,
      "sms": true
    }
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    // Updated user object
  },
  "message": "Profile updated successfully"
}
```

---

### PUT /users/password
Change user password.

**Request**:
```json
{
  "current_password": "OldPassword123!",
  "new_password": "NewSecurePassword456!"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Password changed successfully"
}
```

**Errors**:
- `401`: Current password incorrect
- `400`: New password doesn't meet requirements

---

### DELETE /users/account
Delete user account (requires confirmation).

**Request**:
```json
{
  "password": "CurrentPassword123!",
  "confirmation": "DELETE MY ACCOUNT"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Account deletion scheduled. All data will be removed within 30 days."
}
```

---

## Device Management Endpoints

### GET /devices
List all devices associated with user.

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "device_id": "device_xyz789",
      "name": "Main Controller",
      "model": "WaterControl-Pro-v1",
      "firmware_version": "1.2.3",
      "status": "online",              // online | offline | error
      "last_seen": "2026-02-07T10:25:00Z",
      "location": {
        "name": "Home",
        "address": "123 Main St, City, State"
      },
      "zones_count": 5,
      "created_at": "2026-01-15T10:30:00Z"
    }
  ]
}
```

---

### GET /devices/{device_id}
Get detailed device information.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "device_id": "device_xyz789",
    "name": "Main Controller",
    "model": "WaterControl-Pro-v1",
    "firmware_version": "1.2.3",
    "hardware_version": "2.0",
    "status": "online",
    "last_seen": "2026-02-07T10:25:00Z",
    "uptime": 432000,                  // seconds
    "ip_address": "192.168.1.100",
    "mac_address": "AA:BB:CC:DD:EE:FF",
    "signal_strength": -45,            // dBm (WiFi RSSI)
    "location": {
      "name": "Home",
      "address": "123 Main St, City, State",
      "timezone": "America/New_York"
    },
    "capabilities": {
      "zones": 8,
      "flow_sensors": true,
      "pressure_sensors": true,
      "leak_detection": true,
      "temperature_sensors": true
    },
    "zones": [
      {
        "zone_id": "main",
        "name": "Main Line",
        "status": "active"
      },
      {
        "zone_id": "kitchen",
        "name": "Kitchen",
        "status": "active"
      }
    ],
    "created_at": "2026-01-15T10:30:00Z",
    "updated_at": "2026-02-07T10:30:00Z"
  }
}
```

---

### POST /devices
Register a new device.

**Request**:
```json
{
  "device_id": "device_new123",       // From device QR code
  "name": "Basement Controller",
  "location": {
    "name": "Basement",
    "address": "123 Main St, City, State",
    "timezone": "America/New_York"
  }
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "device_id": "device_new123",
    "device_secret": "secret_abc123xyz", // Show once, user enters in device
    "pairing_code": "1234-5678",         // Alternative pairing method
    "pairing_expires_at": "2026-02-07T11:00:00Z"
  },
  "message": "Device registered. Enter the pairing code or secret in your device."
}
```

---

### PUT /devices/{device_id}
Update device configuration.

**Request**:
```json
{
  "name": "Updated Controller Name",
  "location": {
    "name": "New Location",
    "timezone": "America/Los_Angeles"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    // Updated device object
  }
}
```

---

### DELETE /devices/{device_id}
Remove device from account.

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Device removed successfully"
}
```

---

### POST /devices/{device_id}/reboot
Remotely reboot device.

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Reboot command sent to device"
}
```

---

### POST /devices/{device_id}/firmware/update
Trigger OTA firmware update.

**Request**:
```json
{
  "version": "1.3.0"                  // Optional: specific version, or latest
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "current_version": "1.2.3",
    "target_version": "1.3.0",
    "update_status": "initiated",
    "estimated_time": 120              // seconds
  }
}
```

---

## Zone Management Endpoints

### GET /zones
List all zones across all devices.

**Query Parameters**:
- `device_id`: Filter by device (optional)
- `status`: Filter by status (optional): `active` | `inactive` | `error`

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "zone_id": "main",
      "device_id": "device_xyz789",
      "name": "Main Water Line",
      "type": "main",                  // main | zone
      "status": "active",
      "valve": {
        "state": "open",               // open | closed | error
        "type": "motorized",
        "last_operated": "2026-02-07T09:00:00Z"
      },
      "sensors": {
        "flow": {
          "enabled": true,
          "current_rate": 12.5,        // L/min
          "total_today": 450.2         // Liters
        },
        "pressure": {
          "enabled": true,
          "current": 45.2              // PSI
        },
        "temperature": {
          "enabled": false
        },
        "leak_detection": {
          "enabled": true,
          "status": "normal"
        }
      },
      "created_at": "2026-01-15T10:30:00Z"
    }
  ]
}
```

---

### GET /zones/{zone_id}
Get detailed zone information.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zone_id": "kitchen",
    "device_id": "device_xyz789",
    "name": "Kitchen",
    "description": "Kitchen sink and dishwasher",
    "type": "zone",
    "status": "active",
    "valve": {
      "state": "open",
      "type": "motorized",
      "model": "DN15-12V",
      "last_operated": "2026-02-07T09:00:00Z",
      "operation_count": 1247,
      "manual_override": false
    },
    "sensors": {
      "flow": {
        "enabled": true,
        "model": "YF-S201",
        "current_rate": 5.2,
        "total_today": 85.4,
        "average_daily": 120.5,
        "last_reading": "2026-02-07T10:30:00Z"
      },
      "pressure": {
        "enabled": false
      },
      "leak_detection": {
        "enabled": true,
        "sensitivity": "medium",       // low | medium | high
        "threshold": 15.0,             // L/min continuous
        "duration": 600,               // seconds
        "last_alert": null
      }
    },
    "automation": {
      "enabled": true,
      "rules": [
        {
          "rule_id": "rule_123",
          "name": "Night Shutoff",
          "enabled": true
        }
      ]
    },
    "created_at": "2026-01-15T10:30:00Z",
    "updated_at": "2026-02-07T10:30:00Z"
  }
}
```

---

### POST /zones
Create a new zone.

**Request**:
```json
{
  "device_id": "device_xyz789",
  "name": "Garden",
  "description": "Outdoor irrigation",
  "type": "zone",
  "sensors": {
    "flow": true,
    "pressure": false,
    "temperature": true,
    "leak_detection": true
  }
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "zone_id": "garden",
    // Full zone object
  }
}
```

---

### PUT /zones/{zone_id}
Update zone configuration.

**Request**:
```json
{
  "name": "Updated Zone Name",
  "description": "New description",
  "sensors": {
    "leak_detection": {
      "enabled": true,
      "sensitivity": "high",
      "threshold": 10.0,
      "duration": 300
    }
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    // Updated zone object
  }
}
```

---

### DELETE /zones/{zone_id}
Delete a zone.

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Zone deleted successfully"
}
```

---

## Valve Control Endpoints

### POST /zones/{zone_id}/valve/open
Open valve for specified zone.

**Request** (Optional):
```json
{
  "duration": 300,                    // Optional: Auto-close after seconds
  "reason": "Manual operation"        // Optional: For logging
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zone_id": "kitchen",
    "valve_state": "opening",          // opening | open
    "command_id": "cmd_abc123",
    "estimated_completion": "2026-02-07T10:30:10Z"
  }
}
```

**Errors**:
- `400`: Valve already open
- `403`: Zone in manual override mode
- `423`: Zone locked due to leak detection

---

### POST /zones/{zone_id}/valve/close
Close valve for specified zone.

**Request** (Optional):
```json
{
  "reason": "Leak detected"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zone_id": "kitchen",
    "valve_state": "closing",
    "command_id": "cmd_xyz456"
  }
}
```

---

### GET /zones/{zone_id}/valve
Get current valve status.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zone_id": "kitchen",
    "state": "open",
    "manual_override": false,
    "locked": false,
    "last_operated": "2026-02-07T09:00:00Z",
    "last_command": {
      "command_id": "cmd_abc123",
      "action": "open",
      "initiated_by": "user_abc123",
      "timestamp": "2026-02-07T09:00:00Z"
    }
  }
}
```

---

### POST /zones/{zone_id}/valve/toggle
Toggle valve state (open ↔ closed).

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zone_id": "kitchen",
    "previous_state": "open",
    "new_state": "closing",
    "command_id": "cmd_toggle123"
  }
}
```

---

### POST /emergency/shutoff
Emergency shutoff - close ALL valves immediately.

**Request**:
```json
{
  "reason": "Water leak detected",
  "confirmation": true
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zones_affected": ["main", "kitchen", "bathroom", "garden"],
    "command_id": "emergency_abc123",
    "timestamp": "2026-02-07T10:30:00Z"
  },
  "message": "Emergency shutoff initiated for all zones"
}
```

---

## Telemetry & Monitoring Endpoints

### GET /telemetry/current
Get current real-time readings from all sensors.

**Query Parameters**:
- `device_id`: Filter by device (optional)
- `zone_id`: Filter by zone (optional)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "timestamp": "2026-02-07T10:30:00Z",
    "devices": [
      {
        "device_id": "device_xyz789",
        "zones": [
          {
            "zone_id": "main",
            "name": "Main Line",
            "valve_state": "open",
            "flow_rate": 12.5,           // L/min
            "pressure": 45.2,            // PSI
            "temperature": 22.3,         // °C
            "total_volume": 450.2        // Liters (today)
          },
          {
            "zone_id": "kitchen",
            "name": "Kitchen",
            "valve_state": "closed",
            "flow_rate": 0.0,
            "total_volume": 85.4
          }
        ]
      }
    ]
  }
}
```

---

### GET /telemetry/history
Get historical sensor data.

**Query Parameters**:
- `from`: Start timestamp (Unix or ISO 8601)
- `to`: End timestamp
- `zone_id`: Filter by zone (optional)
- `metric`: Specific metric (optional): `flow` | `pressure` | `temperature`
- `interval`: Data aggregation interval (optional): `1m` | `5m` | `1h` | `1d`
- `page`: Page number (default: 1)
- `limit`: Results per page (default: 100, max: 1000)

**Example**:
```
GET /telemetry/history?from=1707321600&to=1707408000&zone_id=kitchen&metric=flow&interval=1h
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "zone_id": "kitchen",
    "metric": "flow",
    "interval": "1h",
    "unit": "L/min",
    "readings": [
      {
        "timestamp": "2026-02-07T08:00:00Z",
        "value": 8.5,
        "min": 0.0,
        "max": 15.2,
        "avg": 8.5
      },
      {
        "timestamp": "2026-02-07T09:00:00Z",
        "value": 12.3,
        "min": 0.0,
        "max": 18.7,
        "avg": 12.3
      }
    ]
  },
  "pagination": {
    "current_page": 1,
    "total_pages": 5,
    "total_items": 24
  }
}
```

---

### GET /telemetry/stats
Get statistical summary for a time period.

**Query Parameters**:
- `from`: Start timestamp
- `to`: End timestamp
- `zone_id`: Filter by zone (optional)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "period": {
      "from": "2026-02-07T00:00:00Z",
      "to": "2026-02-07T23:59:59Z"
    },
    "zones": [
      {
        "zone_id": "kitchen",
        "name": "Kitchen",
        "flow": {
          "total_volume": 120.5,       // Liters
          "peak_rate": 18.7,           // L/min
          "avg_rate": 8.3,
          "duration": 45.2             // minutes (active flow)
        },
        "pressure": {
          "min": 42.0,
          "max": 48.5,
          "avg": 45.2
        },
        "valve_operations": 12
      }
    ],
    "total": {
      "volume": 450.2,
      "cost_estimate": 2.35            // USD (based on user's rate)
    }
  }
}
```

---

## Analytics Endpoints

### GET /analytics/usage/daily
Get daily usage statistics.

**Query Parameters**:
- `date`: Specific date (YYYY-MM-DD) or range
- `zone_id`: Filter by zone (optional)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "date": "2026-02-07",
    "zones": [
      {
        "zone_id": "kitchen",
        "name": "Kitchen",
        "volume": 120.5,
        "peak_hour": "08:00",
        "peak_flow": 18.7,
        "cost": 0.63
      },
      {
        "zone_id": "bathroom",
        "name": "Bathroom",
        "volume": 180.3,
        "peak_hour": "07:00",
        "peak_flow": 22.1,
        "cost": 0.94
      }
    ],
    "total": {
      "volume": 450.2,
      "cost": 2.35,
      "vs_yesterday": {
        "volume_change": -12.3,        // Liters
        "percent_change": -2.7         // %
      },
      "vs_avg": {
        "volume_change": 35.8,
        "percent_change": 8.6
      }
    },
    "hourly_breakdown": [
      {
        "hour": "00:00",
        "volume": 0.0
      },
      {
        "hour": "07:00",
        "volume": 85.3
      },
      {
        "hour": "08:00",
        "volume": 120.5
      }
    ]
  }
}
```

---

### GET /analytics/usage/weekly
Get weekly usage statistics.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "week": "2026-W06",                // ISO week number
    "start_date": "2026-02-03",
    "end_date": "2026-02-09",
    "daily_usage": [
      {
        "date": "2026-02-03",
        "day": "Monday",
        "volume": 425.8,
        "cost": 2.22
      },
      {
        "date": "2026-02-04",
        "day": "Tuesday",
        "volume": 487.3,
        "cost": 2.54
      }
    ],
    "total": {
      "volume": 3150.4,
      "cost": 16.42,
      "avg_daily": 450.1
    },
    "comparison": {
      "vs_last_week": {
        "volume_change": -125.6,
        "percent_change": -3.8
      }
    }
  }
}
```

---

### GET /analytics/usage/monthly
Get monthly usage statistics.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "month": "2026-02",
    "year": 2026,
    "days_elapsed": 7,
    "total_volume": 3150.4,
    "projected_volume": 13500.0,       // Based on current rate
    "projected_cost": 70.38,
    "weekly_breakdown": [
      {
        "week": "2026-W05",
        "volume": 3150.4,
        "cost": 16.42
      }
    ],
    "zone_breakdown": [
      {
        "zone_id": "kitchen",
        "name": "Kitchen",
        "volume": 843.5,
        "percent_of_total": 26.8
      },
      {
        "zone_id": "bathroom",
        "name": "Bathroom",
        "volume": 1261.4,
        "percent_of_total": 40.0
      }
    ],
    "comparison": {
      "vs_last_month": {
        "volume_change": -342.7,
        "percent_change": -9.8
      }
    }
  }
}
```

---

### GET /analytics/cost
Get cost estimation and billing information.

**Query Parameters**:
- `period`: `daily` | `weekly` | `monthly` | `yearly`
- `from`: Start date (optional)
- `to`: End date (optional)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "period": "monthly",
    "date_range": {
      "from": "2026-02-01",
      "to": "2026-02-07"
    },
    "usage": {
      "total_volume": 3150.4,          // Liters
      "total_gallons": 832.3           // Gallons (if imperial)
    },
    "cost": {
      "water": 13.45,                  // USD
      "sewer": 10.23,
      "total": 23.68,
      "currency": "USD"
    },
    "rate_info": {
      "water_rate": 0.00427,           // USD per liter
      "sewer_rate": 0.00325,
      "billing_unit": "liter"
    },
    "projected": {
      "monthly_volume": 13500.0,
      "monthly_cost": 101.48
    },
    "savings": {
      "vs_avg_household": 23.5,        // % saved
      "amount_saved": 31.20            // USD
    }
  }
}
```

---

### GET /analytics/trends
Get usage trends and insights.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "period": "last_30_days",
    "trends": {
      "overall": "decreasing",         // increasing | stable | decreasing
      "change_rate": -3.2              // % per week
    },
    "patterns": [
      {
        "type": "peak_hours",
        "hours": ["07:00-09:00", "18:00-20:00"],
        "description": "Highest usage during morning and evening"
      },
      {
        "type": "weekday_vs_weekend",
        "weekday_avg": 445.2,
        "weekend_avg": 520.7,
        "description": "15% higher usage on weekends"
      }
    ],
    "anomalies": [
      {
        "date": "2026-02-05",
        "type": "high_usage",
        "value": 685.3,
        "expected": 450.0,
        "deviation": 52.3                // %
      }
    ],
    "recommendations": [
      {
        "type": "conservation",
        "title": "Reduce shower time",
        "description": "Average shower uses 95L. Reducing by 2 minutes could save 30L per day.",
        "potential_savings": 900,        // Liters/month
        "potential_cost_savings": 4.69   // USD/month
      }
    ]
  }
}
```

---

## Alerts & Notifications Endpoints

### GET /alerts
List all alerts.

**Query Parameters**:
- `status`: Filter by status: `active` | `acknowledged` | `resolved`
- `severity`: Filter by severity: `info` | `warning` | `critical`
- `type`: Filter by type: `leak` | `high_usage` | `pressure` | `offline`
- `from`: Start date
- `to`: End date
- `page`: Page number
- `limit`: Results per page

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "alert_id": "alert_123",
      "type": "leak_detected",
      "severity": "critical",
      "status": "active",
      "zone_id": "bathroom",
      "zone_name": "Bathroom",
      "title": "Possible leak detected",
      "message": "Continuous flow detected for 15 minutes with no valve operations",
      "details": {
        "flow_rate": 25.8,
        "threshold": 15.0,
        "duration": 900                // seconds
      },
      "actions_taken": [
        "Valves automatically closed",
        "Push notification sent",
        "SMS sent to +1234567890"
      ],
      "created_at": "2026-02-07T10:15:00Z",
      "acknowledged_at": null,
      "acknowledged_by": null,
      "resolved_at": null
    },
    {
      "alert_id": "alert_124",
      "type": "high_usage",
      "severity": "warning",
      "status": "acknowledged",
      "zone_id": "kitchen",
      "zone_name": "Kitchen",
      "title": "High water usage",
      "message": "Daily usage exceeded threshold by 45%",
      "details": {
        "usage": 175.3,
        "threshold": 120.0,
        "percent_over": 46.1
      },
      "created_at": "2026-02-07T08:00:00Z",
      "acknowledged_at": "2026-02-07T09:30:00Z",
      "acknowledged_by": "user_abc123"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 3,
    "total_items": 47
  }
}
```

---

### GET /alerts/{alert_id}
Get detailed alert information.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "alert_id": "alert_123",
    "type": "leak_detected",
    "severity": "critical",
    "status": "active",
    "zone_id": "bathroom",
    "zone_name": "Bathroom",
    "device_id": "device_xyz789",
    "title": "Possible leak detected",
    "message": "Continuous flow detected for 15 minutes with no valve operations",
    "details": {
      "flow_rate": 25.8,
      "threshold": 15.0,
      "duration": 900,
      "estimated_water_loss": 387.0    // Liters
    },
    "actions_taken": [
      {
        "action": "close_valve",
        "zone_id": "bathroom",
        "timestamp": "2026-02-07T10:15:05Z",
        "status": "completed"
      },
      {
        "action": "send_notification",
        "type": "push",
        "timestamp": "2026-02-07T10:15:06Z",
        "status": "sent"
      }
    ],
    "timeline": [
      {
        "timestamp": "2026-02-07T10:00:00Z",
        "event": "Flow started"
      },
      {
        "timestamp": "2026-02-07T10:15:00Z",
        "event": "Leak detected (15 min continuous)"
      },
      {
        "timestamp": "2026-02-07T10:15:05Z",
        "event": "Valve closed automatically"
      }
    ],
    "created_at": "2026-02-07T10:15:00Z",
    "updated_at": "2026-02-07T10:15:06Z"
  }
}
```

---

### PUT /alerts/{alert_id}/acknowledge
Acknowledge an alert.

**Request**:
```json
{
  "note": "Checked - was filling bathtub, no leak"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "alert_id": "alert_123",
    "status": "acknowledged",
    "acknowledged_by": "user_abc123",
    "acknowledged_at": "2026-02-07T10:30:00Z",
    "note": "Checked - was filling bathtub, no leak"
  }
}
```

---

### PUT /alerts/{alert_id}/resolve
Mark alert as resolved.

**Request**:
```json
{
  "resolution": "Fixed leaking faucet",
  "actions_taken": "Replaced washer in kitchen faucet"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "alert_id": "alert_123",
    "status": "resolved",
    "resolved_by": "user_abc123",
    "resolved_at": "2026-02-07T11:00:00Z",
    "resolution": "Fixed leaking faucet"
  }
}
```

---

### DELETE /alerts/{alert_id}
Dismiss/delete an alert.

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Alert dismissed"
}
```

---

### GET /alerts/settings
Get alert notification settings.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "channels": {
      "push": {
        "enabled": true,
        "device_tokens": ["token1", "token2"]
      },
      "email": {
        "enabled": true,
        "address": "user@example.com"
      },
      "sms": {
        "enabled": false,
        "phone": "+1234567890"
      }
    },
    "alert_types": {
      "leak_detected": {
        "enabled": true,
        "channels": ["push", "email", "sms"],
        "severity": "critical"
      },
      "high_usage": {
        "enabled": true,
        "channels": ["push"],
        "threshold": 150,              // % of average
        "severity": "warning"
      },
      "low_pressure": {
        "enabled": true,
        "channels": ["push", "email"],
        "threshold": 20,               // PSI
        "severity": "warning"
      },
      "device_offline": {
        "enabled": true,
        "channels": ["push", "email"],
        "delay": 300,                  // seconds before alerting
        "severity": "warning"
      }
    },
    "quiet_hours": {
      "enabled": false,
      "start": "22:00",
      "end": "08:00",
      "timezone": "America/New_York",
      "allow_critical": true           // Allow critical alerts during quiet hours
    }
  }
}
```

---

### PUT /alerts/settings
Update alert notification settings.

**Request**:
```json
{
  "channels": {
    "sms": {
      "enabled": true,
      "phone": "+1234567890"
    }
  },
  "alert_types": {
    "high_usage": {
      "enabled": true,
      "threshold": 120
    }
  },
  "quiet_hours": {
    "enabled": true,
    "start": "23:00",
    "end": "07:00"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    // Updated settings
  }
}
```

---

## Automation Endpoints

### GET /automations
List all automation rules.

**Response** (200 OK):
```json
{
  "success": true,
  "data": [
    {
      "automation_id": "auto_123",
      "name": "Night Shutoff",
      "description": "Close all valves at night",
      "enabled": true,
      "trigger": {
        "type": "schedule",
        "schedule": "0 23 * * *"       // Cron format: 11 PM daily
      },
      "conditions": [],
      "actions": [
        {
          "type": "close_valve",
          "zone_id": "all"
        }
      ],
      "last_triggered": "2026-02-06T23:00:00Z",
      "created_at": "2026-01-20T10:00:00Z"
    },
    {
      "automation_id": "auto_124",
      "name": "Auto Leak Shutoff",
      "description": "Close valve on leak detection",
      "enabled": true,
      "trigger": {
        "type": "event",
        "event": "leak_detected"
      },
      "conditions": [
        {
          "field": "flow_rate",
          "operator": "greater_than",
          "value": 15.0,
          "duration": 600
        }
      ],
      "actions": [
        {
          "type": "close_valve",
          "zone_id": "trigger_zone"    // Close the zone that triggered
        },
        {
          "type": "send_notification",
          "channels": ["push", "sms"],
          "message": "Leak detected, valve closed"
        }
      ],
      "last_triggered": null
    }
  ]
}
```

---

### GET /automations/{automation_id}
Get detailed automation rule.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "automation_id": "auto_125",
    "name": "Garden Watering Schedule",
    "description": "Water garden on schedule",
    "enabled": true,
    "trigger": {
      "type": "schedule",
      "schedule": "0 6,18 * * *"       // 6 AM and 6 PM daily
    },
    "conditions": [
      {
        "field": "weather",
        "operator": "not_equals",
        "value": "rain"                // Don't water if raining
      }
    ],
    "actions": [
      {
        "type": "open_valve",
        "zone_id": "garden",
        "duration": 1800               // 30 minutes
      }
    ],
    "history": [
      {
        "timestamp": "2026-02-07T06:00:00Z",
        "status": "executed",
        "duration": 1800
      },
      {
        "timestamp": "2026-02-06T18:00:00Z",
        "status": "skipped",
        "reason": "Condition not met: raining"
      }
    ],
    "statistics": {
      "total_executions": 42,
      "successful": 38,
      "skipped": 4,
      "failed": 0
    },
    "created_at": "2026-01-15T10:00:00Z",
    "updated_at": "2026-02-01T14:30:00Z"
  }
}
```

---

### POST /automations
Create new automation rule.

**Request**:
```json
{
  "name": "Vacation Mode",
  "description": "Close all valves when away",
  "enabled": true,
  "trigger": {
    "type": "manual"                   // manual | schedule | event
  },
  "actions": [
    {
      "type": "close_valve",
      "zone_id": "all"
    },
    {
      "type": "send_notification",
      "message": "Vacation mode activated - all valves closed"
    }
  ]
}
```

**Trigger Types**:
- `manual`: User-triggered
- `schedule`: Time-based (cron format)
- `event`: Event-triggered (leak_detected, high_usage, etc.)

**Action Types**:
- `open_valve`: Open specific or all valves
- `close_valve`: Close specific or all valves
- `send_notification`: Send alert
- `set_threshold`: Adjust monitoring thresholds

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "automation_id": "auto_new123",
    // Full automation object
  }
}
```

---

### PUT /automations/{automation_id}
Update automation rule.

**Request**:
```json
{
  "name": "Updated Name",
  "enabled": false,
  "trigger": {
    "schedule": "0 7,19 * * *"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    // Updated automation object
  }
}
```

---

### DELETE /automations/{automation_id}
Delete automation rule.

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Automation deleted"
}
```

---

### POST /automations/{automation_id}/execute
Manually trigger an automation.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "automation_id": "auto_123",
    "execution_id": "exec_xyz789",
    "status": "executing",
    "started_at": "2026-02-07T10:30:00Z"
  }
}
```

---

## System Endpoints

### GET /system/health
System health check.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "status": "healthy",               // healthy | degraded | down
    "version": "1.0.0",
    "uptime": 2592000,                 // seconds
    "timestamp": "2026-02-07T10:30:00Z",
    "services": {
      "api": "healthy",
      "database": "healthy",
      "mqtt": "healthy",
      "cache": "healthy"
    },
    "metrics": {
      "requests_per_second": 42.5,
      "avg_response_time": 85,         // ms
      "error_rate": 0.02               // %
    }
  }
}
```

---

### GET /system/version
Get API version information.

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "api_version": "1.0.0",
    "release_date": "2026-01-15",
    "changelog_url": "https://docs.watercontrol.com/changelog",
    "deprecations": [],
    "supported_versions": ["1.0"]
  }
}
```

---

### POST /system/feedback
Submit user feedback.

**Request**:
```json
{
  "type": "bug",                       // bug | feature | other
  "subject": "Valve status not updating",
  "message": "The valve status in the app doesn't match the actual state",
  "device_id": "device_xyz789",
  "attachments": [
    "data:image/png;base64,..."
  ]
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "ticket_id": "TICKET-12345",
    "status": "submitted"
  },
  "message": "Thank you for your feedback"
}
```

---

## 6. WebSocket API

### 6.1 Connection

**WebSocket URL**: `wss://api.watercontrol.com/v1/ws`

**Authentication**:
```javascript
// Send auth message immediately after connection
{
  "type": "auth",
  "token": "your_access_token"
}

// Server responds:
{
  "type": "auth_success",
  "message": "Authenticated successfully"
}
```

### 6.2 Message Format

**Client → Server**:
```json
{
  "type": "subscribe",
  "channels": ["telemetry", "alerts", "valve_status"]
}
```

**Server → Client**:
```json
{
  "type": "telemetry_update",
  "data": {
    "zone_id": "kitchen",
    "flow_rate": 12.5,
    "timestamp": "2026-02-07T10:30:00Z"
  }
}
```

### 6.3 Subscription Channels

Available channels:
- `telemetry`: Real-time sensor data
- `alerts`: Alert notifications
- `valve_status`: Valve state changes
- `device_status`: Device online/offline events

### 6.4 Example Messages

**Telemetry Update**:
```json
{
  "type": "telemetry_update",
  "data": {
    "device_id": "device_xyz789",
    "zone_id": "main",
    "flow_rate": 12.5,
    "pressure": 45.2,
    "timestamp": "2026-02-07T10:30:15Z"
  }
}
```

**Alert Notification**:
```json
{
  "type": "alert",
  "data": {
    "alert_id": "alert_new123",
    "type": "leak_detected",
    "severity": "critical",
    "zone_id": "bathroom",
    "message": "Possible leak detected",
    "timestamp": "2026-02-07T10:30:20Z"
  }
}
```

**Valve Status Change**:
```json
{
  "type": "valve_status",
  "data": {
    "zone_id": "kitchen",
    "state": "closed",
    "previous_state": "open",
    "timestamp": "2026-02-07T10:30:25Z"
  }
}
```

---

## 7. MQTT API

### 7.1 Connection

**MQTT Broker**: `mqtt.watercontrol.com:8883` (TLS)

**Authentication**:
- Client ID: `device_{device_id}`
- Username: `device_id`
- Password: HMAC-SHA256(device_secret, timestamp)

### 7.2 Topic Structure

See System Architecture document for complete topic hierarchy.

**Key Topics**:
- `home/{home_id}/devices/{device_id}/telemetry` (publish)
- `home/{home_id}/devices/{device_id}/commands` (subscribe)
- `home/{home_id}/zones/{zone_id}/valve` (subscribe/publish)
- `home/{home_id}/alerts/leak` (publish)

### 7.3 Message Examples

**Telemetry** (Device → Cloud):
```json
{
  "timestamp": 1707321600,
  "zone_id": "kitchen",
  "flow_rate": 12.5,
  "pressure": 45.2,
  "valve_state": "open"
}
```

**Command** (Cloud → Device):
```json
{
  "command": "valve_control",
  "zone_id": "kitchen",
  "action": "close",
  "timestamp": 1707321610
}
```

---

## 8. Error Handling

### 8.1 Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ],
    "request_id": "req_abc123"
  },
  "timestamp": 1707321600
}
```

### 8.2 HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 204 | No Content | Successful, no response body |
| 400 | Bad Request | Invalid input/validation error |
| 401 | Unauthorized | Missing or invalid auth token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource conflict (e.g., duplicate) |
| 422 | Unprocessable Entity | Semantic errors |
| 423 | Locked | Resource locked (e.g., valve in manual mode) |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |
| 502 | Bad Gateway | Upstream service error |
| 503 | Service Unavailable | Service temporarily down |

### 8.3 Common Error Codes

| Code | HTTP | Description |
|------|------|-------------|
| `VALIDATION_ERROR` | 400 | Input validation failed |
| `AUTHENTICATION_FAILED` | 401 | Invalid credentials |
| `TOKEN_EXPIRED` | 401 | Access token expired |
| `INSUFFICIENT_PERMISSIONS` | 403 | User lacks permission |
| `RESOURCE_NOT_FOUND` | 404 | Resource doesn't exist |
| `DEVICE_OFFLINE` | 422 | Device not connected |
| `VALVE_ERROR` | 422 | Valve operation failed |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal error |

### 8.4 Error Examples

**Validation Error**:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input parameters",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      },
      {
        "field": "password",
        "message": "Password must be at least 8 characters"
      }
    ]
  }
}
```

**Device Offline**:
```json
{
  "success": false,
  "error": {
    "code": "DEVICE_OFFLINE",
    "message": "Cannot execute command: device is offline",
    "details": {
      "device_id": "device_xyz789",
      "last_seen": "2026-02-07T09:00:00Z"
    }
  }
}
```

---

## 9. Rate Limiting

### 9.1 Rate Limits

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| Authentication | 10 requests | 15 minutes |
| Read (GET) | 1000 requests | 1 hour |
| Write (POST/PUT/DELETE) | 100 requests | 1 hour |
| Telemetry | 10000 requests | 1 hour |
| WebSocket | 1 connection | Per user |

### 9.2 Rate Limit Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1707325200
```

### 9.3 Rate Limit Exceeded Response

```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 42 seconds.",
    "details": {
      "limit": 100,
      "remaining": 0,
      "reset_at": "2026-02-07T11:00:00Z"
    }
  }
}
```

---

## 10. Webhooks

### 10.1 Webhook Configuration

**Configure via API**:
```bash
POST /api/v1/webhooks
{
  "url": "https://your-server.com/webhook",
  "events": ["leak_detected", "high_usage", "device_offline"],
  "secret": "your_webhook_secret"
}
```

### 10.2 Webhook Payload

```json
{
  "event": "leak_detected",
  "timestamp": "2026-02-07T10:30:00Z",
  "data": {
    "alert_id": "alert_123",
    "zone_id": "bathroom",
    "severity": "critical",
    "flow_rate": 25.8,
    "details": {
      // Event-specific data
    }
  },
  "signature": "sha256=abc123..."
}
```

### 10.3 Signature Verification

```javascript
const crypto = require('crypto');

function verifyWebhook(payload, signature, secret) {
  const hmac = crypto.createHmac('sha256', secret);
  const digest = 'sha256=' + hmac.update(payload).digest('hex');
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(digest)
  );
}
```

---

## 11. SDK Examples

### 11.1 JavaScript/Node.js

```javascript
const WaterControlAPI = require('watercontrol-api');

const client = new WaterControlAPI({
  apiKey: 'your_access_token',
  baseURL: 'https://api.watercontrol.com/v1'
});

// Get devices
const devices = await client.devices.list();

// Control valve
await client.zones.valve.close('kitchen');

// Get telemetry
const telemetry = await client.telemetry.current({
  zone_id: 'kitchen'
});

// WebSocket connection
const ws = client.websocket.connect();
ws.subscribe(['telemetry', 'alerts']);
ws.on('telemetry_update', (data) => {
  console.log('Flow rate:', data.flow_rate);
});
```

### 11.2 Python

```python
from watercontrol import WaterControlClient

client = WaterControlClient(
    api_key='your_access_token',
    base_url='https://api.watercontrol.com/v1'
)

# Get devices
devices = client.devices.list()

# Control valve
client.zones.valve.close('kitchen')

# Get telemetry
telemetry = client.telemetry.current(zone_id='kitchen')

# Async/await support
import asyncio

async def monitor():
    async with client.websocket() as ws:
        await ws.subscribe(['telemetry'])
        async for message in ws:
            print(f"Flow rate: {message.data.flow_rate}")

asyncio.run(monitor())
```

### 11.3 cURL Examples

**Login**:
```bash
curl -X POST https://api.watercontrol.com/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"pass123"}'
```

**Get Devices**:
```bash
curl -X GET https://api.watercontrol.com/v1/devices \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Close Valve**:
```bash
curl -X POST https://api.watercontrol.com/v1/zones/kitchen/valve/close \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"reason":"Manual close"}'
```

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| Zone | A specific area or water outlet (e.g., kitchen, bathroom) |
| Valve | Motorized control device that opens/closes water flow |
| Telemetry | Real-time sensor data (flow, pressure, temperature) |
| Automation | Rule-based automatic actions |
| JWT | JSON Web Token - authentication method |
| MQTT | Message protocol for device communication |
| OTA | Over-The-Air firmware update |

---

## Appendix B: Support

**Documentation**: https://docs.watercontrol.com  
**API Status**: https://status.watercontrol.com  
**Support Email**: api-support@watercontrol.com  
**Developer Forum**: https://community.watercontrol.com

---

*API Documentation Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System*
