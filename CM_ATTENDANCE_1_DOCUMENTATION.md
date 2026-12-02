# CM Attendance 1 — Complete System & Operations Documentation
**Enterprise Workforce Attendance & Field Tracking Platform**

- **Document Version:** 3.0.0 (Production Release)
- **Last Updated:** December 2, 2026
- **Repository:** `https://github.com/avinesh-jpg/mobile-trk` (Branch: `main`)
- **Latest Production Commit:** `15ab309`

---

## 1. Executive Summary

| Component | Technology / Specification | Production Host / Identifier |
| :--- | :--- | :--- |
| **Mobile App** | Native Android (Kotlin, Jetpack Compose, Foreground Location Service, SQLite) | **CM Attendance 1** (`APK` via GitHub Actions) |
| **Web Dashboard** | React 19, Vite, TailwindCSS, Leaflet Maps, Zustand | `https://geotrack-dashboard.onrender.com` |
| **Backend API** | Python 3.10+, FastAPI, SQLAlchemy, WebSockets | `https://geotrack-backend-e812.onrender.com` |
| **API Docs (Swagger)** | OpenAPI 3.0 Interactive Documentation | `https://geotrack-backend-e812.onrender.com/docs` |
| **Database** | Neon Serverless PostgreSQL 16 (Connection Pooled, AWS US-East-2) | `ep-calm-surf-bdieaibd-pooler.c-8.us-east-2.aws.neon.tech` |
| **Route Snapping** | Open Source Routing Machine (OSRM) + Custom Anti-Detour Engine | Integrated in FastAPI Backend |
| **Keepalive Monitor** | UptimeRobot Automated HTTP `HEAD` / `GET` Health Check | Every 5 minutes (`/` and `/health`) |

---

## 2. Pre-Project Phase: Requirements & Architecture

### 2.1 Core Business Requirements
1. **Simple Daily Attendance Login:** Field staff log in quickly using their **Employee Name** and password (`Daily Login`), without needing to type long email addresses.
2. **Reliable Background Operation:** The Android app must stay active during working hours even when the phone is locked in a pocket, stationary at a desk, or below 30% battery.
3. **Zero Data Loss in Dead Zones:** When cellular data drops, GPS coordinates are queued in a local SQLite database (`geotrack_local.db`) and automatically flushed to the cloud once signal returns.
4. **Accurate Mileage & Route Replay:** Stationary GPS drift (multipath bounce inside buildings) must never create fake kilometers or phantom block-circling routes.
5. **Honest Real-Time Status:** Managers must clearly distinguish between a driver who explicitly tapped **End Shift**, a driver who temporarily lost internet/signal, and a driver who is stationary on duty.
6. **Strict Date-Bound Shifts:** Shifts automatically reset at calendar day rollover (`yyyy-MM-dd`) and auto-terminate outside operating hours (`20:00` to `06:00`).

### 2.2 System Architecture

```mermaid
flowchart TD
    subgraph Mobile_Tier ["Mobile Tier — CM Attendance 1 (Android Kotlin)"]
        A1["LoginScreen (Employee Name + Password)"] --> A2["TrackingScreen (Start / End Shift)"]
        A2 --> A3["LocationTrackingService (Foreground + WakeLock + START_STICKY)"]
        A3 --> |"Offline Queue"| A4[("Local SQLite DB")]
        A3 --> |"4s Moving / 60s Stationary Pings"| B["HTTPS REST / WebSocket"]
        A4 --> |"Auto-Flush on Reconnect"| B
    end

    subgraph Cloud_Backend ["Backend Tier — FastAPI (Render)"]
        B --> C["FastAPI Auth & Location API"]
        C --> D["WebSocket Live Broadcast Hub"]
        C --> E["Stationary Anchor & Anti-Detour Filter"]
        E --> F["OSRM Road-Snapping Engine"]
    end

    subgraph Data_Tier ["Database Tier — Neon Serverless PostgreSQL 16"]
        C --> |"pgBouncer Pooled SSL"| G[("Neon PostgreSQL (green-cake-25816943)")]
        G --> H["users"]
        G --> I["locations"]
        G --> J["geofences & detected_visits"]
        G --> K["route_cache"]
    end

    subgraph Web_Tier ["Admin Tier — Web Dashboard (React 19)"]
        D --> |"Live Updates"| L["Live Fleet Map (Satellite / Street / Dark)"]
        C --> M["Route Replay & Mileage Engine"]
        C --> N["Geofences, Timesheets & CSV/PDF Reports"]
        C --> O["Driver & User Management"]
    end

    subgraph DevOps_Tier ["CI/CD & Reliability"]
        P["UptimeRobot (5-Min HEAD /health)"] --> C
        Q["GitHub Actions (build-native-apk.yml)"] --> |"Builds APK on Push"| A1
    end
```

