# Smart Home Water Management System
## Mobile App Specification

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [App Overview](#2-app-overview)
3. [User Personas & Journeys](#3-user-personas--journeys)
4. [Information Architecture](#4-information-architecture)
5. [Screen Specifications](#5-screen-specifications)
6. [UI/UX Design Guidelines](#6-uiux-design-guidelines)
7. [User Flows](#7-user-flows)
8. [Features & Functionality](#8-features--functionality)
9. [Notifications](#9-notifications)
10. [Accessibility](#10-accessibility)
11. [Technical Requirements](#11-technical-requirements)
12. [Development Phases](#12-development-phases)

---

## 1. Introduction

### 1.1 Overview
This document specifies the mobile application for the Water Management System, available on iOS and Android platforms.

**App Purpose**:
Monitor and control home water usage, detect leaks, receive alerts, and optimize water consumption.

**Target Platforms**:
- iOS 14.0+
- Android 8.0+ (API level 26+)

**Development Approach**: 
- **React Native** (recommended) - Single codebase, faster development
- **Alternative**: Native (Swift + Kotlin) - Better performance

### 1.2 Key Features Summary

✅ Real-time water usage monitoring  
✅ Remote valve control  
✅ Leak detection and alerts  
✅ Usage analytics and insights  
✅ Automation scheduling  
✅ Cost tracking  
✅ Multi-zone management  
✅ Push notifications  
✅ Offline mode support  

---

## 2. App Overview

### 2.1 App Structure

```
┌─────────────────────────────────────────┐
│         Navigation Structure            │
├─────────────────────────────────────────┤
│                                         │
│  Tab Bar Navigation (Bottom)            │
│  ┌──────┬──────┬──────┬──────┬──────┐ │
│  │ Home │Zones │Stats │Alerts│More  │ │
│  └──────┴──────┴──────┴──────┴──────┘ │
│                                         │
│  Stack Navigation (Per Tab)             │
│  Home → Zone Detail → Valve Control     │
│  Stats → Daily → Weekly → Monthly       │
│  Alerts → Alert Detail → Resolution     │
│                                         │
└─────────────────────────────────────────┘
```

### 2.2 Main Tabs

| Tab | Icon | Purpose | Badge |
|-----|------|---------|-------|
| **Home** | 🏠 | Dashboard, quick controls | - |
| **Zones** | 💧 | Zone management | - |
| **Stats** | 📊 | Usage analytics | - |
| **Alerts** | 🔔 | Notifications & alerts | Count |
| **More** | ⋯ | Settings, profile, help | - |

### 2.3 Color Scheme

**Primary Colors**:
- Primary Blue: `#2196F3` (Water theme)
- Success Green: `#4CAF50`
- Warning Orange: `#FF9800`
- Error Red: `#F44336`
- Background: `#F5F5F5` (Light), `#121212` (Dark)

**Semantic Colors**:
- Valve Open: `#4CAF50` (Green)
- Valve Closed: `#9E9E9E` (Gray)
- Leak Alert: `#F44336` (Red)
- High Usage: `#FF9800` (Orange)

---

## 3. User Personas & Journeys

### 3.1 Primary Personas

**Persona 1: Sarah - Busy Homeowner**
- Age: 35
- Goal: Monitor water usage while away from home
- Pain Points: Worried about leaks, wants to reduce bills
- Tech Savvy: Medium
- Key Features: Alerts, remote control, usage tracking

**Persona 2: Mike - Property Manager**
- Age: 42
- Goal: Manage multiple properties efficiently
- Pain Points: Wants to catch issues early, reduce maintenance calls
- Tech Savvy: High
- Key Features: Multi-property view, automation, detailed analytics

**Persona 3: Emily - Eco-Conscious User**
- Age: 28
- Goal: Reduce water waste and environmental impact
- Pain Points: Wants insights on conservation
- Tech Savvy: High
- Key Features: Usage analytics, conservation tips, comparisons

### 3.2 User Journey Maps

**Journey 1: First-Time Setup**
```
1. Download app → 2. Create account → 3. Verify email → 
4. Pair device → 5. Configure zones → 6. Set preferences → 
7. Enable notifications → 8. View dashboard
```

**Journey 2: Daily Monitoring**
```
1. Open app → 2. View dashboard → 3. Check current usage → 
4. Review alerts → 5. Close app
```

**Journey 3: Leak Detection Response**
```
1. Receive push notification → 2. Open app → 3. View alert details → 
4. Check zone status → 5. Close valve remotely → 6. Acknowledge alert
```

---

## 4. Information Architecture

### 4.1 App Sitemap

```
Root
│
├─── Splash Screen
│
├─── Onboarding (First Launch)
│    ├── Welcome
│    ├── Features Tour
│    └── Sign Up / Login
│
├─── Authentication
│    ├── Login
│    ├── Sign Up
│    ├── Forgot Password
│    └── Email Verification
│
├─── Main App (Tabs)
│    │
│    ├─── Home Tab
│    │    ├── Dashboard
│    │    ├── Device Detail
│    │    └── Zone Quick Control
│    │
│    ├─── Zones Tab
│    │    ├── Zones List
│    │    ├── Zone Detail
│    │    ├── Valve Control
│    │    └── Zone Settings
│    │
│    ├─── Stats Tab
│    │    ├── Usage Overview
│    │    ├── Daily Stats
│    │    ├── Weekly Stats
│    │    ├── Monthly Stats
│    │    └── Cost Calculator
│    │
│    ├─── Alerts Tab
│    │    ├── Alerts List
│    │    ├── Alert Detail
│    │    └── Alert Settings
│    │
│    └─── More Tab
│         ├── Profile
│         ├── Devices
│         ├── Automation
│         ├── Settings
│         ├── Help & Support
│         └── About
│
└─── Modal Screens
     ├── Add Device
     ├── Add Zone
     ├── Create Automation
     ├── Emergency Shutoff
     └── Feedback
```

---

## 5. Screen Specifications

### 5.1 Splash Screen

**Purpose**: Brand introduction during app load

**Design**:
```
┌─────────────────────────┐
│                         │
│                         │
│         [LOGO]          │
│                         │
│     Water Control       │
│                         │
│    [Loading Spinner]    │
│                         │
│                         │
└─────────────────────────┘
```

**Elements**:
- App logo (centered)
- App name
- Loading indicator
- Version number (bottom)

**Behavior**:
- Display for 1-2 seconds
- Check authentication status
- Navigate to Login or Dashboard

---

### 5.2 Login Screen

**Purpose**: User authentication

**Design**:
```
┌─────────────────────────┐
│      [App Logo]         │
│                         │
│   Welcome Back          │
│                         │
│  [Email Input]          │
│  [Password Input]       │
│                         │
│  [Forgot Password?]     │
│                         │
│  [LOGIN BUTTON]         │
│                         │
│  Don't have account?    │
│      [Sign Up]          │
│                         │
│  ─── OR ───             │
│                         │
│  [Sign in with Google]  │
│  [Sign in with Apple]   │
└─────────────────────────┘
```

**Elements**:
- Email input field (with validation)
- Password input field (with show/hide toggle)
- "Forgot Password" link
- Primary "Login" button
- "Sign Up" link
- Social login options (optional)

**Validation**:
- Email format check
- Password minimum length (8 characters)
- Error messages below fields
- Disable login button until valid

**States**:
- Default
- Typing (focus state)
- Loading (during authentication)
- Error (invalid credentials)

---

### 5.3 Dashboard (Home Tab)

**Purpose**: At-a-glance overview of water system

**Design**:
```
┌─────────────────────────────────┐
│ ☰  Dashboard        👤  [Bell]  │
├─────────────────────────────────┤
│                                 │
│  Good Morning, Sarah! 👋        │
│  Your home is using water       │
│                                 │
│ ┌─────────────────────────────┐ │
│ │   Current Flow Rate         │ │
│ │        12.5 L/min           │ │
│ │   [Live indicator wave]     │ │
│ │   Main Line: OPEN           │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌───────┬───────┬───────┐      │
│ │ Today │ Week  │ Month │      │
│ │ 450 L │ 3.2k L│ 13.5k │      │
│ │ $2.35 │ $16.70│ $70.38│      │
│ └───────┴───────┴───────┘      │
│                                 │
│  Quick Controls                 │
│ ┌──────────┐ ┌──────────┐     │
│ │ Kitchen  │ │ Bathroom │     │
│ │   OPEN   │ │  CLOSED  │     │
│ │ 5.2 L/min│ │ 0.0 L/min│     │
│ └──────────┘ └──────────┘     │
│                                 │
│ ┌──────────┐ ┌──────────┐     │
│ │ Garden   │ │ Utility  │     │
│ │  CLOSED  │ │   OPEN   │     │
│ └──────────┘ └──────────┘     │
│                                 │
│  Recent Activity                │
│  • Kitchen valve closed  2h ago │
│  • Daily usage +5% from avg     │
│  • System check completed  ✓    │
│                                 │
└─────────────────────────────────┘
```

**Components**:

1. **Header**
   - Hamburger menu (left)
   - Title: "Dashboard"
   - Profile icon (right)
   - Notification bell with badge

2. **Greeting Card**
   - Personalized greeting
   - System status summary
   - Time-based messages

3. **Current Flow Widget**
   - Large display of current flow rate
   - Animated water wave indicator
   - Main line valve status
   - Color-coded (green = flowing, gray = stopped)

4. **Usage Summary Cards**
   - Three cards: Today, This Week, This Month
   - Volume in liters/gallons
   - Estimated cost
   - Tap to see details

5. **Quick Controls Grid**
   - 2x2 grid of zone cards
   - Zone name
   - Current valve state (OPEN/CLOSED)
   - Current flow rate
   - Tap to toggle valve
   - Long press for zone details

6. **Recent Activity Feed**
   - Chronological list of events
   - Icons for different event types
   - Timestamp (relative: "2h ago")
   - Tap to see details

**Interactions**:
- Pull to refresh
- Tap zone card → Open zone detail
- Tap usage card → Open stats for that period
- Swipe activity items to dismiss

---

### 5.4 Zones Screen (Zones Tab)

**Purpose**: Manage all water zones

**Design**:
```
┌─────────────────────────────────┐
│    Zones              [+ Add]   │
├─────────────────────────────────┤
│                                 │
│  ┌────────────────────────────┐│
│  │ 💧 Main Water Line         ││
│  │    OPEN    •    12.5 L/min ││
│  │    Pressure: 45.2 PSI      ││
│  │    Today: 450 L            ││
│  │    [CLOSE VALVE]           ││
│  └────────────────────────────┘│
│                                 │
│  ┌────────────────────────────┐│
│  │ 🍽️  Kitchen                ││
│  │    OPEN    •    5.2 L/min  ││
│  │    Today: 85 L             ││
│  │    [CLOSE VALVE]           ││
│  └────────────────────────────┘│
│                                 │
│  ┌────────────────────────────┐│
│  │ 🚿 Bathroom                ││
│  │    CLOSED  •    0.0 L/min  ││
│  │    Today: 180 L            ││
│  │    [OPEN VALVE]            ││
│  └────────────────────────────┘│
│                                 │
│  ┌────────────────────────────┐│
│  │ 🌱 Garden                  ││
│  │    CLOSED  •    0.0 L/min  ││
│  │    Today: 0 L              ││
│  │    [OPEN VALVE]            ││
│  │    ⏰ Auto-water at 6 PM   ││
│  └────────────────────────────┘│
│                                 │
└─────────────────────────────────┘
```

**Components**:

1. **Header**
   - Title: "Zones"
   - Add button (+) to create new zone

2. **Zone Cards** (List)
   - Zone icon (emoji or custom)
   - Zone name (editable)
   - Valve state badge (OPEN/CLOSED)
   - Live flow rate
   - Current pressure (if available)
   - Today's usage
   - Primary action button (OPEN/CLOSE VALVE)
   - Automation indicator (if scheduled)

3. **Card States**:
   - **Default**: Gray border
   - **Active Flow**: Blue border, pulsing
   - **Leak Warning**: Red border
   - **Offline**: Grayed out

**Interactions**:
- Tap card → Open zone detail view
- Tap valve button → Toggle valve with confirmation
- Swipe card left → Quick actions (Settings, Disable, Delete)
- Long press → Reorder zones

---

### 5.5 Zone Detail Screen

**Purpose**: Detailed zone information and controls

**Design**:
```
┌─────────────────────────────────┐
│ ← Kitchen                    ⋮  │
├─────────────────────────────────┤
│                                 │
│     [Large Valve Icon]          │
│         OPEN                    │
│                                 │
│  ┌───────────────────────────┐ │
│  │  [CLOSE VALVE BUTTON]     │ │
│  └───────────────────────────┘ │
│                                 │
│  Current Status                 │
│  ├─ Flow Rate: 5.2 L/min       │
│  ├─ Pressure: 45 PSI           │
│  ├─ Temperature: 22°C          │
│  └─ Last Operated: 2h ago      │
│                                 │
│  Today's Usage                  │
│  [Bar Chart - Hourly]           │
│  Total: 85 L ($0.45)            │
│                                 │
│  This Week                      │
│  [Line Chart - Daily Trend]     │
│  Total: 595 L ($3.10)           │
│                                 │
│  Automation                     │
│  └─ Schedule watering at 6 PM   │
│     [Edit Schedule]             │
│                                 │
│  Settings                       │
│  ├─ Leak Detection: ON          │
│  ├─ Threshold: 15 L/min         │
│  └─ Auto-shutoff: ON            │
│     [Edit Settings]             │
│                                 │
└─────────────────────────────────┘
```

**Components**:

1. **Header**
   - Back button
   - Zone name
   - Menu (⋮) → Edit, Disable, Delete

2. **Valve Control Section**
   - Large visual valve icon (animated)
   - Current state (OPEN/CLOSED)
   - Primary action button
   - Loading state during operation

3. **Status Indicators**
   - Flow rate (real-time)
   - Pressure (if available)
   - Temperature (if available)
   - Last operation timestamp

4. **Usage Charts**
   - Today: Hourly bar chart
   - This Week: Daily line chart
   - Total volume and cost

5. **Automation Section**
   - Active schedules
   - Quick enable/disable toggle
   - Edit button

6. **Settings Section**
   - Leak detection on/off
   - Threshold values
   - Auto-shutoff settings
   - Edit button

**Interactions**:
- Tap valve button → Confirmation dialog → Toggle
- Pull down to refresh
- Tap charts → Expand to full stats view
- Tap automation → Edit automation rules
- Tap settings → Edit zone settings

---

### 5.6 Stats Screen (Stats Tab)

**Purpose**: Usage analytics and insights

**Design**:
```
┌─────────────────────────────────┐
│        Statistics               │
├─────────────────────────────────┤
│                                 │
│  ┌─────┬─────┬─────┬─────┐    │
│  │Today│Week │Month│Year │    │
│  └─────┴─────┴─────┴─────┘    │
│                                 │
│  Total Usage: 450 L             │
│  Cost: $2.35                    │
│  vs Yesterday: -12% ↓           │
│                                 │
│  [Usage Chart - Hourly]         │
│  ▁▃▅▇█▇▅▃▁  [Peak: 8 AM]       │
│                                 │
│  Zone Breakdown                 │
│  ┌──────────────────┐          │
│  │ Kitchen     40%  │          │
│  │ ████████         │          │
│  │ 180 L            │          │
│  └──────────────────┘          │
│  ┌──────────────────┐          │
│  │ Bathroom    35%  │          │
│  │ ███████          │          │
│  │ 157 L            │          │
│  └──────────────────┘          │
│  ┌──────────────────┐          │
│  │ Main Line   25%  │          │
│  │ █████            │          │
│  │ 113 L            │          │
│  └──────────────────┘          │
│                                 │
│  Insights & Tips 💡             │
│  • Peak usage at 8 AM           │
│  • 15% below average            │
│  • Saved $12 this month         │
│  • Tip: Reduce shower time      │
│                                 │
│  [Export Report]                │
│                                 │
└─────────────────────────────────┘
```

**Components**:

1. **Period Selector**
   - Tabs: Today, Week, Month, Year
   - Smooth transition between views

2. **Summary Cards**
   - Total usage (volume)
   - Total cost (estimated)
   - Comparison with previous period
   - Trend indicator (↑↓)

3. **Main Chart**
   - Today: Hourly bar chart
   - Week: Daily line chart
   - Month: Daily line chart
   - Year: Monthly bar chart
   - Interactive (tap data points for details)

4. **Zone Breakdown**
   - Horizontal progress bars
   - Percentage of total
   - Absolute volume
   - Color-coded by zone
   - Tap to filter chart

5. **Insights Section**
   - AI-generated insights
   - Peak usage times
   - Comparisons (avg household)
   - Conservation tips
   - Savings achieved

6. **Export Button**
   - Generate PDF/CSV report
   - Email or share

**Interactions**:
- Swipe tabs to change period
- Tap chart bars → Show exact values
- Tap zone bar → Filter chart to that zone
- Pinch to zoom on charts
- Pull to refresh data

---

### 5.7 Alerts Screen (Alerts Tab)

**Purpose**: View and manage notifications

**Design**:
```
┌─────────────────────────────────┐
│  Alerts (3)          [Settings] │
├─────────────────────────────────┤
│                                 │
│  ┌─────────────────────────────┐│
│  │ 🚨 CRITICAL                 ││
│  │ Leak Detected - Bathroom    ││
│  │ 25.8 L/min continuous flow  ││
│  │ 15 minutes ago              ││
│  │ Valve auto-closed           ││
│  │ [View Details] [Acknowledge]││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ ⚠️  WARNING                 ││
│  │ High Usage - Kitchen        ││
│  │ 45% above average           ││
│  │ 2 hours ago                 ││
│  │ [View Details] [Dismiss]    ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ ℹ️  INFO                    ││
│  │ Device Reconnected          ││
│  │ Main Controller back online ││
│  │ 3 hours ago                 ││
│  │ [Dismiss]                   ││
│  └─────────────────────────────┘│
│                                 │
│  ───── Earlier ─────            │
│                                 │
│  ┌─────────────────────────────┐│
│  │ ✓ Low Pressure - Resolved   ││
│  │ Yesterday at 2:30 PM        ││
│  └─────────────────────────────┘│
│                                 │
└─────────────────────────────────┘
```

**Components**:

1. **Header**
   - Title with badge count
   - Settings icon → Alert preferences

2. **Alert Cards** (List)
   - Severity icon and color
   - Alert type
   - Brief description
   - Timestamp (relative)
   - Actions taken (if any)
   - Action buttons

3. **Alert Priorities**:
   - **Critical** (Red): Leaks, system errors
   - **Warning** (Orange): High usage, pressure issues
   - **Info** (Blue): Device status, updates

4. **Alert States**:
   - Active (bold, colored)
   - Acknowledged (dimmed)
   - Resolved (grayed, checkmark)

5. **Section Headers**:
   - Today
   - Yesterday
   - Earlier
   - This Week

**Interactions**:
- Tap alert → View full details
- Swipe right → Acknowledge
- Swipe left → Dismiss
- Pull to refresh
- Filter by severity (top menu)

---

### 5.8 Alert Detail Screen

**Purpose**: Full alert information and resolution

**Design**:
```
┌─────────────────────────────────┐
│ ← Leak Detected              ⋮  │
├─────────────────────────────────┤
│                                 │
│  🚨 CRITICAL ALERT              │
│                                 │
│  Leak Detected                  │
│  Zone: Bathroom                 │
│  Detected: Feb 7, 2026 10:15 AM │
│                                 │
│  Description                    │
│  Continuous water flow detected │
│  for 15 minutes with no valve   │
│  operations.                    │
│                                 │
│  Details                        │
│  ├─ Flow Rate: 25.8 L/min      │
│  ├─ Threshold: 15 L/min        │
│  ├─ Duration: 900 seconds      │
│  └─ Estimated Loss: 387 L      │
│                                 │
│  Actions Taken                  │
│  ✓ Bathroom valve closed        │
│     at 10:15:05 AM              │
│  ✓ Push notification sent       │
│     at 10:15:06 AM              │
│  ✓ SMS sent to +1234567890     │
│     at 10:15:07 AM              │
│                                 │
│  Timeline                       │
│  10:00 AM - Flow started        │
│  10:15 AM - Leak detected       │
│  10:15 AM - Valve auto-closed   │
│  10:15 AM - Alert sent          │
│                                 │
│  [ACKNOWLEDGE ALERT]            │
│                                 │
│  Add Note (Optional)            │
│  ┌───────────────────────────┐ │
│  │ Checked - was filling     │ │
│  │ bathtub, no leak          │ │
│  └───────────────────────────┘ │
│                                 │
│  [MARK AS RESOLVED]             │
│                                 │
└─────────────────────────────────┘
```

**Components**:

1. **Alert Header**
   - Severity badge
   - Alert type
   - Zone affected
   - Timestamp

2. **Description**
   - Detailed explanation
   - What triggered the alert

3. **Details Section**
   - Measured values
   - Thresholds exceeded
   - Calculated impacts

4. **Actions Taken**
   - Chronological list
   - Automatic responses
   - Timestamps
   - Success indicators

5. **Timeline**
   - Event sequence
   - Visual timeline
   - Key moments

6. **User Actions**
   - Acknowledge button
   - Note input field
   - Resolve button

**Interactions**:
- Tap acknowledge → Update status
- Add note → Save with timestamp
- Tap resolve → Confirmation → Update
- Share → Email/message alert details

---

### 5.9 Automation Screen

**Purpose**: Create and manage automation rules

**Design**:
```
┌─────────────────────────────────┐
│  Automation            [+ Add]  │
├─────────────────────────────────┤
│                                 │
│  ┌─────────────────────────────┐│
│  │ 🌙 Night Shutoff      [ON] ││
│  │ Close all valves at 11 PM   ││
│  │ Runs daily                  ││
│  │ Last: Yesterday 11:00 PM    ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ 🚨 Auto Leak Shutoff  [ON] ││
│  │ Close valve on leak detect  ││
│  │ Triggered 0 times           ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ 🌱 Garden Watering    [ON] ││
│  │ Water at 6 AM & 6 PM        ││
│  │ 30 min duration             ││
│  │ Next: Today 6:00 PM         ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ ✈️  Vacation Mode     [OFF]││
│  │ Close all valves            ││
│  │ Manual trigger only         ││
│  │ [ACTIVATE NOW]              ││
│  └─────────────────────────────┘│
│                                 │
└─────────────────────────────────┘
```

**Create Automation Flow**:
```
Step 1: Choose Trigger
┌─────────────────────────────────┐
│  When should this run?          │
│                                 │
│  ⏰ Schedule                     │
│  Daily, weekly, or specific time│
│                                 │
│  ⚡ Event                        │
│  Leak detected, high usage, etc │
│                                 │
│  👆 Manual                       │
│  Run only when you tap          │
│                                 │
└─────────────────────────────────┘

Step 2: Add Conditions (Optional)
┌─────────────────────────────────┐
│  Only if...                     │
│                                 │
│  ☀️  Weather is NOT rainy       │
│  [+ Add Condition]              │
│                                 │
└─────────────────────────────────┘

Step 3: Choose Actions
┌─────────────────────────────────┐
│  Then...                        │
│                                 │
│  💧 Open valve: Garden          │
│  Duration: 30 minutes           │
│                                 │
│  📲 Send notification           │
│  Message: "Garden watering..."  │
│                                 │
│  [+ Add Action]                 │
│                                 │
└─────────────────────────────────┘

Step 4: Name & Save
┌─────────────────────────────────┐
│  Automation Name                │
│  ┌───────────────────────────┐ │
│  │ Morning Garden Water      │ │
│  └───────────────────────────┘ │
│                                 │
│  [SAVE AUTOMATION]              │
│                                 │
└─────────────────────────────────┘
```

---

### 5.10 Settings Screen (More Tab)

**Purpose**: App configuration and preferences

**Design**:
```
┌─────────────────────────────────┐
│        Settings                 │
├─────────────────────────────────┤
│                                 │
│  Account                        │
│  ├─ Profile                  >  │
│  ├─ Preferences              >  │
│  └─ Subscription             >  │
│                                 │
│  Devices & Zones                │
│  ├─ My Devices               >  │
│  ├─ Zone Configuration       >  │
│  └─ Add New Device           >  │
│                                 │
│  Notifications                  │
│  ├─ Push Notifications   [ON]   │
│  ├─ Email Notifications  [ON]   │
│  ├─ SMS Alerts          [OFF]   │
│  └─ Quiet Hours              >  │
│                                 │
│  Data & Privacy                 │
│  ├─ Units (Imperial/Metric)  >  │
│  ├─ Data Usage               >  │
│  └─ Privacy Policy           >  │
│                                 │
│  Support                        │
│  ├─ Help Center              >  │
│  ├─ Contact Support          >  │
│  ├─ Send Feedback            >  │
│  └─ Report a Bug             >  │
│                                 │
│  About                          │
│  ├─ App Version: 1.0.0          │
│  ├─ Terms of Service         >  │
│  └─ Licenses                 >  │
│                                 │
│  [SIGN OUT]                     │
│                                 │
└─────────────────────────────────┘
```

**Key Settings**:

1. **Profile**
   - Name, email, phone
   - Profile picture
   - Change password

2. **Preferences**
   - Units (imperial/metric)
   - Language
   - Theme (light/dark/auto)
   - Dashboard layout

3. **Notifications**
   - Channel toggles
   - Alert types
   - Quiet hours
   - Do not disturb

4. **Devices**
   - Connected devices
   - Add device wizard
   - Remove devices

---

## 6. UI/UX Design Guidelines

### 6.1 Design System

**Typography**:
```
Headings:
- H1: 32px, Bold (Screen titles)
- H2: 24px, Semibold (Section headers)
- H3: 20px, Medium (Card titles)

Body:
- Body Large: 16px, Regular
- Body: 14px, Regular
- Caption: 12px, Regular

Font Family: 
- iOS: SF Pro
- Android: Roboto
```

**Spacing**:
```
Base unit: 8px

XS:  4px  (tight spacing)
S:   8px  (default spacing)
M:  16px  (card padding)
L:  24px  (section spacing)
XL: 32px  (screen margins)
```

**Border Radius**:
```
Small:  4px  (buttons, inputs)
Medium: 8px  (cards)
Large: 12px  (modals)
Round: 50%  (avatars, icons)
```

**Shadows**:
```
Small:  0 2px 4px rgba(0,0,0,0.1)
Medium: 0 4px 8px rgba(0,0,0,0.15)
Large:  0 8px 16px rgba(0,0,0,0.2)
```

### 6.2 Component Library

**Buttons**:
```
Primary Button:
- Background: #2196F3
- Text: White
- Height: 48px
- Border radius: 8px
- States: Default, Pressed, Disabled

Secondary Button:
- Background: Transparent
- Border: 1px solid #2196F3
- Text: #2196F3

Text Button:
- No background/border
- Text: #2196F3
- Underline on hover
```

**Cards**:
```
Standard Card:
- Background: White
- Border radius: 8px
- Shadow: Small
- Padding: 16px
- Margin bottom: 8px

Elevated Card (Active):
- Shadow: Medium
- Border: 2px solid #2196F3
```

**Input Fields**:
```
Text Input:
- Height: 48px
- Border: 1px solid #E0E0E0
- Focus: Border #2196F3
- Error: Border #F44336
- Placeholder: #9E9E9E
```

**Badges**:
```
Status Badge:
- Height: 24px
- Border radius: 12px
- Font: 12px, Medium
- Colors:
  - Open: Green background
  - Closed: Gray background
  - Error: Red background
```

### 6.3 Animations & Transitions

**Timing**:
- Quick: 150ms (button press)
- Standard: 250ms (screen transition)
- Slow: 400ms (complex animation)

**Easing**:
- Default: ease-in-out
- Enter: ease-out
- Exit: ease-in

**Common Animations**:
```
Screen Transition:
- Slide from right (push)
- Slide from bottom (modal)
- Fade (overlay)

Valve Toggle:
- Button press: Scale down to 0.95
- State change: Fade + rotate icon
- Duration: 300ms

Live Flow Indicator:
- Pulsing wave animation
- Continuous loop
- Speed varies with flow rate
```

### 6.4 Empty States

**No Data State**:
```
┌─────────────────────────────────┐
│                                 │
│         [Icon: 📊]              │
│                                 │
│    No Data Yet                  │
│                                 │
│  Start monitoring your water    │
│  usage by connecting a device   │
│                                 │
│    [ADD DEVICE]                 │
│                                 │
└─────────────────────────────────┘
```

**No Alerts State**:
```
┌─────────────────────────────────┐
│         [Icon: ✓]               │
│                                 │
│   All Clear!                    │
│                                 │
│  No alerts at this time         │
│                                 │
└─────────────────────────────────┘
```

---

## 7. User Flows

### 7.1 First-Time User Onboarding

```
1. Download App
   ↓
2. Open App → Splash Screen
   ↓
3. Onboarding Carousel (3 screens)
   - Welcome & Introduction
   - Features Overview
   - Benefits Highlight
   ↓
4. Sign Up Screen
   - Enter email, password
   - Accept terms
   ↓
5. Email Verification
   - Check inbox
   - Click verification link
   ↓
6. Welcome Screen
   - Add first device
   ↓
7. Device Pairing
   - Scan QR code OR enter device ID
   - Enter pairing code
   - Wait for connection
   ↓
8. Zone Setup
   - Name your zones
   - Configure sensors
   ↓
9. Notification Permissions
   - Request push notifications
   - Set preferences
   ↓
10. Dashboard (Complete!)
```

### 7.2 Emergency Leak Response

```
User receives push notification:
"🚨 Leak Detected - Bathroom"

1. Tap Notification
   ↓
2. App Opens → Alert Detail Screen
   - Shows leak details
   - Flow rate: 25.8 L/min
   - Auto-close initiated
   ↓
3. Review Status
   - Valve automatically closed ✓
   - Water flow stopped ✓
   ↓
4. User Actions
   Option A: Acknowledge (false alarm)
   - Add note: "Was filling bathtub"
   - Mark resolved
   
   Option B: Investigate
   - View zone detail
   - Check valve status
   - Review usage history
   
   Option C: Contact Support
   - Report issue
   - Request help
   ↓
5. Alert Resolved
   - Notification cleared
   - Logged in history
```

### 7.3 Schedule Garden Watering

```
1. Open App → More Tab
   ↓
2. Tap "Automation"
   ↓
3. Tap [+ Add] button
   ↓
4. Select Trigger Type
   → Tap "Schedule"
   ↓
5. Set Schedule
   - Select days: Mon-Sun
   - Time: 6:00 AM & 6:00 PM
   - Repeat: Daily
   ↓
6. Add Condition (Optional)
   - If weather is NOT rainy
   ↓
7. Choose Action
   - Open valve: Garden
   - Duration: 30 minutes
   - Send notification: Yes
   ↓
8. Name Automation
   - "Garden Watering Schedule"
   ↓
9. Save
   - Confirmation message
   - Return to automation list
   ↓
10. Automation Active
    - Shows in list with toggle ON
    - Next run: Today 6:00 PM
```

---

## 8. Features & Functionality

### 8.1 Core Features

| Feature | Description | Priority |
|---------|-------------|----------|
| **Real-time Monitoring** | Live flow, pressure, temp data | Must Have |
| **Valve Control** | Open/close valves remotely | Must Have |
| **Leak Detection** | Automatic leak alerts | Must Have |
| **Usage Analytics** | Charts, trends, insights | Must Have |
| **Push Notifications** | Instant alerts | Must Have |
| **Multi-zone Support** | Manage multiple zones | Must Have |
| **Automation** | Scheduled/event-based rules | Should Have |
| **Cost Tracking** | Water bill estimation | Should Have |
| **Offline Mode** | Basic functionality offline | Should Have |
| **Data Export** | PDF/CSV reports | Nice to Have |
| **Voice Control** | Alexa/Google integration | Nice to Have |

### 8.2 Advanced Features

**Widget Support** (iOS/Android):
```
Home Screen Widget:
┌──────────────────┐
│  Water Usage     │
│                  │
│  Today: 450 L    │
│  Cost: $2.35     │
│                  │
│  [Quick Shutoff] │
└──────────────────┘
```

**Apple Watch / Wear OS**:
- Quick valve control
- Current usage glance
- Alert notifications
- Voice commands

**Siri / Google Assistant Shortcuts**:
- "Hey Siri, close the kitchen valve"
- "OK Google, what's my water usage today?"
- "Hey Siri, activate vacation mode"

**Family Sharing**:
- Multiple users per home
- Different permission levels
- Activity log per user

---

## 9. Notifications

### 9.1 Notification Types

**Critical Alerts** (High Priority):
```
Title: 🚨 Leak Detected
Body: Bathroom - 25.8 L/min continuous flow
Actions: [View] [Close Valve]
Sound: Urgent alarm
Badge: Yes
```

**Warning Alerts** (Medium Priority):
```
Title: ⚠️ High Usage Warning
Body: Kitchen usage 45% above average
Actions: [View Details]
Sound: Standard notification
Badge: Yes
```

**Info Alerts** (Low Priority):
```
Title: ℹ️ Daily Summary
Body: Today: 450 L, Cost: $2.35
Actions: [View Report]
Sound: None
Badge: No
```

### 9.2 Notification Settings

```
Alert Type              Email  Push   SMS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Leak Detected            ✓      ✓      ✓
High Usage               ✓      ✓      ✗
Low Pressure             ✓      ✓      ✗
Device Offline           ✓      ✓      ✗
Daily Summary            ✓      ✗      ✗
Automation Complete      ✗      ✓      ✗
```

---

## 10. Accessibility

### 10.1 WCAG 2.1 Compliance

**Level AA Requirements**:
- Color contrast ratio ≥ 4.5:1
- Text resizable up to 200%
- Touch targets ≥ 44x44 pt
- Keyboard navigation support
- Screen reader compatibility

### 10.2 Accessibility Features

**Visual**:
- High contrast mode
- Large text support
- Color blind friendly palettes
- Reduce motion option

**Auditory**:
- Visual alerts (flash/vibration)
- Closed captions for videos

**Motor**:
- Voice control support
- Large touch targets
- No time-based actions
- Gesture alternatives

**Cognitive**:
- Simple language
- Clear instructions
- Consistent navigation
- Error prevention/recovery

### 10.3 Screen Reader Labels

```jsx
// Example: Valve button
<Button 
  accessibilityLabel="Kitchen valve, currently open"
  accessibilityHint="Double tap to close the valve"
  accessibilityRole="button"
/>

// Example: Flow rate
<Text accessibilityLabel="Current flow rate: 12.5 liters per minute">
  12.5 L/min
</Text>
```

---

## 11. Technical Requirements

### 11.1 Platform Requirements

**iOS**:
- Minimum: iOS 14.0
- Target: iOS 17.0
- Devices: iPhone 8 and newer
- iPad support: Yes (optimized)

**Android**:
- Minimum: Android 8.0 (API 26)
- Target: Android 14 (API 34)
- Devices: 95% of active devices

### 11.2 Development Stack (React Native)

**Framework**:
- React Native 0.73+
- TypeScript
- React Navigation 6.x

**State Management**:
- Redux Toolkit
- RTK Query (API calls)
- Redux Persist (offline)

**UI Libraries**:
- React Native Paper (Material Design)
- React Native Vector Icons
- React Native Charts Kit
- React Native Maps

**Networking**:
- Axios (HTTP)
- Socket.io (WebSocket)
- MQTT.js (device communication)

**Storage**:
- AsyncStorage (simple data)
- SQLite (offline data)
- Secure Storage (credentials)

**Push Notifications**:
- Firebase Cloud Messaging (FCM)
- APNs (iOS)

**Analytics**:
- Firebase Analytics
- Crashlytics

### 11.3 Performance Targets

| Metric | Target |
|--------|--------|
| App Launch | < 2 seconds |
| Screen Transition | < 300ms |
| API Response | < 500ms |
| Real-time Update | < 1 second |
| Memory Usage | < 150 MB |
| Battery Drain | < 2% per hour |
| App Size | < 50 MB |

### 11.4 Offline Support

**Cached Data**:
- Last 7 days of telemetry
- Current zone states
- User preferences
- Device configuration

**Offline Actions**:
- View cached data
- Queue valve commands
- View past alerts
- Export cached reports

**Sync Strategy**:
- Auto-sync when online
- Conflict resolution (server wins)
- Show sync status indicator

---

## 12. Development Phases

### Phase 1: MVP (Weeks 1-8)

**Features**:
- ✅ User authentication
- ✅ Dashboard (basic)
- ✅ Zone list and detail
- ✅ Valve control
- ✅ Real-time monitoring
- ✅ Push notifications
- ✅ Basic alerts

**Deliverables**:
- Functional iOS app
- Functional Android app
- API integration
- Basic testing

---

### Phase 2: Enhanced Features (Weeks 9-16)

**Features**:
- ✅ Usage analytics (charts)
- ✅ Cost tracking
- ✅ Automation (basic)
- ✅ Alert management
- ✅ Settings & preferences
- ✅ Offline mode

**Deliverables**:
- Enhanced UI/UX
- Complete feature set
- Performance optimization
- Beta testing

---

### Phase 3: Polish & Launch (Weeks 17-20)

**Features**:
- ✅ Advanced automation
- ✅ Data export
- ✅ Widget support
- ✅ Accessibility
- ✅ Multi-language

**Deliverables**:
- App Store submission
- Play Store submission
- Marketing materials
- User documentation

---

### Phase 4: Post-Launch (Ongoing)

**Features**:
- Voice assistant integration
- Apple Watch / Wear OS
- Family sharing
- AI insights
- Community features

---

## Summary

**✅ Complete mobile app specification with**:
- 15+ detailed screen designs
- Complete user flows
- UI/UX guidelines and design system
- Comprehensive feature list
- Accessibility requirements
- Technical stack and requirements
- Development roadmap

**Ready to develop**:
- All screens specified
- Interactions defined
- API integration points identified
- Performance targets set

---

*Mobile App Specification Version: 1.0*  
*Last Updated: February 2026*  
*For: IoT Water Management System*
