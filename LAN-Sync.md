BitLynq's LAN Sync feature enables automatic discovery and sharing of torrents across devices on your local network. Share completed downloads instantly without internet bandwidth usage.

## 🌐 Overview

### How LAN Sync Works

1. **Auto-Discovery**: Devices running BitLynq automatically discover each other using mDNS/Zeroconf
2. **Secure Sharing**: Encrypted file transfers between trusted devices
3. **Bandwidth Optimization**: Local transfers use full LAN speed (no internet usage)
4. **Smart Routing**: Files transfer directly between devices without cloud storage

### Key Features

- ✅ **Zero-configuration discovery** via mDNS/Bonjour
- ✅ **Encrypted transfers** with optional authentication
- ✅ **Bandwidth control** for LAN traffic management
- ✅ **Selective sharing** - choose what to share with whom
- ✅ **Progress tracking** with real-time transfer monitoring
- ✅ **Conflict resolution** for duplicate files

## 🔧 Basic Setup

### Enable LAN Sync

```bash
# In your .env file
LAN_SYNC_ENABLED=true
LAN_SYNC_PORT=8001
DEVICE_NAME=BitLynq-$(hostname)

# Network discovery
MDNS_SERVICE_NAME=_bitlynq._tcp
MDNS_DISCOVERY_TIMEOUT=30
MDNS_ANNOUNCE_INTERVAL=60
```

### Firewall Configuration

**Linux (UFW)**:
```bash
# Allow LAN Sync port
sudo ufw allow 8001/tcp

# Allow mDNS discovery
sudo ufw allow 5353/udp
```

**Windows (PowerShell as Admin)**:
```powershell
# Allow BitLynq LAN Sync
New-NetFirewallRule -DisplayName "BitLynq LAN Sync" -Direction Inbound -Port 8001 -Protocol TCP -Action Allow

# Allow mDNS (Bonjour)
New-NetFirewallRule -DisplayName "mDNS" -Direction Inbound -Port 5353 -Protocol UDP -Action Allow
```

**macOS**:
```bash
# macOS typically allows mDNS by default
# Check System Preferences > Security & Privacy > Firewall
```

### Docker Network Configuration

For Docker deployments, ensure containers can discover each other:

```yaml
# docker-compose.yml
version: '3.8'
services:
  backend:
    ports:
      - "8001:8001"  # LAN Sync port
      - "5353:5353/udp"  # mDNS discovery
    environment:
      - LAN_SYNC_ENABLED=true
    networks:
      - bitlynq_network

networks:
  bitlynq_network:
    driver: bridge
```

## 🔍 Device Discovery

### Automatic Discovery

BitLynq automatically discovers other instances on your network:

1. **Service Announcement**: Each device announces itself via mDNS
2. **Service Discovery**: Devices scan for other BitLynq instances
3. **Capability Exchange**: Devices share what content they have
4. **Trust Establishment**: Optional authentication handshake

### Manual Device Addition

Add devices manually if auto-discovery fails:

```bash
# Via API
curl -X POST "http://localhost:8000/peer/add" \
  -H "Authorization: Bearer your-api-key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Living Room BitLynq",
    "ip": "192.168.1.100",
    "port": 8001
  }'
```

### Discovery Troubleshooting

**Common Issues**:

1. **Firewall Blocking**: Ensure ports 8001/tcp and 5353/udp are open
2. **Different Subnets**: Devices must be on same subnet for mDNS
3. **Network Isolation**: Some routers isolate wireless clients
4. **VPN Interference**: VPNs may block local discovery

**Debugging**:
```bash
# Check if mDNS is working
avahi-browse -rt _bitlynq._tcp  # Linux
dns-sd -B _bitlynq._tcp         # macOS

# Test direct connection
curl "http://192.168.1.100:8001/peer/info"
```

## 🔐 Security Configuration

### Authentication Methods

**Shared Secret** (Recommended):
```bash
# Same secret on all trusted devices
LAN_AUTH_REQUIRED=true
LAN_SHARED_SECRET=your-super-secret-lan-key-change-this
LAN_AUTH_METHOD=shared_secret
```

**API Key Based**:
```bash
# Each device has unique API key
LAN_AUTH_REQUIRED=true
LAN_AUTH_METHOD=api_key
LAN_TRUSTED_KEYS=["device1-key", "device2-key", "device3-key"]
```

**IP Whitelist**:
```bash
# Only allow specific IP addresses
LAN_WHITELIST_ENABLED=true
LAN_WHITELIST_IPS=["192.168.1.100", "192.168.1.101", "192.168.1.102"]
```

### Encryption

```bash
# Enable transfer encryption
LAN_ENCRYPTION_ENABLED=true
LAN_ENCRYPTION_METHOD=AES256        # AES256, ChaCha20
LAN_ENCRYPTION_KEY_SIZE=256

# TLS for API communication
LAN_USE_TLS=true
LAN_TLS_CERT_PATH=./certs/lan.crt
LAN_TLS_KEY_PATH=./certs/lan.key
```

