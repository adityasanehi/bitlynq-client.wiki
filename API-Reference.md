BitLynq provides a comprehensive REST API and WebSocket interface for programmatic interaction. This guide covers all endpoints, authentication, and integration examples.

## 🔐 Authentication

### API Key Authentication

All API requests require authentication using Bearer tokens:

```bash
# Include in Authorization header
curl -H "Authorization: Bearer your-api-key" "http://localhost:8000/api/endpoint"
```

### WebSocket Authentication

WebSocket connections authenticate via query parameters:

```javascript
const ws = new WebSocket('ws://localhost:8000/ws?api_key=your-api-key');
```

### Configuration

Set your API key in `.env`:
```bash
API_KEY=your-secret-key-change-in-production
```

## 📚 API Endpoints

### Base URL
- **Development**: `http://localhost:8000`
- **Production**: `https://your-domain.com`

### Content Types
- **Request**: `application/json`
- **Response**: `application/json`
- **File Upload**: `multipart/form-data`

## 🔄 Torrent Management

### Add Torrent

**POST** `/torrent/add`

Add a torrent via magnet link or file upload.

**Request (Magnet Link)**:
```json
{
  "magnet": "magnet:?xt=urn:btih:...",
  "download_path": "/custom/path",
  "auto_start": true
}
```

**Request (File Upload)**:
```bash
curl -X POST "http://localhost:8000/torrent/add" \
  -H "Authorization: Bearer your-api-key" \
  -F "file=@movie.torrent" \
  -F "auto_start=true"
```

**Response**:
```json
{
  "hash": "abc123...",
  "name": "Movie Name (2024)",
  "size": 1073741824,
  "status": "downloading",
  "message": "Torrent added successfully"
}
```

### List Torrents

**GET** `/torrent/list`

Retrieve all torrents with optional filtering.

**Query Parameters**:
- `status` - Filter by status (downloading, completed, seeding, paused, error)
- `limit` - Number of results (default: 100)
- `offset` - Pagination offset (default: 0)
- `sort` - Sort field (name, size, progress, added_date)
- `order` - Sort order (asc, desc)

**Request**:
```bash
curl "http://localhost:8000/torrent/list?status=downloading&limit=10" \
  -H "Authorization: Bearer your-api-key"
```

**Response**:
```json
{
  "torrents": [
    {
      "hash": "abc123...",
      "name": "Movie Name (2024)",
      "size": 1073741824,
      "progress": 45.67,
      "status": "downloading",
      "download_speed": 2097152,
      "upload_speed": 524288,
      "eta": 1800,
      "peers": 15,
      "seeders": 8,
      "leechers": 7,
      "ratio": 0.5,
      "added_date": "2024-01-15T10:30:00Z",
      "completed_date": null,
      "download_path": "/downloads/movies"
    }
  ],
  "total": 25,
  "page": 1,
  "pages": 3
}
```

### Get Torrent Details

**GET** `/torrent/{hash}`

Get detailed information about a specific torrent.

**Response**:
```json
{
  "hash": "abc123...",
  "name": "Movie Name (2024)",
  "size": 1073741824,
  "progress": 100.0,
  "status": "seeding",
  "files": [
    {
      "path": "Movie.Name.2024.1080p.mkv",
      "size": 1073741824,
      "progress": 100.0,
      "priority": 1
    }
  ],
  "trackers": [
    {
      "url": "http://tracker.example.com:8080/announce",
      "status": "working",
      "peers": 15
    }
  ],
  "pieces": {
    "total": 16384,
    "completed": 16384,
    "size": 65536
  }
}
```

### Control Torrents

**POST** `/torrent/{hash}/pause`
Pause a torrent.

**POST** `/torrent/{hash}/resume`
Resume a paused torrent.

**POST** `/torrent/{hash}/stop`
Stop a torrent (different from pause).

**DELETE** `/torrent/{hash}`
Remove torrent.

**Query Parameters for DELETE**:
- `delete_files` - Also delete downloaded files (default: false)

<head></head><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash"># Pause torrent
curl -X POST "http://localhost:8000/torrent/abc123.../pause" \
  -H "Authorization: Bearer your-api-key"