---

## 3. Database Schema (Neon PostgreSQL)

```mermaid
erDiagram
    USERS ||--o{ LOCATIONS : records
    USERS ||--o{ DETECTED_VISITS : logs
    GEOFENCES ||--o{ DETECTED_VISITS : triggers

    USERS {
        int id PK
        string name "Unique recommended for Name Login"
        string email UK
        string hashed_password
        string role "admin | employee"
        boolean is_active
        datetime created_at
    }

    LOCATIONS {
        bigint id PK
        int user_id FK
        float latitude
        float longitude
        float altitude
        float speed
        float heading
        float accuracy
        int battery_level
        boolean is_moving
        string activity_type "still | walking | in_vehicle | paused | shift_ended"
        boolean is_mock
        datetime recorded_at
    }

    GEOFENCES {
        int id PK
        string name
        string client_name
        float latitude
        float longitude
        float radius_meters
        datetime created_at
    }

    DETECTED_VISITS {
        int id PK
        int user_id FK
        int geofence_id FK
        datetime arrived_at
        datetime departed_at
    }
```

### Data Retention & Storage Management
- **Automated 7-Day Purge:** Older telemetry breadcrumbs beyond the 7-day rolling window are purged automatically to keep Neon database storage compact and fast.
- **Connection Pooling:** Uses Neon's pgBouncer pooler endpoint to prevent connection exhaustion under concurrent mobile requests.

---

## 4. Key Engineering Features & Implemented Fixes

### 4.1 Name-Based Authentication (Mobile + Backend)
- **Backend (`backend/app/schemas/auth.py` & `backend/app/api/auth.py`):**
  - `UserLogin.email` accepts any string (`str` instead of strict `EmailStr`).
  - `/auth/login` performs a case-insensitive match against **either** `User.email` **or** `User.name` (`func.lower(User.name) == login_input`).
  - This allows field staff to log in with their **Employee Name** on mobile while keeping admin email login working on the Web Dashboard.
- **Android (`LoginScreen.kt` & `AuthRepository.kt`):**
  - Login field labeled **`EMPLOYEE NAME`** with placeholder **`Enter your name`**.
  - Offline credential cache checks both `cachedUser.email` and `cachedUser.name` (case-insensitive) and stores the server-returned email.

### 4.2 Background Tracking Hardening (Android)
- **`START_STICKY` Lifecycle (`LocationTrackingService.kt`):** If Android OS kills the background service under low-memory or battery-saver pressure, the OS automatically restarts the service and resumes tracking if `isShiftActive` is true.
- **`PowerManager.PARTIAL_WAKE_LOCK`:** Acquires a partial wake lock (with a 14-hour max duty safety timeout) and declares `WAKE_LOCK` + `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` in `AndroidManifest.xml`, preventing CPU sleep from halting GPS callbacks when the phone screen is locked on low battery (<30%).
- **Zero-Meter Distance Filter (`0f`) + Adaptive Heartbeat:**
  - Removed the 5-meter GPS hardware filter so stationary employees continue emitting location callbacks.
  - **Moving (>2.0 km/h or walking):** Streams high-precision pings every ~4 seconds.
  - **Stationary:** Throttles to 1 lightweight heartbeat ping every **60 seconds**, keeping the dashboard green without draining battery or adding fake distance.
- **`ON_RESUME` Health Check (`TrackingScreen.kt`):** Whenever the user unlocks or opens the app during an active shift, the app verifies permissions/GPS and ensures `LocationTrackingService` is running and offline pings are synced.

### 4.3 Accurate Dashboard Status Indicators (`LiveMap.jsx`)
The Web Dashboard now clearly separates explicit clock-outs from signal loss:
- **`⚪ Shift Ended`**: Shown **only** when the driver explicitly taps **END SHIFT** (`activity_type === 'shift_ended'`) or at auto-shift end.
- **`🟠 Offline (No Signal) • Last seen [Time]`**: Shown when the driver has not tapped End Shift, but no ping has arrived for >5 minutes (`!emp.is_online`).
- **`🏢 In Office`** / **`📍 At Client Site`**: Active inside a registered geofence.
- **`🚗 On The Way`**: Moving outside geofences (`speed >= 2.5 km/h` or `in_vehicle`/`walking`).
- **`🛑 Stopped / Parked`**: Stationary outside geofences.

### 4.4 Stationary Anchor & OSRM Anti-Detour Engine
- Stationary pings within a 30m radius collapse to a single anchor centroid so indoor GPS bounce does not trigger road-snapping detours around city blocks.
- Zero-speed guard ensures `0.00 km` is added when velocity is below `2.5 km/h`.

