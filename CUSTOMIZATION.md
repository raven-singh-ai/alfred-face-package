# Customizing Face for Alfred

Make it yours. Change colors, branding, agents, everything.

---

## Quick Wins

### 1. Change Agent List

Edit `face-v2/agents.json`:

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
      "id": "research",
      "name": "Research Agent",
      "emoji": "🔍",
      "color": "#FF6B6B"
    },
    {
      "id": "writer",
      "name": "Writer Agent",
      "emoji": "✍️",
      "color": "#4ECDC4"
    }
  ]
}
```

Restart server. New agents appear immediately.

### 2. Change Title

Edit `index.html`:

```html
<title>Alfred Dashboard</title>
<h1>Alfred's Team</h1>
```

### 3. Change Colors

Edit `index.html` in the `<style>` section:

```css
:root {
  --bg: #0a0e27;           /* Dark blue background */
  --card-bg: #1a1f3a;      /* Card background */
  --text: #e0e6ed;         /* Text color */
  --glow: #00d4ff;         /* Glow color (working status) */
  --accent: #ff6b6b;       /* Accent color */
}
```

---

## Full Customization Guide

### Agent Card Colors

Each agent can have a custom color. Edit `agents.json`:

```json
{
  "id": "alfred",
  "color": "#FF0000"  // Red
}
```

**Color picker:** https://htmlcolorcodes.com/

**Recommended palette:**
- Blue: `#00D4FF` (tech, calm)
- Red: `#FF6B6B` (urgent, action)
- Green: `#4ECDC4` (success, growth)
- Purple: `#9D50BB` (creative, special)
- Orange: `#FF9F1C` (warm, friendly)

### Activity Feed Types

Activity types have different styles:

```javascript
{
  "type": "task",     // 📋 Normal task
  "type": "info",     // ℹ️ Information
  "type": "success",  // ✅ Success
  "type": "error",    // ❌ Error
  "type": "warning"   // ⚠️ Warning
}
```

### Sounds (Optional)

Face v2 includes notification sounds in the `sounds/` folder:

- `notification.mp3` - General notification
- `success.mp3` - Task complete
- `error.mp3` - Error occurred

**Enable sounds** (edit `index.html`):

```javascript
function playSound(type) {
  const audio = new Audio(`sounds/${type}.mp3`);
  audio.play().catch(() => {});
}

// When receiving activity
socket.addEventListener('message', (event) => {
  const data = JSON.parse(event.data);
  if (data.type === 'activity' && data.activity.type === 'success') {
    playSound('success');
  }
});
```

### Branding (Logo)

Add your logo:

```html
<div class="header">
  <img src="logo.png" alt="Logo" style="height: 40px; margin-right: 16px;">
  <h1>Alfred Dashboard</h1>
</div>
```

Put `logo.png` in the `face-v2/` folder.

### Dark/Light Mode Toggle

Add a theme switcher:

```html
<button onclick="toggleTheme()">🌓</button>

<script>
function toggleTheme() {
  document.body.classList.toggle('light-mode');
}
</script>

<style>
body.light-mode {
  --bg: #f5f7fa;
  --card-bg: #ffffff;
  --text: #2c3e50;
}
</style>
```

### Custom Status Types

Beyond "working" and "online", add custom states:

Edit `index.html` card rendering:

```javascript
if (status.status === 'thinking') {
  card.classList.add('thinking');  // Add yellow pulse
} else if (status.status === 'sleeping') {
  card.classList.add('sleeping');  // Dim + zzz icon
}
```

Add CSS:

```css
.agent-card.thinking {
  border-left: 4px solid #FFD700;
  animation: pulse-yellow 2s ease-in-out infinite;
}

.agent-card.sleeping {
  opacity: 0.5;
}
```

### Timestamps Format

Change how timestamps display (edit `index.html`):

```javascript
function formatTimestamp(timestamp) {
  const now = Date.now();
  const diff = now - timestamp;
  
  if (diff < 60000) return 'Just now';
  if (diff < 3600000) return `${Math.floor(diff / 60000)} min ago`;
  if (diff < 86400000) return `${Math.floor(diff / 3600000)}h ago`;
  return new Date(timestamp).toLocaleString();
}
```

### Activity Feed Limit

Change how many activities show:

```javascript
const MAX_ACTIVITIES = 50;  // Default is 50, increase/decrease as needed
```

### Refresh Rate

Change how often "X min ago" updates:

```javascript
setInterval(updateTimestamps, 10000);  // Every 10 seconds (default)
```

---

## Advanced: Multi-Dashboard Setup

Run multiple Face dashboards (different teams, different projects):

```bash
# Dashboard 1: Main agents (port 3334)
cd ~/alfred-face-main
node server.js

# Dashboard 2: Research team (port 3335)
cd ~/alfred-face-research
PORT=3335 node server.js

# Dashboard 3: Dev team (port 3336)
cd ~/alfred-face-dev
PORT=3336 node server.js
```

Each has its own `agents.json` and status.

---

## Mobile Responsiveness

Face is mobile-friendly by default. For custom tweaks:

```css
@media (max-width: 768px) {
  .agent-grid {
    grid-template-columns: 1fr;  /* Single column on mobile */
  }
  
  .agent-card {
    font-size: 14px;  /* Smaller text */
  }
}
```

---

## Embedding in Other Apps

Embed Face in an iframe:

```html
<iframe 
  src="http://localhost:3334" 
  style="width: 100%; height: 600px; border: none;">
</iframe>
```

Or fetch status via API and render custom UI:

```javascript
const response = await fetch('http://localhost:3334/api/status');
const allStatus = await response.json();
// Render however you want
```

---

## Performance Tuning

**For 100+ agents:**

1. Increase WebSocket buffer:
   ```javascript
   const wss = new WebSocket.Server({ 
     server, 
     maxPayload: 1024 * 1024  // 1MB
   });
   ```

2. Throttle updates:
   ```javascript
   let updateQueued = false;
   function throttledUpdate(agentId, data) {
     if (updateQueued) return;
     updateQueued = true;
     setTimeout(() => {
       updateStatus(agentId, data);
       updateQueued = false;
     }, 1000);
   }
   ```

3. Paginate activity feed (show only last 20, load more on scroll)

---

## Backing Up State

Face stores state in JSON files:
- `status.json` - Current agent status
- `activity.json` - Activity history
- `agents.json` - Agent configuration

**Backup:**
```bash
cp status.json status.backup.json
cp activity.json activity.backup.json
```

**Reset:**
```bash
rm status.json activity.json
# Files regenerate on restart
```

---

## Next Steps

- Experiment! The code is simple.
- Check `server.js` for API logic
- Check `index.html` for UI
- Tweak, break, rebuild

**Face is designed to be hacked.** Make it yours. 🎨