# Remove torrent and files
curl -X DELETE "http://localhost:8000/torrent/abc123...?delete_files=true" \
  -H "Authorization: Bearer your-api-key"
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "status": "success",
  "message": "Torrent paused successfully"
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Set File Priorities</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>POST</strong><span class="Apple-converted-space"> </span><code>/torrent/{hash}/files/priority</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Set download priority for specific files within a torrent.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "files": [
    {
      "index": 0,
      "priority": 1
    },
    {
      "index": 1,
      "priority": 0
    }
  ]
}
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Priority Values</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><code>0</code><span class="Apple-converted-space"> </span>- Don't download</li><li><code>1</code><span class="Apple-converted-space"> </span>- Normal priority</li><li><code>2</code><span class="Apple-converted-space"> </span>- High priority</li><li><code>3</code><span class="Apple-converted-space"> </span>- Maximum priority</li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">☁️ Cloud Storage API</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Upload to Cloud</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>POST</strong><span class="Apple-converted-space"> </span><code>/cloud/upload/{hash}</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Upload a completed torrent to configured cloud providers.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Query Parameters</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><code>provider</code><span class="Apple-converted-space"> </span>- Specific provider (gdrive, s3, webdav) or "all"</li><li><code>folder</code><span class="Apple-converted-space"> </span>- Custom folder name</li><li><code>compress</code><span class="Apple-converted-space"> </span>- Compress before upload (default: false)</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">curl -X POST "http://localhost:8000/cloud/upload/abc123...?provider=gdrive" \
  -H "Authorization: Bearer your-api-key"
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "upload_id": "upload_123",
  "status": "queued",
  "provider": "gdrive",
  "estimated_size": 1073741824,
  "message": "Upload queued successfully"
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Upload History</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/cloud/uploads</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get upload history and status.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Query Parameters</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><code>status</code><span class="Apple-converted-space"> </span>- Filter by status (queued, uploading, completed, failed)</li><li><code>provider</code><span class="Apple-converted-space"> </span>- Filter by provider</li><li><code>limit</code><span class="Apple-converted-space"> </span>- Number of results (default: 50)</li><li><code>days</code><span class="Apple-converted-space"> </span>- Recent uploads within N days</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "uploads": [
    {
      "upload_id": "upload_123",
      "torrent_hash": "abc123...",
      "torrent_name": "Movie Name (2024)",
      "provider": "gdrive",
      "status": "completed",
      "progress": 100.0,
      "uploaded_bytes": 1073741824,
      "total_bytes": 1073741824,
      "upload_speed": 2097152,
      "started_at": "2024-01-15T10:30:00Z",
      "completed_at": "2024-01-15T11:45:00Z",
      "cloud_url": "https://drive.google.com/file/d/...",
      "error_message": null
    }
  ]
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Test Cloud Provider</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>POST</strong><span class="Apple-converted-space"> </span><code>/cloud/test</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Test connection to cloud providers.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "provider": "gdrive"
}
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "provider": "gdrive",
  "status": "connected",
  "account_info": {
    "email": "user@example.com",
    "storage_used": 5368709120,
    "storage_total": 16106127360
  },
  "test_result": "success"
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Provider Status</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/cloud/providers/status</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get status of all configured cloud providers.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "providers": {
    "gdrive": {
      "enabled": true,
      "connected": true,
      "last_test": "2024-01-15T10:00:00Z",
      "error": null
    },
    "s3": {
      "enabled": true,
      "connected": false,
      "last_test": "2024-01-15T09:30:00Z",
      "error": "Invalid credentials"
    },
    "webdav": {
      "enabled": false,
      "connected": false,
      "last_test": null,
      "error": null
    }
  }
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🌐 LAN Sync API</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">List Peers</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/peer/list</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get discovered LAN peers.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "peers": [
    {
      "id": "peer_001",
      "name": "Living Room BitLynq",
      "ip": "192.168.1.100",
      "port": 8001,
      "status": "online",
      "last_seen": "2024-01-15T10:30:00Z",
      "shared_torrents": 15,
      "trust_level": "trusted"
    }
  ]
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Add Peer</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>POST</strong><span class="Apple-converted-space"> </span><code>/peer/add</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Manually add a peer device.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "name": "Office BitLynq",
  "ip": "192.168.1.200",
  "port": 8001,
  "shared_secret": "optional-secret"
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Pull from Peer</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>POST</strong><span class="Apple-converted-space"> </span><code>/peer/{peer_id}/pull/{hash}</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Download a torrent from a peer device.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">curl -X POST "http://localhost:8000/peer/peer_001/pull/abc123..." \
  -H "Authorization: Bearer your-api-key"
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "transfer_id": "transfer_456",
  "status": "started",
  "peer_id": "peer_001",
  "torrent_hash": "abc123...",
  "estimated_size": 1073741824
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Peer Torrents</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/peer/{peer_id}/torrents</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">List torrents available on a peer device.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "peer_id": "peer_001",
  "torrents": [
    {
      "hash": "abc123...",
      "name": "Movie Name (2024)",
      "size": 1073741824,
      "category": "Movies",
      "added_date": "2024-01-15T10:30:00Z"
    }
  ]
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">⚙️ Settings API</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get Settings</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/settings</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Retrieve current application settings.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "download": {
    "max_download_rate": 0,
    "max_upload_rate": 1048576,
    "max_active_downloads": 5,
    "seed_ratio_limit": 2.0
  },
  "cloud": {
    "auto_upload": true,
    "upload_completed": true,
    "upload_seeding": false
  },
  "lan": {
    "enabled": true,
    "device_name": "BitLynq-MyPC",
    "auto_discovery": true
  },
  "ui": {
    "theme": "dark",
    "update_interval": 2000,
    "toast_duration": 4000
  }
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Update Settings</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>POST</strong><span class="Apple-converted-space"> </span><code>/settings</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Update application settings.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "download": {
    "max_download_rate": 5242880,
    "max_upload_rate": 1048576
  },
  "cloud": {
    "auto_upload": false
  }
}
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "status": "success",
  "message": "Settings updated successfully",
  "restart_required": false
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📊 Statistics API</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">System Health</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/health</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get system health and basic statistics.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "status": "healthy",
  "version": "1.0.0",
  "uptime": 86400,
  "system": {
    "cpu_usage": 15.5,
    "memory_usage": 45.2,
    "disk_free": 107374182400
  },
  "torrents": {
    "total": 25,
    "downloading": 5,
    "seeding": 15,
    "completed": 20
  },
  "transfers": {
    "download_speed": 5242880,
    "upload_speed": 1048576,
    "total_downloaded": 107374182400,
    "total_uploaded": 53687091200
  }
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Detailed Statistics</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/stats</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get comprehensive statistics.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Query Parameters</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><code>period</code><span class="Apple-converted-space"> </span>- Time period (hour, day, week, month)</li><li><code>granularity</code><span class="Apple-converted-space"> </span>- Data granularity (minute, hour, day)</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "period": "day",
  "granularity": "hour",
  "data": [
    {
      "timestamp": "2024-01-15T10:00:00Z",
      "download_speed": 5242880,
      "upload_speed": 1048576,
      "active_torrents": 8,
      "completed_torrents": 2
    }
  ],
  "summary": {
    "total_downloaded": 107374182400,
    "total_uploaded": 53687091200,
    "average_speed": 3145728,
    "peak_speed": 10485760
  }
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🔍 Search and Discovery</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Search Torrents</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/search</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Search for torrents across configured providers.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Query Parameters</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><code>q</code><span class="Apple-converted-space"> </span>- Search query</li><li><code>category</code><span class="Apple-converted-space"> </span>- Filter by category</li><li><code>provider</code><span class="Apple-converted-space"> </span>- Specific search provider</li><li><code>limit</code><span class="Apple-converted-space"> </span>- Number of results</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Request</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">curl "http://localhost:8000/search?q=movie+2024&amp;category=Movies" \
  -H "Authorization: Bearer your-api-key"
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "query": "movie 2024",
  "results": [
    {
      "name": "Movie Name (2024) 1080p",
      "magnet": "magnet:?xt=urn:btih:...",
      "size": 1073741824,
      "seeders": 50,
      "leechers": 10,
      "provider": "example_tracker",
      "category": "Movies",
      "uploaded": "2024-01-15T00:00:00Z"
    }
  ],
  "total_results": 100,
  "providers_searched": ["example_tracker", "another_tracker"]
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🔄 WebSocket API</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Connection</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Connect to WebSocket for real-time updates:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">const ws = new WebSocket('ws://localhost:8000/ws?api_key=your-api-key');

