BitLynq supports automatic uploading of completed torrents to multiple cloud storage providers. This guide covers setup, configuration, and usage for Google Drive, AWS S3, and WebDAV.

## 🌤️ Overview

### Supported Providers

- **Google Drive** - OAuth authentication, unlimited storage (with workspace)
- **AWS S3** - Enterprise-grade object storage with multipart uploads
- **WebDAV** - Self-hosted solutions (Nextcloud, ownCloud, etc.)

### Features

- ✅ **Automatic uploads** when torrents complete
- ✅ **Manual upload triggers** for any completed/seeding torrent
- ✅ **Progress tracking** with real-time notifications
- ✅ **Resume capability** for interrupted uploads
- ✅ **Folder organization** with customizable structures
- ✅ **Multiple providers** can be enabled simultaneously

## 📁 Google Drive Setup

### Step 1: Create Google Cloud Project

1. **Visit Google Cloud Console**: https://console.cloud.google.com/
2. **Create Project**:
   - Click "New Project"
   - Name: "BitLynq Torrent Client"
   - Click "Create"

3. **Enable Google Drive API**:
   - Go to "APIs & Services" → "Library"
   - Search "Google Drive API"
   - Click "Enable"

### Step 2: Create Credentials

1. **Go to Credentials**:
   - "APIs & Services" → "Credentials"
   - Click "Create Credentials" → "OAuth client ID"

2. **Configure OAuth Consent**:
   - User Type: "External" (for personal use)
   - App name: "BitLynq"
   - User support email: your email
   - Scopes: Add `../auth/drive.file`

3. **Create OAuth Client**:
   - Application type: "Desktop application"
   - Name: "BitLynq Desktop"
   - Click "Create"

4. **Download Credentials**:
   - Click download button (JSON file)
   - Save as `credentials/gdrive_credentials.json`

### Step 3: Configure BitLynq

```bash
# In your .env file
GDRIVE_ENABLED=true
GDRIVE_CREDENTIALS_PATH=./credentials/gdrive_credentials.json
GDRIVE_FOLDER_NAME=BitLynq Downloads
GDRIVE_AUTO_UPLOAD=true
GDRIVE_UPLOAD_COMPLETED=true
GDRIVE_UPLOAD_SEEDING=false
```

### Step 4: First-Time Authentication

1. **Start BitLynq** and navigate to Cloud Sync page
2. **Test Google Drive connection** - this will open browser for OAuth
3. **Grant permissions** to access Google Drive
4. **Verify connection** - should show "Connected" status

### Google Drive Configuration Options

```bash
# Advanced Google Drive Settings
GDRIVE_FOLDER_NAME=BitLynq Downloads    # Root folder name
GDRIVE_ORGANIZE_BY_DATE=true            # Create YYYY/MM subfolders
GDRIVE_ORGANIZE_BY_SIZE=false           # Create size-based folders
GDRIVE_MAX_UPLOAD_SIZE=0                # 0 = no limit
GDRIVE_COMPRESS_BEFORE_UPLOAD=false
GDRIVE_DELETE_AFTER_UPLOAD=false        # Keep local files
GDRIVE_RETRY_ATTEMPTS=3
GDRIVE_RETRY_DELAY=5                    # Seconds between retries
```

## 🪣 AWS S3 Setup

### Step 1: Create S3 Bucket

1. **AWS Console**: https://s3.console.aws.amazon.com/
2. **Create Bucket**:
   - Name: `bitlynq-downloads-{unique-suffix}`
   - Region: Choose closest to you
   - Block public access: ✅ (recommended)
   - Versioning: Enable (optional)

### Step 2: Create IAM User

1. **IAM Console**: https://console.aws.amazon.com/iam/
2. **Create User**:
   - Username: `bitlynq-uploader`
   - Access type: "Programmatic access"

3. **Create Policy**:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:PutObject",
           "s3:PutObjectAcl",
           "s3:GetObject",
           "s3:DeleteObject",
           "s3:ListBucket"
         ],
         "Resource": [
           "arn:aws:s3:::your-bucket-name",
           "arn:aws:s3:::your-bucket-name/*"
         ]
       }
     ]
   }
   ```

4. **Attach Policy** to user and note down:
   - Access Key ID
   - Secret Access Key

### Step 3: Configure BitLynq

```bash
# AWS S3 Configuration
S3_ENABLED=true
S3_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
S3_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
S3_BUCKET=bitlynq-downloads-12345
S3_REGION=us-east-1

