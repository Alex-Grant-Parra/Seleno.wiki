

This document explains how to configure WebSocket Secure (WSS) connections for the Telescope Project without changing existing functionality.

## Overview

The WebSocket server has been enhanced to support both:
- **WS** (WebSocket) - Unencrypted connections (default, backward compatible)
- **WSS** (WebSocket Secure) - Encrypted connections over TLS/SSL

## Quick Start

### 1. For Development (Self-Signed Certificates)

#### Windows (PowerShell)
```powershell
# Create certificates directory
New-Item -ItemType Directory -Force -Path "certs"

# Generate self-signed certificate (valid for 365 days)
$cert = New-SelfSignedCertificate -DnsName "localhost", "127.0.0.1" -CertStoreLocation "cert:\CurrentUser\My" -NotAfter (Get-Date).AddDays(365)

# Export certificate (.crt file)
Export-Certificate -Cert $cert -FilePath "certs\localhost.crt"

# Export private key (.key file) - requires password
$password = ConvertTo-SecureString -String "yourpassword" -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath "certs\localhost.pfx" -Password $password

# Convert PFX to separate key file (requires OpenSSL or use the PFX directly)
# If you have OpenSSL installed:
# openssl pkcs12 -in certs\localhost.pfx -out certs\localhost.key -nocerts -nodes

# Add to your .env file
Add-Content -Path ".env" -Value "SSL_ENABLED=true"
Add-Content -Path ".env" -Value "SSL_CERT_PATH=certs/localhost.crt"
Add-Content -Path ".env" -Value "SSL_KEY_PATH=certs/localhost.key"
```

#### Linux/macOS
```bash
# Create certificates directory
mkdir -p certs

# Generate private key
openssl genpkey -algorithm RSA -out certs/localhost.key -pkcs8

# Generate certificate signing request and self-signed certificate
openssl req -new -x509 -key certs/localhost.key -out certs/localhost.crt -days 365 \
    -subj "/CN=localhost" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

# Set proper permissions
chmod 600 certs/localhost.key
chmod 644 certs/localhost.crt

# Add to your .env file
echo 'SSL_ENABLED=true' >> .env
echo 'SSL_CERT_PATH=certs/localhost.crt' >> .env
echo 'SSL_KEY_PATH=certs/localhost.key' >> .env
```

### 2. For Production (CA-Signed Certificates)

Add the certificate paths to your existing `.env` file:

```bash
SSL_ENABLED=true
SSL_CERT_PATH=/etc/ssl/certs/your-domain.crt
SSL_KEY_PATH=/etc/ssl/private/your-domain.key
```

## Configuration Options

### Your .env File Structure

Your existing `.env` file should include these SSL-related variables alongside your existing configuration:

```env
# Existing telescope project variables
FLASK_SECRET_KEY=your_secret_key_here
ENCRYPTION_KEY=your_encryption_key_here
SQLALCHEMY_TRACK_MODIFICATIONS=False
MAIL_USERNAME=your_email@domain.com
MAIL_PASSWORD=your_email_password

# SSL/WSS Configuration (add these for secure WebSocket connections)
SSL_ENABLED=true
SSL_CERT_PATH=certs/localhost.crt
SSL_KEY_PATH=certs/localhost.key
```

### Environment Variables Reference

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `SSL_ENABLED` | Enable WSS connections | `false` | `true` |
| `SSL_CERT_PATH` | Path to SSL certificate | None | `certs/localhost.crt` |
| `SSL_KEY_PATH` | Path to SSL private key | None | `certs/localhost.key` |

### WebSocket URLs

When SSL is enabled, WebSocket URLs change from `ws://` to `wss://`:

- **Command WebSocket**: `wss://localhost:4000` (instead of `ws://localhost:4000`)
- **LiveView WebSocket**: `wss://localhost:8000` (instead of `ws://localhost:8000`)

## SSL Certificate Options

### Option 1: Self-Signed Certificates (Development)