### 4.5 Branding & Clean UI (`CM Attendance 1`)
- **App Name:** `CM Attendance 1`
- **Login Subtitle:** `Daily Login`
- **Launcher Icon:** Clean glowing cyan/blue navigation radar icon on dark navy background (removed `"GEOTRACK"` text from drawable and all `mipmap-*` launcher icons).
- **Minimal Notification & Screen UI:** Removed `"Live GPS tracking is active in background"` subtitle on `TrackingScreen` and simplified the foreground notification to **`CM Attendance 1 — Shift active`**.

---

## 5. Operations & User Guide (SOP)

### 5.1 For Administrators (Web Dashboard)
1. **Open Dashboard:** Visit `https://geotrack-dashboard.onrender.com` and log in with your Admin email and password.
2. **Add a New Employee:**
   - Go to **Drivers & Users** → **Add New User**.
   - Enter a **unique Name** (e.g., `Ram`, `Suresh K`), email, and password, and set Role to `Employee`.
   - Share the **Name** and **Password** with the employee.
   > **Important:** Always give each employee a unique Name, because mobile login looks up the employee by Name.
3. **Monitor Live Fleet:** View active personnel on the map, battery %, speed, today's distance, and 7-day distance.
4. **Route Replay & Timesheets:** Select any employee and date in **Route Replay** or **Timesheet & Reports** to inspect snapped routes or export CSV/PDF reports.

### 5.2 For Field Staff / Drivers (Mobile App)
1. **Install APK:** Download the latest `CM Attendance 1` APK from GitHub Actions / Releases and install it on Android.
2. **Allow Permissions:** Grant **Location (Allow all the time)** and **Notifications** when prompted. For best reliability on Xiaomi/Oppo/Vivo/Samsung phones, set Battery Saver for `CM Attendance 1` to **Unrestricted / No restrictions**.
3. **Daily Login:** Enter your **Employee Name** and **Password**, then tap **Sign In**.
4. **Start & End Shift:**
   - Tap **START SHIFT** at the start of duty.
   - Tap **END SHIFT** when duty is finished (shifts also auto-end after 8:00 PM or at midnight).

### 5.3 Building a New Android APK (CI/CD)
1. Any push to `main` touching `android-native-app/**` automatically triggers `.github/workflows/build-native-apk.yml`.
2. Wait ~1.5 minutes for the workflow to finish on GitHub Actions.
3. Download the compiled `app-debug.apk` / release APK from the GitHub Actions run **Artifacts** or **Releases** page.

---

## 6. Project Repository Structure

```text
e:\Mobile Trk\
├── android-native-app/          # Main Native Android App (Kotlin + Jetpack Compose)
│   └── app/src/main/
│       ├── AndroidManifest.xml  # Permissions (Location, Foreground, WakeLock, Battery)
│       ├── res/                 # App name (strings.xml) & clean launcher icons
│       └── java/com/example/geotrack/
│           ├── GeoTrackApp.kt
│           ├── MainActivity.kt
│           ├── data/repository/ # AuthRepository.kt, TrackingRepository.kt
│           ├── service/         # LocationTrackingService.kt (WakeLock + START_STICKY)
│           └── ui/screens/      # LoginScreen.kt, TrackingScreen.kt
├── backend/                     # FastAPI Cloud Backend (Render)
│   └── app/
│       ├── api/                 # auth.py, location.py, geofence.py, websocket.py
│       ├── db/                  # models.py, session.py (Neon PostgreSQL)
│       ├── schemas/             # auth.py, location.py
│       └── services/            # routing.py (OSRM), anomaly.py
├── web-dashboard/               # React 19 Admin Dashboard (Render)
│   └── src/components/          # LiveMap.jsx, RouteReplay.jsx, UserManager.jsx, etc.
├── mobile-app/                  # Legacy Expo / React Native reference project
└── .github/workflows/           # Automated Android APK CI/CD pipeline
```

---

## 7. Troubleshooting Quick Reference

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| Dashboard shows **`🟠 Offline (No Signal)`** while driver is on duty | Phone lost internet, GPS is off, or phone OS restricted background data | Driver should check mobile data & GPS, or open `CM Attendance 1` briefly so `ON_RESUME` syncs queued pings |
| Login fails with `"Incorrect name/email or password"` | Name spelling mismatch or duplicate name in database | Verify exact spelling in **Drivers & Users**; ensure every user has a unique Name |
| Cold-start delay (~30s) on first morning request | Render free-tier sleep if UptimeRobot paused | Retry after 5 seconds; verify UptimeRobot monitor is active |