# Advanced S3 Settings
S3_ENDPOINT_URL=                        # For S3-compatible services
S3_USE_SSL=true
S3_MULTIPART_THRESHOLD=67108864         # 64MB multipart threshold
S3_MAX_CONCURRENCY=10
S3_STORAGE_CLASS=STANDARD               # STANDARD, IA, GLACIER
S3_ENCRYPTION=AES256
S3_PREFIX=torrents/                     # Object key prefix
```

### S3-Compatible Services

BitLynq works with S3-compatible services:

**DigitalOcean Spaces**:
```bash
S3_ENDPOINT_URL=https://nyc3.digitaloceanspaces.com
S3_REGION=nyc3
```

**Wasabi**:
```bash
S3_ENDPOINT_URL=https://s3.wasabisys.com
S3_REGION=us-east-1
```

**MinIO**:
```bash
S3_ENDPOINT_URL=http://your-minio-server:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
```

## 🌐 WebDAV Setup

### Nextcloud/ownCloud

1. **Create App Password**:
   - Go to Settings → Security
   - Create new app password for "BitLynq"

2. **Configure BitLynq**:
   ```bash
   WEBDAV_ENABLED=true
   WEBDAV_URL=https://your-nextcloud.com/remote.php/dav/files/username/
   WEBDAV_USERNAME=your_username
   WEBDAV_PASSWORD=your_app_password
   WEBDAV_ROOT_PATH=BitLynq/
   ```

### Other WebDAV Providers

**Box.com**:
```bash
WEBDAV_URL=https://dav.box.com/dav
WEBDAV_USERNAME=your_email@example.com
WEBDAV_PASSWORD=your_password
```

**4shared**:
```bash
WEBDAV_URL=https://webdav.4shared.com/
WEBDAV_USERNAME=your_username
WEBDAV_PASSWORD=your_password
```

### Self-Hosted WebDAV

**Apache with mod_dav**:
```apache
<Directory "/var/www/webdav">
    DAV On
    AuthType Basic
    AuthName "WebDAV"
    AuthUserFile /etc/apache2/.htpasswd
    Require valid-user