ws.onopen = function(event) {
    console.log('Connected to BitLynq WebSocket');
};

ws.onmessage = function(event) {
    const data = JSON.parse(event.data);
    handleWebSocketMessage(data);
};
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Message Types</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Server → Client Messages</strong>:</p><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Initial Data</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "initial_data",
  "torrents": [...],
  "settings": {...},
  "peers": [...]
}
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Torrent Status Update</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "torrent_status_update",
  "torrents": [
    {
      "hash": "abc123...",
      "progress": 67.5,
      "download_speed": 2097152,
      "upload_speed": 524288,
      "peers": 15,
      "eta": 1200
    }
  ]
}
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Torrent Events</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "torrent_added",
  "torrent": {
    "hash": "abc123...",
    "name": "New Movie (2024)",
    "size": 1073741824
  }
}

{
  "type": "torrent_completed",
  "hash": "abc123...",
  "name": "Movie Name (2024)",
  "download_time": 3600
}
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Cloud Upload Events</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "cloud_upload_start",
  "upload_id": "upload_123",
  "hash": "abc123...",
  "provider": "gdrive"
}

{
  "type": "cloud_upload_progress",
  "upload_id": "upload_123",
  "progress": 45.2,
  "uploaded_bytes": 486539264,
  "speed": 2097152,
  "eta": 300
}

{
  "type": "cloud_upload_complete",
  "upload_id": "upload_123",
  "cloud_url": "https://drive.google.com/file/d/...",
  "total_time": 1800
}
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">LAN Sync Events</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "peer_discovered",
  "peer": {
    "id": "peer_002",
    "name": "Kitchen BitLynq",
    "ip": "192.168.1.150"
  }
}

{
  "type": "lan_transfer_progress",
  "transfer_id": "transfer_456",
  "progress": 75.0,
  "speed": 10485760
}
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Error Events</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "error",
  "code": "TORRENT_ERROR",
  "message": "Failed to add torrent: Invalid magnet link",
  "details": {
    "torrent_hash": "abc123...",
    "error_code": 400
  }
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Client → Server Messages</h3><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Ping/Keepalive</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "ping"
}
</code></pre><h4 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Subscribe to Events</h4><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "type": "subscribe",
  "events": ["torrent_updates", "cloud_uploads", "lan_sync"]
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🛠️ Debug and Monitoring</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Debug Torrent</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/debug/torrent/{hash}</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get detailed debug information for a torrent.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "torrent_info": {
    "hash": "abc123...",
    "libtorrent_status": "downloading",
    "internal_state": "active",
    "last_activity": "2024-01-15T10:30:00Z"
  },
  "session_info": {
    "session_id": "sess_001",
    "alerts_pending": 5,
    "cache_size": 16777216
  },
  "file_progress": [
    {
      "path": "movie.mkv",
      "bytes_done": 536870912,
      "total_bytes": 1073741824,
      "pieces_done": 8192,
      "pieces_total": 16384
    }
  ]
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">System Information</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>GET</strong><span class="Apple-converted-space"> </span><code>/system/info</code></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Get detailed system and version information.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Response</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "bitlynq": {
    "version": "1.0.0",
    "build": "2024.01.15",
    "git_commit": "abc123..."
  },
  "libtorrent": {
    "version": "2.0.11",
    "features": ["dht", "upnp", "encryption"]
  },
  "system": {
    "platform": "linux",
    "architecture": "x86_64",
    "python_version": "3.11.5",
    "cpu_cores": 8,
    "total_memory": 17179869184
  },
  "storage": {
    "download_path": "/downloads",
    "free_space": 107374182400,
    "total_space": 1073741824000
  }
}
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📖 SDKs and Examples</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Python SDK Example</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-python">import requests
import json

