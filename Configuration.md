BitLynq uses environment variables for configuration. This guide covers all available settings and how to customize your installation.

## 📁 Configuration Files

### Primary Configuration

- **`.env`** - Main configuration file (Docker and manual)
- **`.env.docker`** - Template for Docker installations
- **`docker-compose.yml`** - Container orchestration settings

### Location

```
bitlynq-torrent-client/
├── .env                 # Your active configuration
├── .env.docker          # Template (copy to .env)
└── docker-compose.yml   # Docker settings
```

## 🔧 Core Settings

### API Configuration

```bash
# API Authentication
API_KEY=your-secret-key-change-this-in-production

# Server Settings
HOST=0.0.0.0        # Bind to all interfaces
PORT=8000           # Backend port

# CORS Settings (for production)
CORS_ORIGINS=["http://localhost:3000", "https://your-domain.com"]
```

**Security Note**: Always change the default API key before deploying to production!

### Download Settings

```bash
# Download Directory
DOWNLOAD_PATH=./downloads    # Relative to backend/

# Speed Limits (bytes/second, 0 = unlimited)
MAX_DOWNLOAD_RATE=0         # No download limit
MAX_UPLOAD_RATE=1048576     # 1 MB/s upload limit

# Torrent Settings
SEED_RATIO_LIMIT=2.0        # Stop seeding at 2:1 ratio
SEED_TIME_LIMIT=86400       # Seed for 24 hours max
AUTO_MANAGE_TORRENTS=true   # Auto start/stop torrents
```

### Database Configuration

```bash
# SQLite Database
DATABASE_URL=sqlite+aiosqlite:///./data/bitlynq.db
DATABASE_POOL_SIZE=20
DATABASE_POOL_OVERFLOW=30

# Database Maintenance
AUTO_VACUUM=true           # Automatic database cleanup
BACKUP_ENABLED=true        # Daily database backups
BACKUP_RETENTION_DAYS=7    # Keep backups for 7 days
```

## 🌐 Frontend Configuration

### React Environment Variables

```bash
# Backend Connection
VITE_API_URL=http://localhost:8000
VITE_WS_HOST=localhost
VITE_WS_PORT=8000
VITE_API_KEY=your-secret-key-change-this-in-production

# UI Settings
VITE_THEME=dark            # dark | light | auto
VITE_UPDATE_INTERVAL=2000  # WebSocket update interval (ms)
VITE_TOAST_DURATION=4000   # Notification duration (ms)

# Features
VITE_ENABLE_ANALYTICS=false
VITE_ENABLE_SENTRY=false
VITE_DEBUG_MODE=false
```

### Production Frontend

For production deployments:

```bash
# Production API URL
VITE_API_URL=https://api.your-domain.com
VITE_WS_HOST=api.your-domain.com
VITE_WS_PORT=443

# Security
VITE_API_KEY=${API_KEY}    # Use same key as backend
```

## ☁️ Cloud Storage Configuration

### Google Drive

1. **Create Google Cloud Project**:
   - Visit [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/)
   - Create new project or select existing
   - Enable Google Drive API

2. **Create Credentials**:
   - Go to "Credentials" → "Create Credentials" → "Desktop Application"
   - Download JSON file

3. **Configure BitLynq**:
   ```bash
   # Google Drive Settings
   GDRIVE_ENABLED=true
   GDRIVE_CREDENTIALS_PATH=./credentials/gdrive_credentials.json
   GDRIVE_FOLDER_NAME=BitLynq Downloads
   GDRIVE_AUTO_UPLOAD=true
   GDRIVE_UPLOAD_COMPLETED=true    # Upload completed torrents
   GDRIVE_UPLOAD_SEEDING=false     # Don't upload seeding torrents
   ```

### AWS S3