## 📁 Content Sharing

### Share Configuration

```bash
# What to share
LAN_SHARE_COMPLETED=true            # Share completed torrents
LAN_SHARE_SEEDING=true              # Share seeding torrents
LAN_SHARE_DOWNLOADING=false         # Don't share incomplete downloads

# Share filters
LAN_SHARE_MIN_SIZE=0                # Minimum file size to share
LAN_SHARE_MAX_SIZE=0                # Maximum file size (0 = unlimited)
LAN_SHARE_CATEGORIES=["Movies", "TV", "Music"]  # Categories to share
```

### Privacy Controls

```bash
# Per-device sharing rules
LAN_SHARING_RULES={
  "192.168.1.100": {
    "categories": ["Movies", "TV"],
    "max_size": 5368709120,         # 5GB limit
    "trusted": true
  },
  "192.168.1.101": {
    "categories": ["Music"],
    "max_size": 1073741824,         # 1GB limit
    "trusted": false
  }
}
```

### Content Discovery

**Browse Peer Content**:
```bash
# List what a peer is sharing
curl "http://localhost:8000/peer/192.168.1.100/torrents" \
  -H "Authorization: Bearer your-api-key"

# Search across all peers
curl "http://localhost:8000/peer/search?q=movie+name" \
  -H "Authorization: Bearer your-api-key"
```

## 📥 File Transfer

### Transfer Modes

**Direct Transfer** (Default):
- Files transfer directly between devices
- Fastest method for local network
- Both devices must be online

**Store-and-Forward**:
- Intermediate device stores files temporarily
- Useful when target device is offline
- Requires sufficient storage on intermediate device

```bash
# Transfer configuration
LAN_TRANSFER_MODE=direct            # direct, store_forward, hybrid
LAN_STORE_FORWARD_CACHE_SIZE=10737418240  # 10GB cache
LAN_STORE_FORWARD_TTL=86400         # 24 hours
```

### Bandwidth Management

```bash
# Transfer limits
LAN_BANDWIDTH_LIMIT=0               # Unlimited local transfers
LAN_MAX_CONCURRENT_TRANSFERS=5      # Per peer
LAN_TRANSFER_CHUNK_SIZE=1048576     # 1MB chunks

# Quality of Service
LAN_QOS_ENABLED=true
LAN_QOS_PRIORITY=high               # high, normal, low
LAN_QOS_DSCP_MARK=46               # DSCP marking for network QoS
```

### Transfer Process

```bash
# Initiate transfer from peer
curl -X POST "http://localhost:8000/peer/192.168.1.100/pull/abc123hash" \
  -H "Authorization: Bearer your-api-key"

# Check transfer status
curl "http://localhost:8000/transfers" \
  -H "Authorization: Bearer your-api-key"
```

## 🎛️ Advanced Configuration

### Network Settings

```bash
# Network interface binding
LAN_BIND_INTERFACE=eth0             # Specific interface
LAN_BIND_ADDRESS=192.168.1.50       # Specific IP address

# Port range for transfers
LAN_TRANSFER_PORT_RANGE=8002-8020
LAN_PORT_ALLOCATION=sequential      # sequential, random

# Network timeouts
LAN_CONNECTION_TIMEOUT=30           # Connection establishment
LAN_TRANSFER_TIMEOUT=300            # Per-chunk timeout
LAN_IDLE_TIMEOUT=60                # Idle connection timeout
```

### Performance Tuning

```bash
# TCP settings
LAN_TCP_NODELAY=true               # Disable Nagle's algorithm
LAN_TCP_KEEPALIVE=true             # Enable keepalive
LAN_TCP_WINDOW_SIZE=65536          # TCP window size

# Transfer optimization
LAN_COMPRESSION_ENABLED=false      # Compress during transfer
LAN_COMPRESSION_LEVEL=6            # gzip compression level
LAN_PARALLEL_STREAMS=1             # Parallel transfer streams
```

### Caching and Storage

```bash
# Local cache for frequently accessed files
LAN_CACHE_ENABLED=true
LAN_CACHE_SIZE=5368709120          # 5GB cache
LAN_CACHE_TTL=604800               # 7 days
LAN_CACHE_LOCATION=./cache/lan/

# Temporary storage for transfers
LAN_TEMP_DIR=./temp/transfers/
LAN_CLEANUP_TEMP_FILES=true
LAN_TEMP_FILE_TTL=3600             # 1 hour
```

## 📱 Using LAN Sync Interface

### Web Interface

1. **Navigate to LAN Sync** page in BitLynq UI
2. **View Discovered Peers** - see all available devices
3. **Browse Peer Content** - explore what others are sharing
4. **Initiate Transfers** - pull files from other devices

### Peer Management

**Peer Actions**:
- **Connect**: Establish connection to discovered peer
- **Browse**: View shared content on peer device
- **Pull**: Download files from peer
- **Block**: Prevent connections from specific peer
- **Trust**: Mark peer as trusted for full access