class BitLynqClient:
    def __init__(self, base_url, api_key):
        self.base_url = base_url
        self.headers = {"Authorization": f"Bearer {api_key}"}
    
    def add_torrent(self, magnet_link):
        data = {"magnet": magnet_link, "auto_start": True}
        response = requests.post(
            f"{self.base_url}/torrent/add",
            headers=self.headers,
            json=data
        )
        return response.json()
    
    def list_torrents(self, status=None):
        params = {"status": status} if status else {}
        response = requests.get(
            f"{self.base_url}/torrent/list",
            headers=self.headers,
            params=params
        )
        return response.json()
    
    def upload_to_cloud(self, torrent_hash, provider="all"):
        response = requests.post(
            f"{self.base_url}/cloud/upload/{torrent_hash}",
            headers=self.headers,
            params={"provider": provider}
        )
        return response.json()

# Usage
client = BitLynqClient("http://localhost:8000", "your-api-key")

# Add torrent
result = client.add_torrent("magnet:?xt=urn:btih:...")
print(f"Added torrent: {result['hash']}")

# List downloading torrents
torrents = client.list_torrents("downloading")
for torrent in torrents['torrents']:
    print(f"{torrent['name']}: {torrent['progress']:.1f}%")
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">JavaScript/Node.js Example</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">class BitLynqClient {
    constructor(baseUrl, apiKey) {
        this.baseUrl = baseUrl;
        this.apiKey = apiKey;
    }

    async request(method, endpoint, data = null) {
        const url = `${this.baseUrl}${endpoint}`;
        const options = {
            method,
            headers: {
                'Authorization': `Bearer ${this.apiKey}`,
                'Content-Type': 'application/json'
            }
        };

        if (data) {
            options.body = JSON.stringify(data);
        }

        const response = await fetch(url, options);
        return response.json();
    }

    async addTorrent(magnetLink) {
        return this.request('POST', '/torrent/add', {
            magnet: magnetLink,
            auto_start: true
        });
    }

    async listTorrents(status = null) {
        const params = status ? `?status=${status}` : '';
        return this.request('GET', `/torrent/list${params}`);
    }

    async pauseTorrent(hash) {
        return this.request('POST', `/torrent/${hash}/pause`);
    }

    async uploadToCloud(hash, provider = 'all') {
        return this.request('POST', `/cloud/upload/${hash}?provider=${provider}`);
    }
}

// Usage
const client = new BitLynqClient('http://localhost:8000', 'your-api-key');