```bash
# AWS S3 Configuration
S3_ENABLED=true
S3_ACCESS_KEY=your_access_key_here
S3_SECRET_KEY=your_secret_key_here
S3_BUCKET=your-bucket-name
S3_REGION=us-east-1

# S3 Advanced Settings
S3_ENDPOINT_URL=                    # For S3-compatible services
S3_USE_SSL=true
S3_MULTIPART_THRESHOLD=67108864     # 64MB multipart threshold
S3_MAX_CONCURRENCY=10
S3_MAX_BANDWIDTH=                   # Bandwidth limit (bytes/s)

# S3 Upload Options
S3_STORAGE_CLASS=STANDARD           # STANDARD, IA, GLACIER, etc.
S3_ENCRYPTION=AES256                # Server-side encryption
S3_PREFIX=bitlynq/                  # Object key prefix
```

### WebDAV

```bash
# WebDAV Configuration
WEBDAV_ENABLED=true
WEBDAV_URL=https://your-webdav-server.com
WEBDAV_USERNAME=your_username
WEBDAV_PASSWORD=your_password

# WebDAV Settings
WEBDAV_VERIFY_SSL=true
WEBDAV_TIMEOUT=30
WEBDAV_CHUNK_SIZE=8388608          # 8MB chunks
WEBDAV_ROOT_PATH=/bitlynq/         # Remote directory
```

## 🏠 LAN Sync Configuration

### Network Discovery

```bash
# LAN Sync Settings
LAN_SYNC_ENABLED=true
LAN_SYNC_PORT=8001
DEVICE_NAME=BitLynq-$(hostname)     # Unique device identifier

# mDNS Settings
MDNS_SERVICE_NAME=_bitlynq._tcp
MDNS_DISCOVERY_TIMEOUT=30
MDNS_ANNOUNCE_INTERVAL=60

# LAN Transfer
LAN_MAX_PEERS=10
LAN_TRANSFER_PORT_RANGE=8002-8020
LAN_ENCRYPTION_ENABLED=true
LAN_BANDWIDTH_LIMIT=0              # Unlimited LAN speed
```

### Security

```bash
# LAN Security
LAN_AUTH_REQUIRED=true
LAN_SHARED_SECRET=your-lan-secret   # Shared between devices
LAN_WHITELIST_ENABLED=false
LAN_WHITELIST_IPS=["192.168.1.100", "192.168.1.101"]
```

## 🔐 Security & Privacy

### Privacy Settings

```bash
# Privacy Configuration
USE_PROXY=false
PROXY_TYPE=socks5                  # socks5 | http | https
PROXY_HOST=127.0.0.1
PROXY_PORT=9050                    # Tor default port
PROXY_USERNAME=
PROXY_PASSWORD=

# DHT & Peer Discovery
ENABLE_DHT=true
ENABLE_LSD=true                    # Local Service Discovery
ENABLE_UPnP=true                   # Universal Plug and Play
ENABLE_NATPMP=true                 # NAT Port Mapping

# IP Filtering
IP_FILTER_ENABLED=false
IP_FILTER_URL=https://example.com/blocklist.txt
IP_FILTER_UPDATE_INTERVAL=86400    # Update daily
```

### Authentication

```bash
# API Security
JWT_SECRET_KEY=your-jwt-secret-change-this
JWT_ALGORITHM=HS256
JWT_EXPIRY_HOURS=24

# Rate Limiting
RATE_LIMIT_ENABLED=true
RATE_LIMIT_REQUESTS=100            # Requests per minute
RATE_LIMIT_WINDOW=60               # Window in seconds

# CORS Security
CORS_ALLOW_CREDENTIALS=true
CORS_ALLOW_METHODS=["GET", "POST", "PUT", "DELETE"]
CORS_ALLOW_HEADERS=["*"]
```

## 📊 Logging & Monitoring

### Log Configuration

```bash
# Logging Settings
LOG_LEVEL=INFO                     # DEBUG, INFO, WARNING, ERROR
LOG_FORMAT=json                    # json | text
LOG_FILE=./logs/bitlynq.log
LOG_MAX_SIZE=10485760              # 10MB per file
LOG_BACKUP_COUNT=5                 # Keep 5 old files

# Component Logging
LOG_TORRENTS=true
LOG_WEBSOCKET=true
LOG_API_REQUESTS=true
LOG_CLOUD_UPLOADS=true
LOG_LAN_SYNC=true
```

### Monitoring

