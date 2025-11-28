# Telescope System Data Flow Diagram

This document provides a comprehensive overview of the telescope system's architecture, showing how all components interact and the purpose of each function.

## System Overview

The telescope system is a Flask-based web application with WebSocket support for real-time communication, featuring a 3D planetarium interface, telescope control, user management, and security features.

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND LAYER                          │
├─────────────────────────────────────────────────────────────────┤
│  • Templates (Jinja2 HTML)                                    │
│  • Static Assets (CSS, JS)                                    │
│  • 3D Planetarium (WebGL/Canvas)                             │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      WEB SERVER LAYER                         │
├─────────────────────────────────────────────────────────────────┤
│  • Flask Application (Server.py)                              │
│  • Blueprint Controllers                                      │
│  • Security Middleware                                        │
│  • CSRF Protection                                           │
└─────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                ▼               ▼               ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ WEBSOCKET LAYER │  │ ALGORITHM LAYER │  │ DATABASE LAYER  │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ • Command WS    │  │ • Astronomy     │  │ • SQLite        │
│ • LiveView WS   │  │ • Conversions   │  │ • Star Catalogs │
│ • Token Auth    │  │ • Time Utils    │  │ • User Data     │
└─────────────────┘  └─────────────────┘  └─────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     HARDWARE LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│  • Telescope Hardware                                         │
│  • Camera Systems                                             │
│  • Motor Controllers                                          │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components and Data Flow

### 1. Server.py (Main Application Entry Point)
**Purpose**: Central Flask application initialization and configuration
**Functions**:
- `cleanup_processes()`: Terminates Caddy and Cloudflare processes on shutdown
- `force_https()`: Middleware to redirect HTTP traffic to HTTPS based on host rules
- `handle_csrf_error()`: Handles CSRF token validation failures with detailed logging
- `get_csrf_token()`: Provides CSRF tokens for API/headless clients
- `register_blueprints()`: Dynamically loads all controller blueprints
- `generate_routes_file()`: Creates documentation of accessible routes
- `load_user()`: Flask-Login user loader function
- `enforce_enabled_account()`: Middleware to logout disabled users immediately
- `index()`: Root route redirects to home page

**Data Flow**: Receives HTTP requests → Routes through blueprints → Returns responses

---

### 2. WebSocket Server (app/WebsocketServer.py)
**Purpose**: Real-time bidirectional communication for telescope control and live video streaming
**Functions**:
- `load_api_tokens()`: Loads authentication tokens from JSON file
- `is_rate_limited()`: Implements rate limiting per client IP address
- `authenticate_client()`: Validates API tokens for WebSocket connections
- `handle_command_client()`: Processes telescope control commands via WebSocket
- `handle_liveview_client()`: Streams live camera feed to connected clients
- `start_websocket_servers()`: Initializes both command and live view WebSocket servers
- `send_command_handler()`: Flask route that interfaces with WebSocket command server
- `liveview_handler()`: Flask route for accessing live video streams
- `register_client_handler()`: Registers new telescope clients with the system

**Data Flow**: 
```
Client WebSocket → Token Auth → Command Processing → Hardware Communication
                                      ↓
Live Camera Feed ← Video Streaming ← Frame Buffer ← Camera Hardware
```

---

### 3. Controllers (Flask Blueprints)

#### 3.1 Authentication Controller (controllers/auth.py)
**Purpose**: Handles user authentication, registration, and password management
**Functions**:
- `login()`: Processes user login with 2FA support and device trust
- `logout()`: Logs out user and clears session data
- `register()`: Creates new user accounts with validation
- `forgot_password()`: Initiates password reset process via email
- `reset_password()`: Processes password reset tokens
- `login_2fa()`: Handles two-factor authentication verification