// Add and monitor torrent
async function addAndMonitor(magnetLink) {
    const result = await client.addTorrent(magnetLink);
    console.log(`Added torrent: ${result.hash}`);
    
    // Monitor progress
    const monitor = setInterval(async () =&gt; {
        const torrents = await client.listTorrents('downloading');
        const torrent = torrents.torrents.find(t =&gt; t.hash === result.hash);
        
        if (torrent) {
            console.log(`Progress: ${torrent.progress.toFixed(1)}%`);
            
            if (torrent.status === 'completed') {
                clearInterval(monitor);
                console.log('Download completed!');
                
                // Upload to cloud
                await client.uploadToCloud(torrent.hash);
                console.log('Cloud upload started');
            }
        }
    }, 5000);
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">WebSocket Client Example</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-javascript">class BitLynqWebSocket {
    constructor(wsUrl, apiKey) {
        this.wsUrl = `${wsUrl}?api_key=${apiKey}`;
        this.ws = null;
        this.callbacks = {};
    }

    connect() {
        this.ws = new WebSocket(this.wsUrl);
        
        this.ws.onopen = () =&gt; {
            console.log('Connected to BitLynq WebSocket');
            this.subscribe(['torrent_updates', 'cloud_uploads']);
        };

        this.ws.onmessage = (event) =&gt; {
            const data = JSON.parse(event.data);
            this.handleMessage(data);
        };

        this.ws.onclose = () =&gt; {
            console.log('WebSocket connection closed');
            // Auto-reconnect after 5 seconds
            setTimeout(() =&gt; this.connect(), 5000);
        };
    }

    subscribe(events) {
        this.send({
            type: 'subscribe',
            events: events
        });
    }

    send(data) {
        if (this.ws &amp;&amp; this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(JSON.stringify(data));
        }
    }

    on(eventType, callback) {
        if (!this.callbacks[eventType]) {
            this.callbacks[eventType] = [];
        }
        this.callbacks[eventType].push(callback);
    }

    handleMessage(data) {
        const callbacks = this.callbacks[data.type] || [];
        callbacks.forEach(callback =&gt; callback(data));
    }
}

// Usage
const ws = new BitLynqWebSocket('ws://localhost:8000/ws', 'your-api-key');

ws.on('torrent_status_update', (data) =&gt; {
    data.torrents.forEach(torrent =&gt; {
        console.log(`${torrent.hash}: ${torrent.progress.toFixed(1)}%`);
    });
});

ws.on('torrent_completed', (data) =&gt; {
    console.log(`Torrent completed: ${data.name}`);
});

ws.on('cloud_upload_progress', (data) =&gt; {
    console.log(`Upload progress: ${data.progress.toFixed(1)}%`);
});

ws.connect();
</code></pre><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🚨 Error Handling</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">HTTP Status Codes</h3><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>200</strong><span class="Apple-converted-space"> </span>- Success</li><li><strong>201</strong><span class="Apple-converted-space"> </span>- Created</li><li><strong>400</strong><span class="Apple-converted-space"> </span>- Bad Request</li><li><strong>401</strong><span class="Apple-converted-space"> </span>- Unauthorized</li><li><strong>403</strong><span class="Apple-converted-space"> </span>- Forbidden</li><li><strong>404</strong><span class="Apple-converted-space"> </span>- Not Found</li><li><strong>409</strong><span class="Apple-converted-space"> </span>- Conflict</li><li><strong>422</strong><span class="Apple-converted-space"> </span>- Validation Error</li><li><strong>429</strong><span class="Apple-converted-space"> </span>- Rate Limited</li><li><strong>500</strong><span class="Apple-converted-space"> </span>- Internal Server Error</li></ul><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Error Response Format</h3><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-json">{
  "error": {
    "code": "TORRENT_NOT_FOUND",
    "message": "Torrent with hash 'abc123...' not found",
    "details": {
      "hash": "abc123...",
      "suggestion": "Check if torrent hash is correct"
    }
  }
}
</code></pre><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Common Error Codes</h3>
Code | Description
-- | --
INVALID_API_KEY | API key is missing or invalid
TORRENT_NOT_FOUND | Specified torrent doesn't exist
INVALID_MAGNET_LINK | Malformed magnet link
CLOUD_PROVIDER_ERROR | Cloud provider connection failed
PEER_NOT_FOUND | LAN peer not available
VALIDATION_ERROR | Request validation failed
RATE_LIMIT_EXCEEDED | Too many requests

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🎯 Rate Limiting</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">API requests are rate-limited to prevent abuse:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><strong>Default Limit</strong>: 100 requests per minute</li><li><strong>Headers</strong>: Rate limit info in response headers</li><li><strong>Override</strong>: Configure in settings for higher limits</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Rate Limit Headers</strong>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642234567
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><strong>Next Steps</strong>:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Check out<span class="Apple-converted-space"> </span><a href="Contributing">Contributing</a><span class="Apple-converted-space"> </span>to help develop BitLynq</li><li>Review<span class="Apple-converted-space"> </span><a href="Configuration">Configuration</a><span class="Apple-converted-space"> </span>for advanced setup</li><li>Explore community integrations and tools</li></ul>**Request**:
```bash
# Pause torrent
curl -X POST "http://localhost:8000/torrent/abc123.../pause" \
  -H "Authorization: Bearer your-api-key"

# Remove torrent and files
curl -X DELETE "http://localhost:8000/torrent/abc123...?delete_files=true" \
  -H "Authorization: Bearer your-api-key"
```

**Response**:
```json
{
  "status": "success",
  "message": "Torrent paused successfully"
}
```

### Set File Priorities

**POST** `/torrent/{hash}/files/priority`

Set download priority for specific files within a torrent.

**Request**:
```json
{
  "files": [
    {
      "index": 0,
      "priority": 1
    },
    {
      "index": 1,
      "priority": 0
    }
  ]
}
```

**Priority Values**:
- `0` - Don't download
- `1` - Normal priority
- `2` - High priority
- `3` - Maximum priority

## ☁️ Cloud Storage API

### Upload to Cloud

**POST** `/cloud/upload/{hash}`

Upload a completed torrent to configured cloud providers.

**Query Parameters**:
- `provider` - Specific provider (gdrive, s3, webdav) or "all"
- `folder` - Custom folder name
- `compress` - Compress before upload (default: false)

**Request**:
```bash
curl -X POST "http://localhost:8000/cloud/upload/abc123...?provider=gdrive" \
  -H "Authorization: Bearer your-api-key"
```

**Response**:
```json
{
  "upload_id": "upload_123",
  "status": "queued",
  "provider": "gdrive",
  "estimated_size": 1073741824,
  "message": "Upload queued successfully"
}
```

### Upload History

**GET** `/cloud/uploads`

Get upload history and status.

**Query Parameters**:
- `status` - Filter by status (queued, uploading, completed, failed)
- `provider` - Filter by provider
- `limit` - Number of results (default: 50)
- `days` - Recent uploads within N days

**Response**:
```json
{
  "uploads": [
    {
      "upload_id": "upload_123",
      "torrent_hash": "abc123...",
      "torrent_name": "Movie Name (2024)",
      "provider": "gdrive",
      "status": "completed",
      "progress": 100.0,
      "uploaded_bytes": 1073741824,
      "total_bytes": 1073741824,
      "upload_speed": 2097152,
      "started_at": "2024-01-15T10:30:00Z",
      "completed_at": "2024-01-15T11:45:00Z",
      "cloud_url": "https://drive.google.com/file/d/...",
      "error_message": null
    }
  ]
}
```

### Test Cloud Provider

**POST** `/cloud/test`

Test connection to cloud providers.

**Request**:
```json
{
  "provider": "gdrive"
}
```

**Response**:
```json
{
  "provider": "gdrive",
  "status": "connected",
  "account_info": {
    "email": "user@example.com",
    "storage_used": 5368709120,
    "storage_total": 16106127360
  },
  "test_result": "success"
}
```

### Provider Status

**GET** `/cloud/providers/status`

Get status of all configured cloud providers.

**Response**:
```json
{
  "providers": {
    "gdrive": {
      "enabled": true,
      "connected": true,
      "last_test": "2024-01-15T10:00:00Z",
      "error": null
    },
    "s3": {
      "enabled": true,
      "connected": false,
      "last_test": "2024-01-15T09:30:00Z",
      "error": "Invalid credentials"
    },
    "webdav": {
      "enabled": false,
      "connected": false,
      "last_test": null,
      "error": null
    }
  }
}
```

## 🌐 LAN Sync API

### List Peers

**GET** `/peer/list`

Get discovered LAN peers.

**Response**:
```json
{
  "peers": [
    {
      "id": "peer_001",
      "name": "Living Room BitLynq",
      "ip": "192.168.1.100",
      "port": 8001,
      "status": "online",
      "last_seen": "2024-01-15T10:30:00Z",
      "shared_torrents": 15,
      "trust_level": "trusted"
    }
  ]
}
```

### Add Peer

**POST** `/peer/add`

Manually add a peer device.

**Request**:
```json
{
  "name": "Office BitLynq",
  "ip": "192.168.1.200",
  "port": 8001,
  "shared_secret": "optional-secret"
}
```

### Pull from Peer

**POST** `/peer/{peer_id}/pull/{hash}`

Download a torrent from a peer device.

**Request**:
```bash
curl -X POST "http://localhost:8000/peer/peer_001/pull/abc123..." \
  -H "Authorization: Bearer your-api-key"
```

**Response**:
```json
{
  "transfer_id": "transfer_456",
  "status": "started",
  "peer_id": "peer_001",
  "torrent_hash": "abc123...",
  "estimated_size": 1073741824
}
```

### Peer Torrents

**GET** `/peer/{peer_id}/torrents`

List torrents available on a peer device.

**Response**:
```json
{
  "peer_id": "peer_001",
  "torrents": [
    {
      "hash": "abc123...",
      "name": "Movie Name (2024)",
      "size": 1073741824,
      "category": "Movies",
      "added_date": "2024-01-15T10:30:00Z"
    }
  ]
}
```

## ⚙️ Settings API

### Get Settings

**GET** `/settings`

Retrieve current application settings.

**Response**:
```json
{
  "download": {
    "max_download_rate": 0,
    "max_upload_rate": 1048576,
    "max_active_downloads": 5,
    "seed_ratio_limit": 2.0
  },
  "cloud": {
    "auto_upload": true,
    "upload_completed": true,
    "upload_seeding": false
  },
  "lan": {
    "enabled": true,
    "device_name": "BitLynq-MyPC",
    "auto_discovery": true
  },
  "ui": {
    "theme": "dark",
    "update_interval": 2000,
    "toast_duration": 4000
  }
}
```

### Update Settings

**POST** `/settings`

Update application settings.

**Request**:
```json
{
  "download": {
    "max_download_rate": 5242880,
    "max_upload_rate": 1048576
  },
  "cloud": {
    "auto_upload": false
  }
}
```

**Response**:
```json
{
  "status": "success",
  "message": "Settings updated successfully",
  "restart_required": false
}
```

## 📊 Statistics API

### System Health

**GET** `/health`

Get system health and basic statistics.

**Response**:
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime": 86400,
  "system": {
    "cpu_usage": 15.5,
    "memory_usage": 45.2,
    "disk_free": 107374182400
  },
  "torrents": {
    "total": 25,
    "downloading": 5,
    "seeding": 15,
    "completed": 20
  },
  "transfers": {
    "download_speed": 5242880,
    "upload_speed": 1048576,
    "total_downloaded": 107374182400,
    "total_uploaded": 53687091200
  }
}
```

### Detailed Statistics

**GET** `/stats`

Get comprehensive statistics.

**Query Parameters**:
- `period` - Time period (hour, day, week, month)
- `granularity` - Data granularity (minute, hour, day)

**Response**:
```json
{
  "period": "day",
  "granularity": "hour",
  "data": [
    {
      "timestamp": "2024-01-15T10:00:00Z",
      "download_speed": 5242880,
      "upload_speed": 1048576,
      "active_torrents": 8,
      "completed_torrents": 2
    }
  ],
  "summary": {
    "total_downloaded": 107374182400,
    "total_uploaded": 53687091200,
    "average_speed": 3145728,
    "peak_speed": 10485760
  }
}
```

## 🔍 Search and Discovery

### Search Torrents

**GET** `/search`

Search for torrents across configured providers.

**Query Parameters**:
- `q` - Search query
- `category` - Filter by category
- `provider` - Specific search provider
- `limit` - Number of results

**Request**:
```bash
curl "http://localhost:8000/search?q=movie+2024&category=Movies" \
  -H "Authorization: Bearer your-api-key"