```bash
# Health Checks
HEALTH_CHECK_ENABLED=true
HEALTH_CHECK_INTERVAL=30           # Seconds

# Metrics
METRICS_ENABLED=false
METRICS_PORT=9090                  # Prometheus metrics port
METRICS_PATH=/metrics
```

## 🎛️ Advanced Settings

### Performance Tuning

```bash
# libtorrent Settings
LT_SESSION_SETTINGS={
    "listen_interfaces": "0.0.0.0:6881",
    "dht_bootstrap_nodes": "router.bittorrent.com:6881",
    "user_agent": "BitLynq/1.0",
    "peer_fingerprint": "-BL0100-",
    "connections_limit": 200,
    "upload_rate_limit": 0,
    "download_rate_limit": 0
}

# WebSocket Settings
WS_HEARTBEAT_INTERVAL=30
WS_MAX_CONNECTIONS=100
WS_MESSAGE_SIZE_LIMIT=1048576      # 1MB

# Database Performance
DB_CONNECTION_POOL_SIZE=20
DB_CONNECTION_POOL_OVERFLOW=30
DB_CONNECTION_POOL_TIMEOUT=30
```

### Development Settings

```bash
# Development Mode
DEBUG=false
RELOAD=false                       # Auto-reload on code changes
PROFILING_ENABLED=false

# Testing
TEST_MODE=false
MOCK_TORRENTS=false               # Use mock data for testing
MOCK_CLOUD_UPLOADS=false
```

## 🚀 Production Configuration

### Production Checklist

```bash
# Security
API_KEY=generate-strong-random-key-here
JWT_SECRET_KEY=generate-strong-jwt-secret-here
DEBUG=false
CORS_ORIGINS=["https://your-domain.com"]

# Performance
LOG_LEVEL=WARNING
METRICS_ENABLED=true

# Storage
DOWNLOAD_PATH=/opt/bitlynq/downloads
DATABASE_URL=sqlite+aiosqlite:///./data/bitlynq.db

# Backup
BACKUP_ENABLED=true
BACKUP_LOCATION=/opt/bitlynq/backups
```

### Docker Production Override

Create `docker-compose.prod.yml`:

```yaml
version: '3.8'
services:
  backend:
    environment:
      - DEBUG=false
      - LOG_LEVEL=WARNING
    volumes:
      - /opt/bitlynq/downloads:/app/downloads
      - /opt/bitlynq/data:/app/data
      - /opt/bitlynq/logs:/app/logs
  
  frontend:
    environment:
      - VITE_API_URL=https://api.your-domain.com
```

Deploy with:
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 🔄 Configuration Management

### Environment Loading Order

1. System environment variables
2. `.env` file in project root
3. Docker environment variables
4. Default values in `config.py`

### Validation

BitLynq validates configuration on startup:

```bash
# Check configuration
docker-compose exec backend python -c "from config import settings; print('Config valid!')"
```

### Configuration Backup

```bash
# Backup current configuration
cp .env .env.backup.$(date +%Y%m%d)

# Restore configuration
cp .env.backup.20241201 .env
```

## 🆘 Troubleshooting Configuration

### Common Issues

**API Key Mismatch**:
- Ensure frontend and backend use same `API_KEY`
- Check WebSocket authentication in browser console

**Path Issues**:
- Use absolute paths in production
- Ensure directories exist and have proper permissions

**Cloud Provider Errors**:
- Verify credentials are correct
- Check internet connectivity
- Test with provider's official tools first

**Database Errors**:
- Ensure `data/` directory exists
- Check file permissions
- Verify SQLite is accessible

### Debugging

Enable debug mode:
```bash
DEBUG=true
LOG_LEVEL=DEBUG
```

Check configuration values:
```bash
docker-compose exec backend python -c "
from config import settings
import pprint
pprint.pprint(settings.dict())
"
```

---

**Next**: Set up [[Cloud Uploads](https://github.com/adityasanehi/bitlynq-client/wiki/Cloud-Uploads)](Cloud-Uploads) or configure [[LAN Sync](https://github.com/adityasanehi/bitlynq-client/wiki/LAN-Sync)](LAN-Sync)