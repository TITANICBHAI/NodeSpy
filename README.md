# NodeSpy

**NodeSpy** is an Android developer tool that uses the Accessibility API to live-inspect, pin and export the UI node tree of any app running on your device.

---

## Features

- **Floating Bubble** — draggable overlay that stays on top of every app
- **Persistent Notification** with one-tap action buttons:
  - `LOG: ON / OFF` — toggle continuous node-tree capture
  - `SNAP: ON / OFF` — toggle automatic screenshot on each window change
  - `Export` — share captured data as JSON
  - `Clear` — wipe pinned nodes
  - `Stop` — shut NodeSpy down
- **TAP mode** — tap any on-screen element to highlight and pin its node
- **REGION mode** — drag a rectangle to bulk-select nodes inside it
- **One-tap STOP** — `STOP NODE SPY` button directly in the green overlay bar
- **JSON export** — generates automation-ready rules for each pinned node
- **Screenshot capture** — JPEG screenshots linked to each capture event (Android 11+)
- **Crash-safe** — WindowManager double-add guard; `runCatching` on all overlay ops

---

## Requirements

| Item | Minimum |
|---|---|
| Android | 8.0 (API 26) |
| Screenshot (SNAP) | Android 11 (API 30) |
| Permissions | Accessibility Service, Draw Over Other Apps, (optional) Post Notifications |

---

## Building

```bash
./gradlew assembleDebug
# APK -> app/build/outputs/apk/debug/app-debug.apk
```

Or import into Android Studio and run on a device/emulator.

---

## How it works

1. Grant **Accessibility** permission — Settings > Accessibility > NodeSpy
2. Grant **Draw Over Other Apps** permission
3. Tap **Launch Bubble** in the NodeSpy app — a green `NS` bubble appears
4. Tap the bubble to open the control panel
5. Choose **Tap Select** or **Region** to enter selection mode
6. Pin the elements you need, then tap **Export** to share the JSON rules

---

## License

MIT