```

**Response**:
```json
{
  "query": "movie 2024",
  "results": [
    {
      "name": "Movie Name (2024) 1080p",
      "magnet": "magnet:?xt=urn:btih:...",
      "size": 1073741824,
      "seeders": 50,
      "leechers": 10,
      "provider": "example_tracker",
      "category": "Movies",
      "uploaded": "2024-01-15T00:00:00Z"
    }
  ],
  "total_results": 100,
  "providers_searched": ["example_tracker", "another_tracker"]
}
```

## 🔄 WebSocket API

### Connection

Connect to WebSocket for real-time updates:

```javascript
const ws = new WebSocket('ws://localhost:8000/ws?api_key=your-api-key');

ws.onopen = function(event) {
    console.log('Connected to BitLynq WebSocket');
};

ws.onmessage = function(event) {
    const data = JSON.parse(event.data);
    handleWebSocketMessage(data);
};
```

### Message Types

**Server → Client Messages**:

#### Initial Data
```json
{
  "type": "initial_data",
  "torrents": [...],
  "settings": {...},
  "peers": [...]
}
```

#### Torrent Status Update
```json
{
  "type": "torrent_status_update",
  "torrents": [
    {
      "hash": "abc123...",
      "progress": 67.5,
      "download_speed": 2097152,
      "upload_speed": 524288,
      "peers": 15,
      "eta": 1200
    }
  ]
}
```

#### Torrent Events
```json
{
  "type": "torrent_added",
  "torrent": {
    "hash": "abc123...",
    "name": "New Movie (2024)",
    "size": 1073741824
  }
}

