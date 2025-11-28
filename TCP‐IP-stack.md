# TCP/IP Stack Usage in Telescope Project

This document details how the telescope system utilizes each layer of the TCP/IP protocol stack, from physical networking to application protocols.

## TCP/IP Stack Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER (L7)                     │
├─────────────────────────────────────────────────────────────────┤
│ • HTTP/HTTPS (Flask Web Server)                                │
│ • WebSocket (Real-time Communication)                          │
│ • SMTP (Email Services)                                        │
│ • DNS (Domain Resolution)                                      │
│ • Custom Telescope Protocol (over WebSocket)                   │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER (L6)                     │
├─────────────────────────────────────────────────────────────────┤
│ • TLS/SSL Encryption (HTTPS, WSS, SMTP TLS)                   │
│ • JSON Serialization/Deserialization                          │
│ • Image Compression (JPEG streaming)                          │
│ • GZIP Compression (HTTP responses)                           │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                      SESSION LAYER (L5)                        │
├─────────────────────────────────────────────────────────────────┤
│ • Flask Session Management                                     │
│ • WebSocket Connection Management                              │
│ • Authentication Sessions                                      │
│ • Device Trust Sessions                                        │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                     TRANSPORT LAYER (L4)                       │
├─────────────────────────────────────────────────────────────────┤
│ • TCP (Reliable connections for HTTP, WebSocket, SMTP)        │
│ • Port Management (8080, 4000, 8000, 587, 443, 80)           │
│ • Connection Multiplexing                                      │
│ • Flow Control & Congestion Control                           │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                      NETWORK LAYER (L3)                        │
├─────────────────────────────────────────────────────────────────┤
│ • IPv4/IPv6 Routing                                           │
│ • IP Address Management                                        │
│ • NAT Traversal (Cloudflare Tunnel)                          │
│ • Subnet Communication                                         │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                     DATA LINK LAYER (L2)                       │
├─────────────────────────────────────────────────────────────────┤
│ • Ethernet (Local Network)                                    │
│ • WiFi (Wireless Network)                                     │
│ • Frame Structure & Error Detection                           │
│ • MAC Address Resolution                                       │
└─────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────┐
│                     PHYSICAL LAYER (L1)                        │
├─────────────────────────────────────────────────────────────────┤
│ • Ethernet Cables (Cat5e/Cat6)                               │
│ • WiFi Radio Signals (2.4/5 GHz)                             │
│ • Network Interface Cards                                      │
│ • Signal Encoding & Transmission                              │
└─────────────────────────────────────────────────────────────────┘
```

## Detailed Layer Analysis

### Layer 7: Application Layer

#### HTTP/HTTPS - Web Server (Flask)
**Implementation**: `Server.py`, Flask application
**Ports**: 8080 (HTTP), 443 (HTTPS via Caddy)
**Purpose**: Main web interface for telescope control and planetarium

```python
# Server.py - Flask HTTP server
app.run(host="0.0.0.0", port=FlaskServerPort, debug=False)
```

**HTTP Operations**:
- `GET /` → Home page redirect
- `POST /login` → User authentication
- `GET /star_map` → 3D planetarium interface
- `POST /upload` → Image file uploads
- `GET /liveview/<client_id>` → Video stream access
- `POST /sendCommand` → Telescope control API

**HTTPS Implementation**:
```python
# HTTPS enforcement middleware
@app.before_request
def force_https():
    # Redirect HTTP to HTTPS based on host/IP rules
    if not request.is_secure:
        return redirect(request.url.replace('http://', 'https://'))
```

#### WebSocket Protocol - Real-time Communication
**Implementation**: `app/WebsocketServer.py`
**Ports**: 4000 (Commands), 8000 (Live Video)
**Purpose**: Bidirectional real-time communication for telescope control and video streaming

```python
# WebSocket servers
WS_IP = os.getenv("WS_IP", "0.0.0.0")
WS_PORT = 4000          # Command WebSocket
LIVEVIEW_WS_PORT = 8000 # Video streaming WebSocket

# WebSocket message handling
async def handle_command_client(websocket, path):
    # Custom telescope protocol over WebSocket
    message = await websocket.recv()
    command_data = json.loads(message)