### Transfer Monitoring

**Real-time Updates**:
- Transfer progress bars
- Network speed indicators
- ETA calculations
- Error notifications

## 🔄 Sync Strategies

### Automatic Sync

```bash
# Auto-sync configuration
LAN_AUTO_SYNC_ENABLED=true
LAN_AUTO_SYNC_INTERVAL=300          # Check every 5 minutes
LAN_AUTO_SYNC_CATEGORIES=["Movies", "TV"]

# Sync rules
LAN_SYNC_NEWER_ONLY=true            # Only sync newer files
LAN_SYNC_CHECKSUM_VERIFY=true       # Verify file integrity
LAN_SYNC_CONFLICT_RESOLUTION=newer  # newer, larger, manual
```

### Selective Sync

```bash
# Include/exclude patterns
LAN_SYNC_INCLUDE_PATTERNS=["*.mkv", "*.mp4", "*.avi"]
LAN_SYNC_EXCLUDE_PATTERNS=["*.nfo", "*.txt", "sample.*"]

# Size filters
LAN_SYNC_MIN_FILE_SIZE=10485760     # 10MB minimum
LAN_SYNC_MAX_FILE_SIZE=0            # No maximum
```

## 📊 Monitoring and Analytics

### Transfer Statistics

```bash
# LAN transfer stats
curl "http://localhost:8000/lan/stats" \
  -H "Authorization: Bearer your-api-key"

# Per-peer statistics
curl "http://localhost:8000/lan/stats/peers" \
  -H "Authorization: Bearer your-api-key"
```

### Network Health

```bash
# Network topology discovery
curl "http://localhost:8000/lan/topology" \
  -H "Authorization: Bearer your-api-key"

# Bandwidth utilization
curl "http://localhost:8000/lan/bandwidth" \
  -H "Authorization: Bearer your-api-key"
```

## 🔧 Troubleshooting

### Common Issues

**Devices Not Discovering Each Other**:
1. Check firewall settings (ports 8001, 5353)
2. Verify devices are on same subnet
3. Restart mDNS service: `sudo systemctl restart avahi-daemon`
4. Check for VPN interference

**Slow Transfer Speeds**:
1. Check network congestion
2. Adjust `LAN_TRANSFER_CHUNK_SIZE`
3. Enable `LAN_TCP_NODELAY`
4. Increase `LAN_MAX_CONCURRENT_TRANSFERS`

**Authentication Failures**:
1. Verify `LAN_SHARED_SECRET` matches on all devices
2. Check system clocks are synchronized
3. Review `LAN_WHITELIST_IPS` configuration

**Transfers Failing**:
1. Check available disk space
2. Verify file permissions
3. Review transfer timeouts
4. Check network stability

### Debug Tools

```bash
# Test peer connectivity
curl "http://192.168.1.100:8001/health"

# Check mDNS resolution
dig @224.0.0.251 -p 5353 _bitlynq._tcp.local PTR

# Monitor network traffic
sudo tcpdump -i eth0 port 8001

# View detailed logs
docker-compose logs -f backend | grep -i "lan\|peer\|mdns"
```

### Performance Monitoring

```bash
# Network interface statistics
cat /proc/net/dev

# TCP connection states
ss -tuln | grep 8001

# System resource usage
top -p $(pgrep -f bitlynq)
```

## 🌍 Multi-Location Setup

### Site-to-Site Sync

For multiple locations (home, office, etc.):

```bash
# VPN configuration for cross-site sync
LAN_VPN_ENABLED=true
LAN_VPN_NETWORKS=["192.168.1.0/24", "10.0.0.0/24"]
LAN_VPN_DISCOVERY_BROADCAST=true

# Site-specific settings
LAN_SITE_NAME=home_office
LAN_SITE_PRIORITY=1                 # Higher priority sites sync first
```

### Hierarchical Sync

```bash
# Hub-and-spoke topology
LAN_TOPOLOGY=hub_spoke              # mesh, hub_spoke, chain
LAN_HUB_NODES=["192.168.1.100"]    # Designated hub nodes
LAN_SYNC_DEPTH=2                   # Maximum hops for sync
```

## 🆘 Getting Help

### Documentation Resources

- **Network Setup Guides**: Router-specific configuration help
- **VPN Integration**: Setting up cross-site sync
- **Performance Tuning**: Optimizing for your network

### Community Support

- **GitHub Issues**: [[Report LAN sync issues](https://github.com/adityasanehi/bitlynq-torrent-client/issues)](https://github.com/adityasanehi/bitlynq-torrent-client/issues)
- **Community Forum**: [[Network configuration help](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)
- **Discord/Slack**: Real-time community support

---

**Next Steps**:
- Explore the [[API](https://github.com/adityasanehi/bitlynq-client/wiki/API)](API) for custom LAN sync integrations
- Set up [[Cloud Uploads](https://github.com/adityasanehi/bitlynq-client/wiki/Cloud-Uploads)](Cloud-Uploads) for off-site backup
- Configure monitoring and alerting