**Advantages:**
- Quick setup
- No cost
- Good for development/testing

**Disadvantages:**
- Browser security warnings
- Not trusted by default
- Not suitable for production

#### Windows Setup (PowerShell):
```powershell
# Create certificate directory
New-Item -ItemType Directory -Force -Path "certs"

# Generate self-signed certificate
$cert = New-SelfSignedCertificate -DnsName "localhost", "127.0.0.1" -CertStoreLocation "cert:\CurrentUser\My" -NotAfter (Get-Date).AddDays(365)

# Export certificate
Export-Certificate -Cert $cert -FilePath "certs\localhost.crt"

# For the private key, you'll need to export as PFX and convert:
$password = ConvertTo-SecureString -String "temp123" -Force -AsPlainText
Export-PfxCertificate -Cert $cert -FilePath "certs\localhost.pfx" -Password $password

# If OpenSSL is available, convert PFX to key:
# openssl pkcs12 -in certs\localhost.pfx -out certs\localhost.key -nocerts -nodes -passin pass:temp123
```

#### Linux/macOS Setup:
```bash
mkdir -p certs

# Generate private key and certificate in one command
openssl req -x509 -newkey rsa:2048 -keyout certs/localhost.key -out certs/localhost.crt -days 365 -nodes \
    -subj "/CN=localhost" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

# Set proper permissions
chmod 600 certs/localhost.key
chmod 644 certs/localhost.crt
```

### Option 2: Let's Encrypt (Production)

**Advantages:**
- Free
- Trusted by browsers
- Automatic renewal available

#### Linux Setup:
```bash
# Install certbot
sudo apt-get update
sudo apt-get install certbot

# Generate certificate (replace with your domain)
sudo certbot certonly --standalone -d your-domain.com

# Add to your .env file:
echo 'SSL_ENABLED=true' >> .env
echo 'SSL_CERT_PATH=/etc/letsencrypt/live/your-domain.com/fullchain.pem' >> .env
echo 'SSL_KEY_PATH=/etc/letsencrypt/live/your-domain.com/privkey.pem' >> .env
```

#### Windows Setup:
```powershell
# Install win-acme (Let's Encrypt client for Windows)
# Download from: https://www.win-acme.com/

# Or use Certbot for Windows
# Download from: https://certbot.eff.org/instructions?ws=other&os=windows

# Follow the GUI or command-line instructions to generate certificates
# Then add to your .env file
```

### Option 3: Commercial Certificate Authority

**Advantages:**
- Maximum compatibility
- Professional support
- Extended validation options

**Setup:**
1. Purchase certificate from CA (DigiCert, Comodo, etc.)
2. Generate CSR and get certificate
3. Set environment variables to certificate paths

## Client Connection Examples

### JavaScript Client

```javascript
// Automatically detect WSS/WS based on server configuration
async function connectToWebSocket() {
    // Get WebSocket info from server
    const response = await fetch('/websocket/info');
    const info = await response.json();
    
    if (info.status === 'success') {
        const commandUrl = info.websocket_urls.command_url;
        const liveviewUrl = info.websocket_urls.liveview_url;
        
        console.log('SSL enabled:', info.ssl_enabled);
        
        // Connect to command WebSocket
        const commandWs = new WebSocket(commandUrl);
        const liveviewWs = new WebSocket(liveviewUrl);
        
        // Handle connections...
    }
}
```

### Python Client

```python
import asyncio
import websockets
import ssl
import json
import requests

async def connect_to_websocket():
    # Get WebSocket info from server
    response = requests.get('http://localhost:5000/websocket/info')
    info = response.json()
    
    if info['status'] == 'success':
        command_url = info['websocket_urls']['command_url']
        ssl_enabled = info['ssl_enabled']
        
        # Configure SSL context if needed
        ssl_context = None
        if ssl_enabled:
            ssl_context = ssl.create_default_context()
            # For self-signed certificates, you might need:
            # ssl_context.check_hostname = False
            # ssl_context.verify_mode = ssl.CERT_NONE
        
        # Connect to WebSocket
        async with websockets.connect(command_url, ssl=ssl_context) as websocket:
            # Send client ID
            await websocket.send("my-client-id")
            
            # Handle messages...
```