```

**WebSocket Protocol Messages**:
- Authentication: `{"type": "auth", "token": "..."}`
- Commands: `{"client_id": "...", "command": "move", "args": [...]}`
- Responses: `{"status": "success", "result": {...}}`
- Live Video: Binary frame data

#### SMTP - Email Services
**Implementation**: `utility/emailer.py`
**Ports**: 587 (SMTP with STARTTLS)
**Purpose**: Password reset emails, notifications, contact forms

```python
# Multi-role SMTP configuration
app.config["MAIL_SERVER"] = "smtp.zoho.eu"
app.config["MAIL_PORT"] = 587
app.config["MAIL_USE_TLS"] = True
```

**Email Types**:
- Password reset tokens
- Account notifications  
- Support ticket responses
- Security alerts

#### DNS Resolution
**Usage**: Domain name resolution for external services
- `smtp.zoho.eu` → Email server
- `telescopes.dev` → Public domain (via Cloudflare)
- External threat feeds for IP blacklisting

---

### Layer 6: Presentation Layer

#### TLS/SSL Encryption
**Implementation**: Multiple encryption contexts
**Purpose**: Secure communication channels

**HTTPS/TLS**:
```python
# SSL context for Flask
if ssl_cert and ssl_key:
    app.run(host="0.0.0.0", port=FlaskServerPort, 
            ssl_context=(ssl_cert, ssl_key))
```

**WebSocket Secure (WSS)**:
- Encrypted WebSocket connections
- Certificate validation
- Secure token transmission

**SMTP TLS**:
```python
# Email encryption
app.config["MAIL_USE_TLS"] = True
# Encrypted SMTP connection to mail server
```

#### Data Serialization

**JSON Protocol**:
```python
# High-performance JSON serialization
import ujson as json

# API responses
return jsonify({"status": "success", "data": star_data})

# WebSocket messages  
message = json.loads(received_data)
response = json.dumps({"result": processed_data})
```

**Image Compression**:
```python
# JPEG streaming for live video
# Implemented in camera capture pipeline
def capture_frame():
    # Capture → Compress → Stream
    return compressed_jpeg_data
```

---

### Layer 5: Session Layer

#### Flask Session Management
**Implementation**: Server-side sessions with cookies
```python
# Session configuration
app.config["SECRET_KEY"] = os.getenv("FLASK_SECRET_KEY")

# Session data
session['user_id'] = user.id
session['selected_telescope'] = telescope_id
```

#### WebSocket Connection Management
**Implementation**: Persistent connection handling
```python
# Connection tracking
clients = []  # Active WebSocket connections
pending = {}  # Pending command responses

# Connection lifecycle
async def handle_client_connection(websocket, path):
    clients.append(websocket)
    try:
        # Handle messages
    finally:
        clients.remove(websocket)
```

#### Authentication Sessions
**Components**:
- Login sessions with timeout
- Two-factor authentication sessions
- Device trust relationships
- API token sessions

---

### Layer 4: Transport Layer

#### TCP Connections
**Port Allocation**:
- **8080**: Flask HTTP server (internal)
- **4000**: WebSocket command server  
- **8000**: WebSocket live video server
- **443**: HTTPS (handled by Caddy proxy)
- **80**: HTTP redirect (handled by Caddy proxy)
- **587**: SMTP client connection

**Connection Management**:
```python
# TCP server binding
websockets.serve(handle_command_client, WS_IP, WS_PORT)

# Connection pooling for outbound requests
import requests
# Automatic connection reuse and pooling
```

**Reliability Features**:
- TCP acknowledgments for command delivery
- Connection timeout handling
- Automatic reconnection logic
- Flow control for video streaming

#### Reverse Proxy (Caddy)
**Implementation**: `infrastructure/Caddyfile`
```caddy
# TCP port forwarding and load balancing
telescopes.dev {
    reverse_proxy localhost:8080
}

# WebSocket proxy
ws.telescopes.dev {
    reverse_proxy localhost:4000
}
```

---

### Layer 3: Network Layer

#### IP Address Management
**Local Development**:
- `127.0.0.1:8080` → Flask development server
- `0.0.0.0:4000` → WebSocket command server
- `0.0.0.0:8000` → WebSocket video server

**Production Deployment**:
- Private IP ranges for internal communication
- Public IP through Cloudflare tunnel
- Dynamic IP handling via environment variables

```python
# IP-based HTTPS redirection logic
@app.before_request
def force_https():
    ip_obj = ipaddress.ip_address(host_only)
    if ip_obj.is_private:
        # Handle private network traffic
    else:
        # Handle public internet traffic