</Directory>
```

**nginx with dav module**:
```nginx
location /webdav/ {
    root /var/www/;
    dav_methods PUT DELETE MKCOL COPY MOVE;
    dav_ext_methods PROPFIND PROPPATCH LOCK UNLOCK;
    auth_basic "WebDAV";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

## 🎛️ Upload Management

### Automatic Uploads

Configure which torrents to automatically upload:

```bash
# Auto-upload settings
CLOUD_AUTO_UPLOAD=true
CLOUD_UPLOAD_COMPLETED=true            # Upload when torrent completes
CLOUD_UPLOAD_SEEDING=false             # Don't upload seeding torrents
CLOUD_MIN_SEED_RATIO=1.0               # Minimum ratio before upload
CLOUD_MIN_SEED_TIME=3600               # Minimum seed time (seconds)
```

### Manual Upload Triggers

Use the API to manually trigger uploads:

```bash
# Upload specific torrent to all enabled providers
curl -X POST "http://localhost:8000/cloud/upload/{torrent_hash}" \
  -H "Authorization: Bearer your-api-key"

# Upload to specific provider
curl -X POST "http://localhost:8000/cloud/upload/{torrent_hash}?provider=gdrive" \
  -H "Authorization: Bearer your-api-key"
```

### Upload Status Tracking

Monitor upload progress via WebSocket or API:

```bash
# Get upload history
curl "http://localhost:8000/cloud/uploads" \
  -H "Authorization: Bearer your-api-key"

# Get active uploads
curl "http://localhost:8000/cloud/uploads?status=uploading" \
  -H "Authorization: Bearer your-api-key"
```

## 📊 Upload Organization

### Folder Structure Options

**By Date**:
```
BitLynq Downloads/
├── 2024/
│   ├── 01/
│   │   ├── movie1.mkv
│   │   └── album1/
│   └── 02/
└── 2025/
```

**By Category**:
```
BitLynq Downloads/
├── Movies/
├── TV Shows/
├── Music/
├── Software/
└── Other/
```

**By Size**:
```
BitLynq Downloads/
├── Small (< 100MB)/
├── Medium (100MB - 1GB)/
├── Large (1GB - 5GB)/
└── XLarge (> 5GB)/
```

### Custom Organization

Configure custom folder structures:

```bash
# Custom folder template (supports variables)
CLOUD_FOLDER_TEMPLATE="{year}/{month}/{category}/{name}"

# Available variables:
# {year} - 2024
# {month} - 01, 02, etc.
# {day} - 01, 02, etc.
# {category} - Detected category (Movies, Music, etc.)
# {name} - Torrent name
# {size} - Small, Medium, Large, XLarge
# {hash} - Torrent hash (first 8 chars)
```

## 🔄 Upload Lifecycle

### Upload States

1. **Queued** - Waiting to start upload
2. **Uploading** - Currently transferring
3. **Completed** - Successfully uploaded
4. **Failed** - Upload failed (will retry)
5. **Cancelled** - Manually cancelled

### Upload Process

```mermaid
graph TD
    A[Torrent Completes] --> B{Auto Upload?}
    B -->|Yes| C[Queue Upload]
    B -->|No| D[Manual Trigger]
    D --> C
    C --> E[Start Upload]
    E --> F{Upload Success?}
    F -->|Yes| G[Mark Completed]
    F -->|No| H[Retry Logic]
    H -->|Retry| E
    H -->|Max Retries| I[Mark Failed]
    G --> J[Cleanup Local?]
    J -->|Yes| K[Delete Local Files]
    J -->|No| L[Keep Local Files]
```

## 🔧 Advanced Configuration

### Performance Tuning

```bash
# Upload Performance
CLOUD_MAX_CONCURRENT_UPLOADS=3          # Per provider
CLOUD_UPLOAD_CHUNK_SIZE=8388608         # 8MB chunks
CLOUD_UPLOAD_TIMEOUT=300                # 5 minutes per chunk
CLOUD_BANDWIDTH_LIMIT=0                 # Unlimited (bytes/s)

# Retry Configuration
CLOUD_RETRY_ATTEMPTS=3
CLOUD_RETRY_DELAY=5                     # Initial delay (seconds)
CLOUD_RETRY_BACKOFF=2                   # Exponential backoff multiplier
CLOUD_RETRY_MAX_DELAY=300               # Maximum delay between retries

# Connection Settings
CLOUD_CONNECTION_POOL_SIZE=10
CLOUD_CONNECTION_TIMEOUT=30
CLOUD_READ_TIMEOUT=300
```

### Error Handling

```bash
# Error Handling
CLOUD_FAIL_ON_DUPLICATE=false           # Skip if file exists
CLOUD_RESUME_UPLOADS=true               # Resume interrupted uploads
CLOUD_CLEANUP_ON_FAILURE=true          # Clean partial uploads
CLOUD_NOTIFY_ON_ERROR=true              # Send error notifications

# Validation
CLOUD_VERIFY_UPLOADS=true               # Verify file integrity
CLOUD_CHECKSUM_METHOD=sha256            # md5, sha1, sha256
```

## 📱 Using the Upload Interface

### Web Interface

1. **Navigate to Cloud Sync** page in BitLynq UI
2. **Configure Providers** - test connections and view status
3. **Upload Manager** - see active and completed uploads
4. **Manual Upload** - trigger uploads for specific torrents

### Upload Actions

**For Completed/Seeding Torrents**:
- Click **"Upload to Cloud"** button on torrent card
- Select specific provider or "All Providers"
- Monitor progress in upload queue

**Bulk Operations**:
- Select multiple torrents
- Click **"Upload Selected"**
- Choose providers and confirm

### Upload Queue Management

- **Pause Upload**: Temporarily stop without cancelling
- **Resume Upload**: Continue paused upload
- **Cancel Upload**: Stop and remove from queue
- **Retry Failed**: Manually retry failed uploads

## 🔍 Monitoring & Troubleshooting

### Real-time Monitoring

**WebSocket Events**:
```javascript
// Upload started
{
  "type": "cloud_upload_start",
  "hash": "abc123...",
  "provider": "gdrive",
  "filename": "movie.mkv"
}

// Upload progress
{
  "type": "cloud_upload_progress",
  "hash": "abc123...",
  "provider": "gdrive",
  "uploaded": 104857600,
  "total": 1073741824,
  "speed": 2097152,
  "eta": 450
}

// Upload completed
{
  "type": "cloud_upload_complete",
  "hash": "abc123...",
  "provider": "gdrive",
  "url": "https://drive.google.com/file/d/...",
  "size": 1073741824
}
```

### Log Analysis

```bash
# View upload logs
docker-compose logs -f backend | grep "cloud_upload"

# Upload statistics
curl "http://localhost:8000/cloud/stats" \
  -H "Authorization: Bearer your-api-key"
```

### Common Issues

**Google Drive Quota Exceeded**:
```
Error: Quota exceeded for Google Drive
Solution: Check storage quota or use different account
```

**AWS S3 Permission Denied**:
```
Error: Access denied for S3 operation
Solution: Verify IAM permissions and bucket policy
```

**WebDAV Connection Failed**:
```
Error: WebDAV server unreachable
Solution: Check URL, credentials, and network connectivity
```

**Upload Stalled**:
```
Error: Upload timeout after 300 seconds
Solution: Increase CLOUD_UPLOAD_TIMEOUT or check connection
```

## 🔐 Security Best Practices

### Credential Management

1. **Use App Passwords** instead of main passwords where possible
2. **Rotate Credentials** regularly (quarterly recommended)
3. **Limit Permissions** to minimum required (upload-only if possible)
4. **Monitor Access** logs in cloud provider dashboards

### Encryption

```bash
# Client-side encryption before upload
CLOUD_ENCRYPT_FILES=true
CLOUD_ENCRYPTION_KEY=your-32-character-encryption-key
CLOUD_ENCRYPTION_METHOD=AES-256-CBC

# Provider-side encryption
S3_ENCRYPTION=AES256                     # AWS S3 server-side
GDRIVE_ENCRYPT_IN_TRANSIT=true          # Google Drive TLS
```

### Access Control

```bash
# IP Restrictions (where supported)
CLOUD_ALLOWED_IPS=["192.168.1.0/24", "10.0.0.0/8"]

# Time-based restrictions
CLOUD_UPLOAD_HOURS_START=22             # 10 PM
CLOUD_UPLOAD_HOURS_END=6                # 6 AM (off-peak)
```

## 📈 Upload Analytics

### Statistics Tracking

```bash
# Enable upload analytics
CLOUD_ANALYTICS_ENABLED=true
CLOUD_TRACK_BANDWIDTH=true
CLOUD_TRACK_COSTS=true                  # Estimate provider costs

# Retention
CLOUD_ANALYTICS_RETENTION_DAYS=90
```

### Metrics Available

- **Total uploads** by provider
- **Bandwidth usage** over time
- **Success/failure rates**
- **Average upload speeds**
- **Cost estimations** (for paid services)
- **Storage usage** by provider

### Exporting Data

```bash
# Export upload history as CSV
curl "http://localhost:8000/cloud/export?format=csv&days=30" \
  -H "Authorization: Bearer your-api-key" \
  -o uploads-last-30-days.csv

# Export as JSON for analysis
curl "http://localhost:8000/cloud/export?format=json" \
  -H "Authorization: Bearer your-api-key" \
  -o upload-data.json
```

## 🔄 Backup & Recovery

### Configuration Backup

```bash
# Backup cloud credentials
tar -czf cloud-backup.tar.gz credentials/ .env

# Restore credentials
tar -xzf cloud-backup.tar.gz
```

### Upload Recovery

```bash
# Resume failed uploads
curl -X POST "http://localhost:8000/cloud/resume-failed" \
  -H "Authorization: Bearer your-api-key"

# Retry specific upload
curl -X POST "http://localhost:8000/cloud/retry/{upload_id}" \
  -H "Authorization: Bearer your-api-key"
```

## 🌍 Multi-Provider Strategy

### Provider Selection Logic

```bash
# Upload to multiple providers
CLOUD_UPLOAD_STRATEGY=all               # all, primary, backup, round_robin

# Provider priority
CLOUD_PROVIDER_PRIORITY=["gdrive", "s3", "webdav"]

# Failover settings
CLOUD_FAILOVER_ENABLED=true
CLOUD_FAILOVER_RETRY_DELAY=60
```

### Cost Optimization

```bash
# Provider selection by file size
CLOUD_SMALL_FILES_PROVIDER=gdrive       # < 100MB to Google Drive
CLOUD_LARGE_FILES_PROVIDER=s3           # > 1GB to S3
CLOUD_ARCHIVE_PROVIDER=glacier          # Old files to Glacier
```

## 🆘 Getting Help

### Debugging Steps

1. **Test Provider Connection**:
   ```bash
   curl -X POST "http://localhost:8000/cloud/test" \
     -H "Authorization: Bearer your-api-key" \
     -d '{"provider": "gdrive"}'
   ```

2. **Check Upload Queue**:
   ```bash
   curl "http://localhost:8000/cloud/uploads?status=failed" \
     -H "Authorization: Bearer your-api-key"
   ```

3. **Review Logs**:
   ```bash
   docker-compose logs backend | grep -i "cloud\|upload\|error"
   ```

### Support Resources

- **GitHub Issues**: [[Report cloud upload issues](https://github.com/adityasanehi/bitlynq-torrent-client/issues)](https://github.com/adityasanehi/bitlynq-torrent-client/issues)
- **Provider Documentation**: Check official docs for each service
- **Community Forum**: [[Discuss configurations](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)](https://github.com/adityasanehi/bitlynq-torrent-client/discussions)

---

**Next Steps**: 
- Configure [[LAN Sync](https://github.com/adityasanehi/bitlynq-client/wiki/LAN-Sync)](LAN-Sync) for local network sharing
- Explore the [[API](https://github.com/adityasanehi/bitlynq-client/wiki/API)](API) for custom integrations
- Set up monitoring and notifications