## Backward Compatibility

The implementation maintains full backward compatibility:

1. **Default behavior unchanged**: Without SSL configuration, servers run on `ws://` as before
2. **Existing clients work**: No changes needed to existing client code when SSL is disabled
3. **Gradual migration**: You can enable SSL without breaking existing connections

## Security Considerations

### Development Environment
- Self-signed certificates will show browser warnings
- Consider using mkcert for better local development experience
- Never use self-signed certificates in production

### Production Environment
- Always use certificates from trusted Certificate Authorities
- Implement certificate renewal automation
- Monitor certificate expiration dates
- Consider implementing HSTS (HTTP Strict Transport Security)

## Troubleshooting

### Common Issues

1. **"SSL enabled but SSL_CERT_PATH or SSL_KEY_PATH not configured"**
   - Add the SSL variables to your `.env` file
   - Ensure the file paths are correct

2. **"SSL certificate file not found"**
   - Verify the certificate file path exists
   - Check file permissions (certificate should be readable)
   - Use absolute paths if relative paths don't work

3. **"Failed to create SSL context"**
   - Verify certificate and key files are valid
   - Ensure private key matches the certificate
   - Check file permissions (private key should be 600 on Linux/macOS)

4. **Browser shows "Connection not secure" warning**
   - Normal for self-signed certificates
   - Click "Advanced" and "Proceed" for development
   - Use CA-signed certificates for production

### Testing SSL Configuration

#### Test Certificate Validity:

**Windows (PowerShell):**
```powershell
# Test certificate file
Get-PfxCertificate -FilePath "certs\localhost.crt"

# Test WebSocket connection
# Install wscat: npm install -g wscat
wscat -c wss://localhost:4000
```

**Linux/macOS:**
```bash
# Test certificate details
openssl x509 -in certs/localhost.crt -text -noout

# Test private key
openssl rsa -in certs/localhost.key -check

# Test WebSocket connection
# Install wscat: npm install -g wscat
wscat -c wss://localhost:4000
```

### Logs and Monitoring

The server will log SSL status on startup:
```
✅ SSL context created successfully
   Certificate: certs/localhost.crt
   Private Key: certs/localhost.key
🔒 SSL/WSS enabled for command WebSocket server
🔒 SSL/WSS enabled for LiveView WebSocket server
```

## API Endpoints

### GET /websocket/info

Returns WebSocket connection information:

```json
{
    "status": "success",
    "websocket_urls": {
        "command_url": "wss://hostname:4000",
        "liveview_url": "wss://hostname:8000",
        "ssl_enabled": true
    },
    "ssl_enabled": true,
    "command_port": 4000,
    "liveview_port": 8000
}
```

## Best Practices

1. **Development**:
   - Use self-signed certificates
   - Set up automated certificate generation in development scripts
   - Document SSL setup in your project README

2. **Production**:
   - Use certificates from trusted CAs
   - Implement certificate renewal automation
   - Monitor certificate expiration
   - Use environment variables for configuration
   - Never commit private keys to version control

3. **Mixed Environments**:
   - Use environment-specific configuration files
   - Consider using Docker secrets or orchestration platform secrets
   - Implement health checks that verify SSL configuration

## Migration Guide

### From WS to WSS

1. **Phase 1**: Set up certificates and configure SSL
2. **Phase 2**: Test with SSL enabled
3. **Phase 3**: Update client applications to use WSS URLs
4. **Phase 4**: Monitor and verify all connections are encrypted

### Rollback Plan

If issues occur:
1. Set `SSL_ENABLED=false`
2. Restart the application
3. Clients will automatically fall back to `ws://` connections