```

#### NAT Traversal - Cloudflare Tunnel
**Implementation**: `infrastructure/cloudflared.exe`
```python
# Cloudflare tunnel startup
cloudflaredProc = subprocess.Popen([
    cloudflaredPath, "tunnel", "--config", configPath, 
    "run", "telescope-websockets"
])
```

**Purpose**:
- Expose local services to internet
- Bypass NAT/firewall restrictions  
- Secure tunnel without port forwarding
- Load balancing and DDoS protection

#### IP Blacklisting & Security
**Implementation**: `security/ip_blacklist.py`
```python
# Network-level security
class IPBlacklist:
    def is_ip_blacklisted(self, ip: str) -> bool:
        # Check against threat feeds
        # Block malicious IP ranges
        return ip in self.blacklisted_ips
```

---

### Layer 2: Data Link Layer

#### Network Interface Handling
**Ethernet**: Wired LAN connectivity for stable telescope control
**WiFi**: Wireless access for remote operation and mobile devices

**Implementation Considerations**:
- Network interface detection
- Multi-homed systems (multiple interfaces)
- Link-local addressing
- MAC address filtering (if configured)

#### Frame-level Operations
- Ethernet frame encapsulation for local traffic
- WiFi frame handling for wireless clients
- Error detection and correction at frame level
- Address Resolution Protocol (ARP) for IP-to-MAC mapping

---

### Layer 1: Physical Layer

#### Physical Connectivity
**Wired**: 
- Ethernet cables (Cat5e/Cat6)
- Network switches/routers
- Power over Ethernet (PoE) capability for telescope hardware

**Wireless**:
- WiFi 802.11n/ac/ax support
- 2.4 GHz and 5 GHz frequency bands
- Signal strength considerations for outdoor telescope installations

## Network Traffic Flows

### 1. Web Interface Access
```
Browser → [L1-L2: WiFi/Ethernet] → [L3: IP routing] → [L4: TCP:443] → 
[L5: HTTPS session] → [L6: TLS encryption] → [L7: HTTP] → Flask App
```

### 2. Real-time Telescope Control
```
Web Client → [WebSocket WSS] → [Cloudflare Tunnel] → [Local WebSocket] → 
[Command Processing] → [Hardware Interface] → Telescope Motors
```

### 3. Live Video Streaming
```
Camera → [Frame Capture] → [JPEG Compression] → [WebSocket Binary] → 
[Network Stack] → [Browser Canvas] → User Display
```

### 4. Email Notifications
```
Flask App → [SMTP Client] → [TLS Connection] → [SMTP Server] → 
[Email Delivery] → User Inbox
```

## Security at Each Layer

### Layer 7 (Application)
- Authentication tokens
- CSRF protection
- Input validation
- Rate limiting

### Layer 6 (Presentation)  
- TLS 1.2/1.3 encryption
- Certificate validation
- JSON sanitization
- Data compression

### Layer 5 (Session)
- Session tokens
- Connection timeouts
- Authentication state
- Device fingerprinting

### Layer 4 (Transport)
- Port security
- Connection limits
- TCP SYN flood protection
- Firewall rules

### Layer 3 (Network)
- IP blacklisting
- Geographic filtering
- DDoS protection (Cloudflare)
- Network segmentation

### Layer 2 (Data Link)
- MAC address filtering
- VLAN isolation
- WiFi encryption (WPA3)
- Network access control

### Layer 1 (Physical)
- Physical network security
- Cable management
- Signal encryption
- Equipment placement

## Performance Optimizations

### Application Layer
- JSON compression
- HTTP caching headers
- WebSocket connection pooling
- Efficient database queries

### Transport Layer  
- TCP window scaling
- Connection keep-alive
- Multiplexed connections
- Load balancing

### Network Layer
- CDN integration (Cloudflare)
- Route optimization
- Bandwidth management
- Traffic shaping

## Deployment Architecture

### Local Development
```
Developer Machine → Flask :8080 → Local Database
                 → WebSocket :4000/:8000
```

### Production Deployment
```
Internet → Cloudflare CDN → Cloudflare Tunnel → 
Local Network → Caddy Reverse Proxy → Flask Application
```

### Network Topology
```
                Internet
                    │
            [Cloudflare CDN]
                    │
          [Cloudflare Tunnel]
                    │
              [Router/Firewall]
                    │
    ┌───────────────┼───────────────┐
    │               │               │
[Flask :8080]  [WebSocket]    [Database]
    │          :4000/:8000        │
    │               │             │
[Telescope Hardware Interface]    │
    │                            │
[Motors/Camera]              [Star Catalogs]
```

This comprehensive TCP/IP stack implementation ensures reliable, secure, and efficient communication for all aspects of the telescope control system, from low-level hardware communication to high-level web interfaces.