#### 3.2 Star Map Controller (controllers/star_map.py)
**Purpose**: Serves the 3D planetarium interface and celestial object data
**Functions**:
- `loadStarsFromTables()`: Queries star catalog database tables
- `star_map()`: Renders the main planetarium interface
- `get_stars_api()`: API endpoint for filtered star data based on magnitude
- `get_celestial_data()`: Returns real-time positions of planets, sun, and moon

**Data Flow**: 
```
Frontend Request → Database Query → Star/Planet Calculations → JSON Response → 3D Rendering
```

#### 3.3 Interface Controller (controllers/interface.py)
**Purpose**: Telescope hardware control interface
**Functions**:
- `interface()`: Renders telescope control dashboard
- `update_camera()`: Adjusts camera settings (ISO, shutter speed)
- `take_photo()`: Captures images through connected camera
- `move_telescope()`: Commands telescope movement to specific coordinates

#### 3.4 User Management (models/user.py + controllers/profile.py)
**Purpose**: User account management and security features
**Functions**:
- `User.generate_password_reset_token()`: Creates secure password reset tokens
- `User.verify_reset_token()`: Validates and processes reset tokens
- `User.set_totp_secret()`: Configures two-factor authentication
- `User.generate_totp_code()`: Creates time-based authentication codes
- `profile()`: User profile management interface
- `edit_profile()`: Updates user information and preferences
- `trusted_devices()`: Manages device trust relationships

---

### 4. Algorithm Layer

#### 4.1 Astronomy Tools (algorithms/astroTools.py)
**Purpose**: Celestial mechanics calculations and astronomical computations
**Functions**:
- `solveKepler()`: Solves Kepler's equation for orbital mechanics
- `findPlanet()`: Calculates planet positions for given date/time
- `findSun()`: Computes solar position and coordinates
- `findMoon()`: Determines lunar position and phase
- `getAllCelestialData()`: Returns comprehensive sky data for planetarium
- `get_vmag_for_object()`: Calculates visual magnitude of celestial objects

#### 4.2 Coordinate Conversions (algorithms/convert.py)
**Purpose**: Transforms between different astronomical coordinate systems
**Functions**:
- `HorizonToEquatorial()`: Converts horizon coordinates (Az/Alt) to equatorial (RA/Dec)
- `EquatorialToHorizon()`: Converts equatorial to horizon coordinates
- `EclipticToEquatorial()`: Transforms ecliptic to equatorial coordinates
- `EquatorialToEcliptic()`: Transforms equatorial to ecliptic coordinates
- `DecimalToHrMinSec()`: Converts decimal degrees to hours/minutes/seconds
- `HrMinSecToDegrees()`: Converts time format to decimal degrees

#### 4.3 Time Utilities (algorithms/timeUtils.py)
**Purpose**: Astronomical time calculations and conversions
**Functions**:
- `getLST()`: Calculates Local Sidereal Time for observer location
- `getGST()`: Computes Greenwich Sidereal Time
- `getJD()`: Converts calendar date to Julian Date

---

### 5. Security Layer

#### 5.1 Security Middleware (security/middleware.py)
**Purpose**: Request filtering, logging, and IP blacklisting
**Functions**:
- `SecurityMiddleware.__init__()`: Initializes security system with logging
- `_before_request()`: Filters incoming requests against blacklists
- `_log_security_event()`: Records security incidents and anomalies
- `_is_suspicious_request()`: Identifies potentially malicious requests
- `security_status()`: Provides security system status API
- `add_to_blacklist()`: Manually adds IPs to blacklist
- `get_security_logs()`: Retrieves recent security events

#### 5.2 IP Blacklist (security/ip_blacklist.py)
**Purpose**: Maintains and updates IP address blacklists from threat feeds
**Functions**:
- `IPBlacklist.__init__()`: Initializes blacklist system
- `update_blacklist()`: Fetches updates from external threat sources
- `is_ip_blacklisted()`: Checks if IP address is blocked
- `add_manual_ip()`: Manually adds IP to blacklist
- `get_stats()`: Returns blacklist statistics

