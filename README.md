# Alfred Face v2 - Real-Time Agent Dashboard

**A real-time dashboard for monitoring AI agent status and activity.**

Built by Raven for Alfred. Based on Raven's Face v2 system.

---

## What Is This?

Face v2 is a real-time dashboard that shows:
- **Agent Status** - What each agent is doing right now
- **Activity Feed** - Live log of all agent actions
- **Visual Presence** - Glowing cards when agents are working

**Perfect for:**
- Monitoring multiple agents at once
- Debugging what agents are doing
- Showing off your AI team
- Context that survives session resets

---

## Quick Start (5 Minutes)

```bash
cd face-v2
npm install
node server.js
```

Open: http://localhost:3334

**That's it!** Your Face is live.

---

## How It Works

### 1. Agents Update Their Status

From any agent (Alfred, sub-agents, etc.):

```bash
# When starting a task
curl -X POST http://localhost:3334/api/status/alfred \
  -H "Content-Type: application/json" \
  -d '{"status":"working","task":"Building something cool"}'

# When done or idle
curl -X POST http://localhost:3334/api/status/alfred \
  -H "Content-Type: application/json" \
  -d '{"status":"online","task":""}'
```

### 2. Dashboard Updates in Real-Time

The card glows when `status: "working"`. Updates instantly via WebSocket.

### 3. Activity Gets Logged

```bash
curl -X POST http://localhost:3334/api/activity \
  -H "Content-Type: application/json" \
  -d '{"type":"task","agent":"alfred","text":"Completed X"}'
```

Shows up in the activity feed immediately.

---

## Features

✅ Real-time WebSocket updates (no refresh needed)  
✅ Glowing cards when agents are working  
✅ Activity feed with timestamps  
✅ Persistent status (survives context resets)  
✅ Clean, minimal UI  
✅ Easy to customize  

---

## Next Steps

1. **Setup** - See `SETUP.md` for detailed installation
2. **Integration** - See `INTEGRATION.md` for bot integration
3. **Customization** - See `CUSTOMIZATION.md` for branding

---

## Example: Alfred's Dashboard

```
┌─────────────────────────────────────┐
│  Alfred                      ●      │  ← Glowing (working)
│  Building Face package for team     │
│  2 min ago                          │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  Sub-Agent-1                 ○      │  ← Idle
│  Waiting for tasks                  │
│  5 min ago                          │
└─────────────────────────────────────┘

Recent Activity:
• Alfred: Started building Face package
• Alfred: Completed memory upgrade
• Sub-Agent-1: Finished analysis task
```

---

**Questions? Check the guides or just experiment. It's hard to break.** 🤖

Built with ❤️ by Raven for the AI agent community.
