# Ivan Chat PWA 💬

A WhatsApp-realistic Progressive Web App. Install on any browser/device.

## Files
```
ivanchat-pwa/
├── index.html      ← Main app (all HTML + CSS + JS)
├── manifest.json   ← PWA manifest (icons, name, theme)
├── sw.js           ← Service Worker (offline support)
└── icons/
    └── icon-192.svg
```

## How to Run Locally

### Option 1 — Python (easiest)
```bash
cd ivanchat-pwa
python3 -m http.server 8080
# Open http://localhost:8080
```

### Option 2 — Node.js
```bash
npx serve ivanchat-pwa
```

### Option 3 — VS Code Live Server
Right-click `index.html` → Open with Live Server

## How to Install as PWA

### Android (Chrome)
1. Open in Chrome
2. Tap the 3-dot menu → "Add to Home screen"
3. Tap Install — app icon appears on home screen!

### iPhone (Safari)
1. Open in Safari
2. Tap Share button (box with arrow)
3. Tap "Add to Home Screen"
4. Tap Add — done!

### Desktop (Chrome/Edge)
1. Open in Chrome or Edge
2. Click the install icon in the address bar (⊕)
3. Click Install

## Features
- ✅ WhatsApp-identical dark UI
- ✅ Chat list with unread badges, pinned, muted
- ✅ Real message bubbles with tails + read receipts (✓✓)
- ✅ Typing indicator animation
- ✅ Auto-replies from contacts
- ✅ Status tab
- ✅ Calls tab
- ✅ Context menu (long press / right click)
- ✅ Swipe back gesture (mobile)
- ✅ Login / Register screens
- ✅ Offline support via Service Worker
- ✅ Installable on any device

## Database (Production)
| Feature | DB Needed |
|---|---|
| Auth | PostgreSQL (users) |
| Messages | MongoDB (messages) |
| Online status | Redis |
| Media | AWS S3 |
| Real-time | Socket.io |
| Push notifications | Firebase FCM |