{
  "type": "torrent_completed",
  "hash": "abc123...",
  "name": "Movie Name (2024)",
  "download_time": 3600
}
```

#### Cloud Upload Events
```json
{
  "type": "cloud_upload_start",
  "upload_id": "upload_123",
  "hash": "abc123...",
  "provider": "gdrive"
}

{
  "type": "cloud_upload_progress",
  "upload_id": "upload_123",
  "progress": 45.2,
  "uploaded_bytes": 486539264,
  "speed": 2097152,
  "eta": 300
}

{
  "type": "cloud_upload_complete",
  "upload_id": "upload_123",
  "cloud_url": "https://drive.google.com/file/d/...",
  "total_time": 1800
}
```

#### LAN Sync Events
```json
{
  "type": "peer_discovered",
  "peer": {
    "id": "peer_002",
    "name": "Kitchen BitLynq",
    "ip": "192.168.1.150"
  }
}

{
  "type": "lan_transfer_progress",
  "transfer_id": "transfer_456",
  "progress": 75.0,
  "speed": 10485760
}
```

#### Error Events
```json
{
  "type": "error",
  "code": "TORRENT_ERROR",
  "message": "Failed to add torrent: Invalid magnet link",
  "details": {
    "torrent_hash": "abc123...",
    "error_code": 400
  }
}
```

### Client → Server Messages

#### Ping/Keepalive
```json
{
  "type": "ping"
}
```

#### Subscribe to Events
```json
{
  "type": "subscribe",
  "events": ["torrent_updates", "cloud_uploads", "lan_sync"]
}
```

## 🛠️ Debug and Monitoring

### Debug Torrent

**GET** `/debug/torrent/{hash}`

Get detailed debug information for a torrent.

**Response**:
```json
{
  "torrent_info": {
    "hash": "abc123...",
    "libtorrent_status": "downloading",
    "internal_state": "active",
    "last_activity": "2024-01-15T10:30:00Z"
  },
  "session_info": {
    "session_id": "sess_001",
    "alerts_pending": 5,
    "cache_size": 16777216
  },
  "file_progress": [
    {
      "path": "movie.mkv",
      "bytes_done": 536870912,
      "total_bytes": 1073741824,
      "pieces_done": 8192,
      "pieces_total": 16384
    }
  ]
}
```

### System Information

**GET** `/system/info`

Get detailed system and version information.

**Response**:
```json
{
  "bitlynq": {
    "version": "1.0.0",
    "build": "2024.01.15",
    "git_commit": "abc123..."
  },
  "libtorrent": {
    "version": "2.0.11",
    "features": ["dht", "upnp", "encryption"]
  },
  "system": {
    "platform": "linux",
    "architecture": "x86_64",
    "python_version": "3.11.5",
    "cpu_cores": 8,
    "total_memory": 17179869184
  },
  "storage": {
    "download_path": "/downloads",
    "free_space": 107374182400,
    "total_space": 1073741824000
  }
}
```

## 📖 SDKs and Examples

### Python SDK Example

```python
import requests
import json

class BitLynqClient:
    def __init__(self, base_url, api_key):
        self.base_url = base_url
        self.headers = {"Authorization": f"Bearer {api_key}"}
    
    def add_torrent(self, magnet_link):
        data = {"magnet": magnet_link, "auto_start": True}
        response = requests.post(
            f"{self.base_url}/torrent/add",
            headers=self.headers,
            json=data
        )
        return response.json()
    
    def list_torrents(self, status=None):
        params = {"status": status} if status else {}
        response = requests.get(
            f"{self.base_url}/torrent/list",
            headers=self.headers,
            params=params
        )
        return response.json()
    
    def upload_to_cloud(self, torrent_hash, provider="all"):
        response = requests.post(
            f"{self.base_url}/cloud/upload/{torrent_hash}",
            headers=self.headers,
            params={"provider": provider}
        )
        return response.json()

# Usage
client = BitLynqClient("http://localhost:8000", "your-api-key")

# Add torrent
result = client.add_torrent("magnet:?xt=urn:btih:...")
print(f"Added torrent: {result['hash']}")

# List downloading torrents
torrents = client.list_torrents("downloading")
for torrent in torrents['torrents']:
    print(f"{torrent['name']}: {torrent['progress']:.1f}%")
```

### JavaScript/Node.js Example

```javascript
class BitLynqClient {
    constructor(baseUrl, apiKey) {
        this.baseUrl = baseUrl;
        this.apiKey = apiKey;
    }

