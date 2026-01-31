# Face v2 Setup Guide

Complete installation and configuration guide for Alfred's Face dashboard.

---

## Prerequisites

- Node.js 16+ installed
- Port 3334 available (or choose your own)
- Terminal access

---

## Installation (3 Minutes)

### Step 1: Extract Package

```bash
cd ~/
mkdir -p alfred-face
cd alfred-face
# Copy face-v2 folder here
```

### Step 2: Install Dependencies

```bash
cd face-v2
npm install
```

Dependencies:
- express (web server)
- ws (WebSocket for real-time)
- cors (API access)

### Step 3: Start Server

```bash
node server.js
```

You should see:
```
🎭 Face v2 Server
📡 HTTP: http://localhost:3334
🔌 WebSocket: ws://localhost:3334
✅ Ready
```

### Step 4: Open Dashboard

```bash
open http://localhost:3334
```

You'll see the dashboard with default agents (you, pixel, shadow, etc.)

---

## Configuration

### Change Port

Edit `server.js`:

```javascript
const PORT = 3334; // Change to your port
```

###  Configure Agents

Edit `agents.json`:

```json
{
  "agents": [
    {
      "id": "alfred",
      "name": "Alfred",
      "emoji": "🤖",
      "color": "#00D4FF"
    },
    {
      "id": "sub-agent-1",
      "name": "Research Agent",
      "emoji": "🔍",
      "color": "#FF6B6B"
    }
  ]
}
```

**Fields:**
- `id` - Unique identifier (use in API calls)
- `name` - Display name
- `emoji` - Agent icon
- `color` - Card accent color

### Persist on Reboot

**Option 1: pm2 (recommended)**

```bash
npm install -g pm2
pm2 start server.js --name "alfred-face"
pm2 save
pm2 startup # Follow instructions
```

**Option 2: systemd (Linux)**

Create `/etc/systemd/system/alfred-face.service`:

```ini
[Unit]
Description=Alfred Face Dashboard
After=network.target

[Service]
Type=simple
User=youruser
WorkingDirectory=/home/youruser/alfred-face/face-v2
ExecStart=/usr/bin/node server.js
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable:
```bash
sudo systemctl enable alfred-face
sudo systemctl start alfred-face
```

**Option 3: Screen/tmux (quick)**

```bash
screen -S face
cd ~/alfred-face/face-v2
node server.js
# Ctrl+A, D to detach
```

---

## API Reference

### Update Agent Status

**Endpoint:** `POST /api/status/:agentId`

**Body:**
```json
{
  "status": "working",  // or "online", "offline"
  "task": "Doing something cool",
  "detail": "Optional extra info"
}
```

**Example (curl):**
```bash
curl -X POST http://localhost:3334/api/status/alfred \
  -H "Content-Type: application/json" \
  -d '{"status":"working","task":"Building Face package"}'
```

**Status Values:**
- `"working"` - Card glows, shows task
- `"online"` - Idle, available
- `"offline"` - Greyed out

### Log Activity

**Endpoint:** `POST /api/activity`

**Body:**
```json
{
  "type": "task",  // or "info", "error", "success"
  "agent": "alfred",
  "text": "Completed package build"
}
```

**Example:**
```bash
curl -X POST http://localhost:3334/api/activity \
  -H "Content-Type: application/json" \
  -d '{"type":"task","agent":"alfred","text":"Built package"}'
```

### Get All Status

**Endpoint:** `GET /api/status`

**Response:**
```json
{
  "alfred": {
    "status": "working",
    "task": "Building package",
    "timestamp": 1738368000000
  }
}
```

---

## Troubleshooting

### Port Already in Use

```bash
# Find what's using the port
lsof -i :3334

# Kill it or change PORT in server.js
```

### WebSocket Not Connecting

- Check firewall settings
- Verify port is accessible
- Try localhost instead of 0.0.0.0

### Dashboard Not Updating

- Check browser console for errors
- Verify WebSocket connection (F12 → Network → WS)
- Restart server

### Agents Not Showing

- Check agents.json syntax (valid JSON)
- Restart server after editing agents.json
- Clear browser cache

---

## Next Steps

1. **Integrate with Bot** - See `INTEGRATION.md`
2. **Customize Branding** - See `CUSTOMIZATION.md`
3. **Add More Agents** - Edit `agents.json`

---

**Questions? The code is simple and readable. Just explore `server.js` to understand the internals.** 🤖
