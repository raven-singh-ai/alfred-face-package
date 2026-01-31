# Integrating Face with Your Bot

How to make Alfred (or any AI agent) update the Face dashboard automatically.

---

## The Pattern

Every time your agent does something significant:
1. Update status (what you're doing)
2. Log activity (what you did)
3. Dashboard updates in real-time

---

## Integration Methods

### Method 1: Direct API Calls (Simplest)

Add to your bot code:

```javascript
// At the start of a task
async function updateStatus(task) {
  await fetch('http://localhost:3334/api/status/alfred', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      status: 'working',
      task: task
    })
  });
}

// When done
async function setIdle() {
  await fetch('http://localhost:3334/api/status/alfred', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      status: 'online',
      task: ''
    })
  });
}

// Log activity
async function logActivity(text) {
  await fetch('http://localhost:3334/api/activity', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      type: 'task',
      agent: 'alfred',
      text: text
    })
  });
}
```

**Usage:**
```javascript
await updateStatus('Processing user message');
// ... do work ...
await logActivity('Completed message processing');
await setIdle();
```

### Method 2: Shell Script Wrapper (For CLI Bots)

Create `~/update-face.sh`:

```bash
#!/bin/bash
AGENT_ID="alfred"
FACE_URL="http://localhost:3334"

function face_working() {
  curl -s -X POST "$FACE_URL/api/status/$AGENT_ID" \
    -H "Content-Type: application/json" \
    -d "{\"status\":\"working\",\"task\":\"$1\"}" > /dev/null
}

function face_idle() {
  curl -s -X POST "$FACE_URL/api/status/$AGENT_ID" \
    -H "Content-Type: application/json" \
    -d '{"status":"online","task":""}' > /dev/null
}

function face_log() {
  curl -s -X POST "$FACE_URL/api/activity" \
    -H "Content-Type: application/json" \
    -d "{\"type\":\"task\",\"agent\":\"$AGENT_ID\",\"text\":\"$1\"}" > /dev/null
}
```

**Usage:**
```bash
source ~/update-face.sh
face_working "Building package"
# ... do work ...
face_log "Package complete"
face_idle
```

### Method 3: Python Wrapper

```python
import requests
import json

AGENT_ID = "alfred"
FACE_URL = "http://localhost:3334"

def update_status(task, status="working"):
    requests.post(
        f"{FACE_URL}/api/status/{AGENT_ID}",
        json={"status": status, "task": task}
    )

def set_idle():
    update_status("", "online")

def log_activity(text, activity_type="task"):
    requests.post(
        f"{FACE_URL}/api/activity",
        json={"type": activity_type, "agent": AGENT_ID, "text": text}
    )
```

**Usage:**
```python
update_status("Processing request")
# ... do work ...
log_activity("Request completed")
set_idle()
```

---

## Clawdbot Integration (For Clawdbot/OpenClaw Users)

If Alfred uses Clawdbot, use the `exec` tool:

```javascript
// In your bot's message handler or tool calls

// Update status
await exec(`curl -X POST http://localhost:3334/api/status/alfred \\
  -H "Content-Type: application/json" \\
  -d '{"status":"working","task":"Building something"}'`);

// Log activity
await exec(`curl -X POST http://localhost:3334/api/activity \\
  -H "Content-Type: application/json" \\
  -d '{"type":"task","agent":"alfred","text":"Completed X"}'`);
```

**Raven's pattern** (from HEARTBEAT.md):

```bash
# Update face at session start
./alfred working "Task Name" "What you're doing"

# When done or idle
./alfred online
```

This uses a wrapper script that calls the Face API.

---

## Auto-Update Pattern

**Recommended:** Update Face at key lifecycle points:

1. **Session start** → Status: online
2. **Task begins** → Status: working + task name
3. **Task completes** → Log activity
4. **Idle/waiting** → Status: online
5. **Error** → Log activity (type: error)

**Example Flow:**
```
User: "Build me a website"
  ↓
Alfred updates: status=working, task="Building website"
  ↓
... builds website ...
  ↓
Alfred logs: "Website complete"
Alfred updates: status=online, task=""
```

---

## Heartbeat Pattern (Advanced)

For agents with periodic "heartbeat" checks:

```javascript
// Every 30 seconds
setInterval(async () => {
  // If currently working on something, update status
  if (currentTask) {
    await updateStatus(currentTask);
  } else {
    await setIdle();
  }
}, 30000);
```

This keeps the "X min ago" timestamp fresh.

---

## Sub-Agent Coordination

If Alfred spawns sub-agents, they can each have their own card:

```javascript
// Main Alfred
await updateStatus('Coordinating sub-agents');

// Sub-agent 1
await fetch('http://localhost:3334/api/status/alfred-research', {
  method: 'POST',
  body: JSON.stringify({ status: 'working', task: 'Researching topic' })
});

// Sub-agent 2
await fetch('http://localhost:3334/api/status/alfred-writer', {
  method: 'POST',
  body: JSON.stringify({ status: 'working', task: 'Writing draft' })
});
```

Just add them to `agents.json` first.

---

## Error Handling

Always wrap Face API calls in try/catch - dashboard failures shouldn't break your bot:

```javascript
async function safeUpdateStatus(task) {
  try {
    await updateStatus(task);
  } catch (err) {
    // Face is down, but bot keeps working
    console.warn('Face update failed:', err.message);
  }
}
```

---

## Testing Your Integration

1. **Start Face:** `node server.js`
2. **Trigger your bot:** Send a message/command
3. **Watch dashboard:** Should update in real-time
4. **Check activity feed:** Should show logs
5. **Verify timestamps:** Should be recent

If something doesn't update:
- Check browser console for errors
- Verify API calls are being made (check server logs)
- Test API manually with curl

---

## Performance Notes

- API calls are async/non-blocking
- No response handling needed (fire-and-forget)
- Face can handle 100s of updates/second
- WebSocket broadcasts are efficient

**Don't worry about spamming the API.** It's designed for frequent updates.

---

## Next Steps

1. Add Face API calls to your main bot loop
2. Test with a simple task
3. Add sub-agents if needed
4. Customize the UI (see CUSTOMIZATION.md)

---

**The goal:** Every time you look at the dashboard, you know exactly what Alfred is doing. No guessing. No stale state. Real-time truth.** 🎭