    async request(method, endpoint, data = null) {
        const url = `${this.baseUrl}${endpoint}`;
        const options = {
            method,
            headers: {
                'Authorization': `Bearer ${this.apiKey}`,
                'Content-Type': 'application/json'
            }
        };

        if (data) {
            options.body = JSON.stringify(data);
        }

        const response = await fetch(url, options);
        return response.json();
    }

    async addTorrent(magnetLink) {
        return this.request('POST', '/torrent/add', {
            magnet: magnetLink,
            auto_start: true
        });
    }

    async listTorrents(status = null) {
        const params = status ? `?status=${status}` : '';
        return this.request('GET', `/torrent/list${params}`);
    }

    async pauseTorrent(hash) {
        return this.request('POST', `/torrent/${hash}/pause`);
    }

    async uploadToCloud(hash, provider = 'all') {
        return this.request('POST', `/cloud/upload/${hash}?provider=${provider}`);
    }
}

// Usage
const client = new BitLynqClient('http://localhost:8000', 'your-api-key');

// Add and monitor torrent
async function addAndMonitor(magnetLink) {
    const result = await client.addTorrent(magnetLink);
    console.log(`Added torrent: ${result.hash}`);
    
    // Monitor progress
    const monitor = setInterval(async () => {
        const torrents = await client.listTorrents('downloading');
        const torrent = torrents.torrents.find(t => t.hash === result.hash);
        
        if (torrent) {
            console.log(`Progress: ${torrent.progress.toFixed(1)}%`);
            
            if (torrent.status === 'completed') {
                clearInterval(monitor);
                console.log('Download completed!');
                
                // Upload to cloud
                await client.uploadToCloud(torrent.hash);
                console.log('Cloud upload started');
            }
        }
    }, 5000);
}
```

### WebSocket Client Example

```javascript
class BitLynqWebSocket {
    constructor(wsUrl, apiKey) {
        this.wsUrl = `${wsUrl}?api_key=${apiKey}`;
        this.ws = null;
        this.callbacks = {};
    }

    connect() {
        this.ws = new WebSocket(this.wsUrl);
        
        this.ws.onopen = () => {
            console.log('Connected to BitLynq WebSocket');
            this.subscribe(['torrent_updates', 'cloud_uploads']);
        };

        this.ws.onmessage = (event) => {
            const data = JSON.parse(event.data);
            this.handleMessage(data);
        };

        this.ws.onclose = () => {
            console.log('WebSocket connection closed');
            // Auto-reconnect after 5 seconds
            setTimeout(() => this.connect(), 5000);
        };
    }

    subscribe(events) {
        this.send({
            type: 'subscribe',
            events: events
        });
    }

    send(data) {
        if (this.ws && this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(JSON.stringify(data));
        }
    }

    on(eventType, callback) {
        if (!this.callbacks[eventType]) {
            this.callbacks[eventType] = [];
        }
        this.callbacks[eventType].push(callback);
    }

    handleMessage(data) {
        const callbacks = this.callbacks[data.type] || [];
        callbacks.forEach(callback => callback(data));
    }
}

// Usage
const ws = new BitLynqWebSocket('ws://localhost:8000/ws', 'your-api-key');

ws.on('torrent_status_update', (data) => {
    data.torrents.forEach(torrent => {
        console.log(`${torrent.hash}: ${torrent.progress.toFixed(1)}%`);
    });
});

ws.on('torrent_completed', (data) => {
    console.log(`Torrent completed: ${data.name}`);
});

ws.on('cloud_upload_progress', (data) => {
    console.log(`Upload progress: ${data.progress.toFixed(1)}%`);
});

ws.connect();
```

## 🚨 Error Handling

### HTTP Status Codes

- **200** - Success
- **201** - Created
- **400** - Bad Request
- **401** - Unauthorized
- **403** - Forbidden
- **404** - Not Found
- **409** - Conflict
- **422** - Validation Error
- **429** - Rate Limited
- **500** - Internal Server Error

### Error Response Format

```json
{
  "error": {
    "code": "TORRENT_NOT_FOUND",
    "message": "Torrent with hash 'abc123...' not found",
    "details": {
      "hash": "abc123...",
      "suggestion": "Check if torrent hash is correct"
    }
  }
}
```

### Common Error Codes

| Code | Description |
|------|-------------|
| `INVALID_API_KEY` | API key is missing or invalid |
| `TORRENT_NOT_FOUND` | Specified torrent doesn't exist |
| `INVALID_MAGNET_LINK` | Malformed magnet link |
| `CLOUD_PROVIDER_ERROR` | Cloud provider connection failed |
| `PEER_NOT_FOUND` | LAN peer not available |
| `VALIDATION_ERROR` | Request validation failed |
| `RATE_LIMIT_EXCEEDED` | Too many requests |

## 🎯 Rate Limiting

API requests are rate-limited to prevent abuse:

- **Default Limit**: 100 requests per minute
- **Headers**: Rate limit info in response headers
- **Override**: Configure in settings for higher limits

**Rate Limit Headers**:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642234567
```

---

**Next Steps**:
- Check out [[Contributing](https://github.com/adityasanehi/bitlynq-client/wiki/Contributing)](Contributing) to help develop BitLynq
- Review [[Configuration](https://github.com/adityasanehi/bitlynq-client/wiki/Configuration)](Configuration) for advanced setup
- Explore community integrations and tools