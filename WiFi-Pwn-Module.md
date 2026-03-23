# WiFi Pwn Module

The WiFi Pwn module is a **Pwnagotchi-inspired** wireless attack tool built into OctapusPrime. It automates WPA handshake capture, deauthentication, cloud cracking via WPA-SEC, and real-time spectrum analysis — all from the web UI at `/wifipwn`.

---

## Overview

```
[Select Interface] → [Enable Monitor Mode] → [Scan Networks]
                                                    ↓
    [Live Spectrum] ← ← ← ← ← ← ← ← ← [Discovered APs]
                                                    ↓
                                          [Deauth + Capture]
                                                    ↓
                                          [Verify Handshake]
                                                    ↓
                                        [Submit to WPA-SEC]
                                                    ↓
                                        [Check for Password]
```

---

## Getting Started

1. **Navigate** to `/wifipwn` from the main dashboard
2. **Select** your wireless interface from the dropdown (auto-detected)
3. **Enable Monitor Mode** — the adapter switches to monitor mode (e.g. `wlan0` → `wlan0mon`)
4. **Scan Networks** — discover nearby APs with ESSID, BSSID, channel, power, encryption & connected clients
5. **Capture** — click "Capture" on any WPA network to deauth clients and grab the handshake
6. **Submit** — send verified `.cap` files to WPA-SEC for cloud cracking
7. **Check Results** — poll WPA-SEC for cracked passwords

---

## Auto Hunt

One-click automated mode that:

1. Scans for nearby networks
2. Filters for WPA-encrypted APs with a visible ESSID
3. Sorts by signal strength (strongest first)
4. Skips whitelisted APs and already-captured networks
5. Captures handshakes from the top 3 targets
6. Submits verified captures to WPA-SEC

Click **Auto Hunt** to start, **Stop** to abort.

---

## AP Whitelist

Protect specific access points from being attacked during Auto Hunt:

- In the **Networks** table, each AP has a **shield button** (🛡️)
- Click it to **toggle whitelist** status — the button glows cyan and a "WL" badge appears
- Whitelisted APs are **dimmed** in the table and their "Capture" button is hidden
- Auto Hunt **automatically skips** whitelisted BSSIDs
- The whitelist persists across page refreshes and container restarts (saved in `wifi_state.json`)

### Whitelist API

```bash
# Add to whitelist
curl -X POST http://localhost:8080/api/wifi/whitelist \
  -H "Content-Type: application/json" \
  -d '{"action": "add", "bssid": "AA:BB:CC:DD:EE:FF"}'

# Remove from whitelist
curl -X POST http://localhost:8080/api/wifi/whitelist \
  -H "Content-Type: application/json" \
  -d '{"action": "remove", "bssid": "AA:BB:CC:DD:EE:FF"}'
```

---

## Deauthentication

When capturing a handshake, OctapusPrime sends deauth frames to force clients to reconnect:

- **Broadcast deauth** — disconnects all clients from the AP
- **Targeted per-client deauth** — if connected clients are detected during the scan, each one is deauthed individually for higher success rate
- Deauth runs in a **parallel background thread** alongside the handshake capture

---

## Handshake Verification

Before allowing submission to WPA-SEC, every `.cap` file is verified:

1. `aircrack-ng` checks for a valid WPA handshake in the capture file
2. Captures are marked as **"✓ Valid"** or **"✗ No Handshake"**
3. Only verified captures show the "Submit" button
4. Unverified captures show a **"Retry Capture"** button

---

## WPA-SEC Integration

OctapusPrime submits verified handshakes to [wpa-sec.stanev.org](https://wpa-sec.stanev.org) for distributed cloud cracking.

### Setup

1. Go to **Settings** (`/settings`)
2. Enter your **WPA-SEC API Key** in the "WPA-SEC Configuration" section
3. Click **Test Key** to verify connectivity

### Duplicate Prevention

Four layers prevent re-submitting the same handshake:

1. Capture function deduplicates by BSSID before recording
2. `submit_to_wpasec()` checks the `submitted` flag
3. Server route verifies `submitted` status
4. Success marks the record as submitted internally

---

## Live Spectrum Scanner

Real-time WiFi signal strength monitoring for **direction-finding**:

- Continuously polls signal data from all visible APs
- Displays animated **signal bars** colour-coded by strength:
  - 🟢 Green (> -50 dBm) — strong
  - 🟡 Yellow (-50 to -70 dBm) — medium
  - 🔴 Red (< -70 dBm) — weak
- Walk around with the device to **triangulate AP locations** by watching signal levels change
- Click **Start Spectrum** / **Stop Spectrum** to toggle

---

## State Persistence

All WiFi module state is saved to `bin/webapp/handshakes/wifi_state.json`:

- Captured handshakes (with verification status)
- Discovered networks
- AP whitelist

State is restored on page refresh and container restart. Monitor mode and spectrum scanner states are also restored from the backend status endpoint.

---

## Files

| File | Purpose |
|------|---------|
| `bin/webapp/wifi_pwn.py` | Backend — WiFiPwnManager singleton |
| `bin/webapp/frontend/wifipwn.html` | Page HTML |
| `bin/webapp/static/js/wifipwn.js` | Frontend logic |
| `bin/webapp/static/css/wifipwn.css` | Styling |
| `bin/webapp/handshakes/` | Captured `.cap` files + `wifi_state.json` |
