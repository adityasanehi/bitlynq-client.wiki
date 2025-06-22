## 🐳 Docker Installation (Recommended)

Docker provides the easiest and most reliable way to run BitLynq, eliminating dependency conflicts and ensuring consistent behavior across platforms.

### Prerequisites

- **Docker** 20.10+ ([[Install Docker](https://docs.docker.com/get-docker/)](https://docs.docker.com/get-docker/))
- **Docker Compose** 2.0+ (included with Docker Desktop)
- **2GB+ free disk space**
- **Ports 3000 and 8000** available

### Quick Setup (One Command)

```bash
git clone https://github.com/adityasanehi/bitlynq-torrent-client.git
cd bitlynq-torrent-client
chmod +x setup-docker.sh && ./setup-docker.sh
```

This script will:
- Create necessary directories (`downloads`, `data`, `logs`)
- Copy environment template
- Build and start all containers
- Verify the installation

### Manual Docker Setup

If you prefer step-by-step control:

```bash
# 1. Clone the repository
git clone https://github.com/adityasanehi/bitlynq-torrent-client.git
cd bitlynq-torrent-client

# 2. Create required directories
mkdir -p downloads data logs

# 3. Copy environment configuration
cp .env.docker .env

# 4. Build and start containers
docker-compose up -d --build

# 5. Check container status
docker-compose ps
```

### Verify Installation

After setup, verify everything is working:

1. **Frontend**: Open http://localhost:3000
   - Should show BitLynq dashboard
   - Connection status should show "Live" (WebSocket connected)

2. **Backend API**: Visit http://localhost:8000/docs
   - Should display Swagger API documentation

3. **Health Check**: 
   ```bash
   curl http://localhost:8000/health
   ```

## 🔧 Manual Installation (Advanced)

For development or custom deployments, you can install BitLynq manually.

### Prerequisites

- **Python 3.11+** with pip
- **Node.js 18+** with npm
- **libtorrent 2.0+** development headers
- **Build tools** (gcc, make, etc.)

### Backend Setup

1. **Clone and navigate to backend**:
   ```bash
   git clone https://github.com/adityasanehi/bitlynq-torrent-client.git
   cd bitlynq-torrent-client/backend
   ```

2. **Create Python environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install libtorrent** (OS-specific):

   **Ubuntu/Debian:**
   ```bash
   sudo apt update
   sudo apt install python3-libtorrent-dev
   ```

   **macOS:**
   ```bash
   brew install libtorrent-rasterbar
   ```

   **Windows:**
   ```bash
   # Use pre-built wheel from PyPI
   pip install libtorrent
   ```

4. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Configure environment**:
   ```bash
   cp .env.example .env
   # Edit .env with your settings (see Configuration page)
   ```

6. **Create directories**:
   ```bash
   mkdir -p ../downloads ../data ../logs
   ```

7. **Start backend**:
   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

### Frontend Setup

1. **Navigate to frontend**:
   ```bash
   cd ../frontend
   ```

2. **Install Node.js dependencies**:
   ```bash
   npm install
   ```

3. **Configure environment**:
   ```bash
   cp .env.example .env.local
   # Edit .env.local with backend URL
   ```

4. **Start development server**:
   ```bash
   npm run dev
   ```

## 📦 Platform-Specific Notes

### Windows

- **Docker Desktop** is recommended over Docker Toolbox
- **WSL2** backend provides better performance
- **Windows Defender** may flag torrent activity (add exclusions)

### macOS

- **Docker Desktop** works well on both Intel and Apple Silicon
- **Homebrew** simplifies dependency installation
- **Gatekeeper** may require manual approval for Docker

### Linux

- **Docker Engine** is sufficient (Docker Desktop optional)
- **UFW/iptables** may need port configuration
- **SELinux** contexts may need adjustment on RHEL/CentOS

## 🔍 Troubleshooting Installation

### Docker Issues

**Containers won't start:**
```bash
# Check Docker daemon
docker --version
docker info

# View container logs
docker-compose logs -f

# Rebuild containers
docker-compose down
docker-compose up -d --build --force-recreate
```

**Port conflicts:**
```bash
# Check what's using ports
netstat -tulpn | grep :3000
netstat -tulpn | grep :8000

# Modify ports in docker-compose.yml if needed
```

**Permission errors:**
```bash
# Fix directory permissions
sudo chown -R $USER:$USER downloads data logs

# On SELinux systems
sudo setsebool -P container_manage_cgroup true
```

### Manual Installation Issues

**libtorrent compilation fails:**
```bash
# Install build dependencies
sudo apt install build-essential python3-dev libboost-all-dev

# For specific libtorrent version
pip install libtorrent==2.0.11
```

**Python dependency conflicts:**
```bash
# Use fresh virtual environment
rm -rf venv
python -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

**Node.js build fails:**
```bash
# Clear npm cache
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# Use specific Node version
nvm install 18
nvm use 18
```

### Firewall Configuration

**Linux (UFW):**
```bash
sudo ufw allow 3000/tcp
sudo ufw allow 8000/tcp
```

**Windows (PowerShell as Admin):**
```powershell
New-NetFirewallRule -DisplayName "BitLynq Frontend" -Direction Inbound -Port 3000 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "BitLynq Backend" -Direction Inbound -Port 8000 -Protocol TCP -Action Allow
```

## 🔄 Updating BitLynq

### Docker Update

```bash
cd bitlynq-torrent-client

# Pull latest changes
git pull origin main

# Rebuild and restart
docker-compose down
docker-compose up -d --build
```

### Manual Update

```bash
# Update repository
git pull origin main

# Update backend dependencies
cd backend
source venv/bin/activate
pip install -r requirements.txt

# Update frontend dependencies
cd ../frontend
npm install

# Restart services
```

## 🔐 Security Considerations

1. **Change default API key** in `.env` before deploying
2. **Use HTTPS** in production with reverse proxy
3. **Configure firewall** to restrict access
4. **Regular updates** for security patches

## 📚 Next Steps

After successful installation:

1. **[[Configuration](https://github.com/adityasanehi/bitlynq-client/wiki/Configuration)](Configuration)** - Configure cloud storage, settings
2. **[[Cloud Uploads](https://github.com/adityasanehi/bitlynq-client/wiki/Cloud-Uploads)](Cloud-Uploads)** - Set up Google Drive, S3, WebDAV
3. **[[LAN Sync](https://github.com/adityasanehi/bitlynq-client/wiki/LAN-Sync)](LAN-Sync)** - Enable local network sharing
4. **[[API](https://github.com/adityasanehi/bitlynq-client/wiki/API)](API)** - Explore the REST API and WebSocket events

## 🆘 Getting Help

If you encounter issues:

1. **Check logs**: `docker-compose logs -f` or check `logs/` directory
2. **GitHub Issues**: [[Report bugs](https://github.com/adityasanehi/bitlynq-torrent-client/issues)](https://github.com/adityasanehi/bitlynq-torrent-client/issues)
3. **Discussions**: [[Community help](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)

---

**✅ Status**: Installation complete? You should see BitLynq running at http://localhost:3000 with a "Live" WebSocket connection!