#### 5.3 Token Management (security/manage_tokens.py)
**Purpose**: API token generation and management for client authentication
**Functions**:
- `generate_token()`: Creates secure random authentication tokens
- `add_token()`: Registers new token with client information
- `list_tokens()`: Displays all active tokens
- `revoke_token()`: Removes token from system

---

### 6. Database Layer

#### 6.1 Star Catalogs (models/tables.py)
**Purpose**: Astronomical database access for star catalogs and deep sky objects
**Functions**:
- `HDSTARtable.query_by_name()`: Searches star catalog by name
- `IndexTable` - Star catalog index for efficient queries
- `NGCtable` - New General Catalogue of deep sky objects
- `PlanetsTable` - Planetary orbital element data

#### 6.2 User Data (models/user.py, models/contact.py)
**Purpose**: User accounts, security, and support systems
**Functions**:
- User authentication and profile management
- Contact form and support ticket system
- Trusted device tracking
- Account status history

---

### 7. Hardware Interface Layer

#### 7.1 Telescope Link (app/telescopeLink.py)
**Purpose**: Abstraction layer for telescope hardware communication
**Functions**:
- `Telescope.send_command()`: Sends control commands to hardware
- `Telescope.resolve_client_id()`: Identifies target telescope instance
- `CameraController`: Camera settings and image capture
- `MotorController`: Telescope movement and positioning

---

### 8. Frontend Layer

#### 8.1 3D Planetarium (static/js/star_map.js)
**Purpose**: Interactive 3D visualization of the night sky
**Key Functions**:
- `draw()`: Main rendering loop for 3D scene
- `updateCelestialObjects()`: Updates planet/sun/moon positions
- `rebuildVisibleStars()`: Filters stars by magnitude
- `projectToScreen()`: 3D to 2D coordinate projection
- `handleMouseInteraction()`: User input for navigation
- `fetchMoreStars()`: Dynamic loading of fainter stars

#### 8.2 CSRF Protection (static/js/csrf-protection.js)
**Purpose**: Client-side CSRF token management
**Functions**:
- `setupCSRFProtection()`: Initializes CSRF system
- `injectTokenIntoForm()`: Adds tokens to form submissions
- Automatic fetch() request header injection

---

### 9. Utility Layer

#### 9.1 Email System (utility/emailer.py)
**Purpose**: Multi-role email delivery system
**Functions**:
- `send_email()`: Main email sending function with role-based configuration
- `send_smtp_email()`: Direct SMTP email sending
- Support for multiple SMTP servers per role (Support/Auth)

#### 9.2 Encryption (utility/encryption.py)
**Purpose**: Database field encryption for sensitive data
**Functions**:
- `EncryptedString`: SQLAlchemy custom type for transparent encryption
- Encrypts emails, TOTP secrets, and other sensitive fields

---

## Request Flow Examples

### 1. User Login Flow
```
Browser → POST /login → auth.login() → Password Verification → 2FA Check → 
Session Creation → Database Update → Redirect to Dashboard
```

### 2. Star Map Data Request
```
Frontend → GET /star_map/api/stars → star_map.get_stars_api() → 
Database Query → Magnitude Filtering → JSON Response → 3D Rendering
```

### 3. Telescope Control Command
```
Interface → WebSocket Command → Token Authentication → Command Validation → 
Hardware Communication → Response → UI Update
```

### 4. Live Video Stream
```
Camera → Frame Capture → WebSocket Stream → Browser → Canvas Rendering
```

## Security Data Flow

```
Request → IP Blacklist Check → Rate Limiting → CSRF Validation → 
Authentication → Authorization → Request Processing → Response → Logging
```

## Database Relationships

```
Users ←→ TrustedDevices
Users ←→ ContactMessages  
Users ←→ AccountStatusHistory
HDSTARTable ←→ Star Queries
PlanetsTable ←→ Celestial Calculations
```

This architecture provides a robust, scalable telescope control system with real-time capabilities, comprehensive security, and an intuitive 3D planetarium interface.
