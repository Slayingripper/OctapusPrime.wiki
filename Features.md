# Features

## 40+ Security Tools Suite

| Category | Tools |
|----------|-------|
| **Network Discovery** | Nmap, Masscan, Zmap, Amass, Subfinder |
| **Web Application Testing** | Gobuster, FFuF, Feroxbuster, Nikto, WhatWeb, SQLMap, Nuclei |
| **Vulnerability Scanning** | Nuclei, Trivy, TestSSL |
| **Credential Attacks** | Hydra, John the Ripper, Hashcat |
| **Information Gathering** | TheHarvester, Amass, Subfinder, Shodan |
| **Enumeration** | Enum4linux, NBTScan, LDAP Search, SNMP Check, SMB Client |
| **Specialised** | EyeWitness, GitLeaks, Dirsearch, WPScan |

All tools are pre-installed inside the Docker image so nothing extra is needed after `docker compose up`.

---

## Advanced IFTTT Scenario Builder

Build multi-step penetration-testing workflows with intelligent conditional logic:

- **Conditional Execution** — IF-THEN rules based on previous step output, regex matches, variable existence, or exit status
- **Variable Extraction** — capture data from tool output with regex and feed it into subsequent steps
- **Dynamic Substitution** — `{target}`, `{network}`, `{timestamp}`, `{scan_id}` plus custom extracted variables
- **Example Library** — pre-built scenarios (`quick_discovery`, `full_bruteforce`, `web_audit`, etc.)
- **Save / Load / Share** — JSON-based scenario files in the `scenarios/` directory
- **Real-time Validation** — argument and variable syntax checked before execution

### Example workflow

```
Step 1: Nmap scan → extract {web_ports}
Step 2: Gobuster (IF web_ports exists) → extract {directories}
Step 3: Nuclei (IF directories found) → scan discovered web apps
```

---

## WiFi Pwn Module

A Pwnagotchi-inspired WiFi attack module accessible from the web UI at `/wifipwn`:

| Feature | Description |
|---------|-------------|
| **Interface Detection** | Auto-detects wireless adapters via 4 fallback methods (`/sys`, `/proc`, `iw`, `iwconfig`) |
| **Monitor Mode** | Enable/disable monitor mode with automatic interface rename handling |
| **Network Scanning** | Discover nearby access points with ESSID, BSSID, channel, power, encryption & connected clients |
| **Deauthentication** | Broadcast + targeted per-client deauth to force WPA handshake reconnection |
| **Handshake Capture** | Captures `.cap` files and verifies them with `aircrack-ng` before allowing submission |
| **Auto Hunt** | One-click mode: scan → filter WPA → sort by signal → capture top 3 → submit |
| **AP Whitelist** | Protect specific access points from auto-hunt attacks with a per-AP shield toggle |
| **WPA-SEC Submission** | Submit verified handshakes to [wpa-sec.stanev.org](https://wpa-sec.stanev.org) for cloud cracking |
| **Result Checking** | Query WPA-SEC for cracked passwords |
| **Live Spectrum Scanner** | Real-time signal strength monitoring with animated bars for direction-finding |
| **State Persistence** | Captures, networks and whitelist survive page refreshes and container restarts via `wifi_state.json` |
| **Retry Capture** | Re-attempt handshake capture on previously failed networks |

---

## Web Interface

- **Cyberpunk Dark Theme** — professional `#39ff14` neon-green design across all pages
- **Responsive Layout** — works on desktop, tablet, and mobile
- **Real-time WebSocket Logs** — live tool output streaming via Flask-SocketIO
- **Tool Categories** — organised dropdowns with descriptions
- **Variable Picker** — visual variable selection in the scenario builder
- **Keyboard Shortcuts** — power-user productivity features

### Pages

| Route | Page |
|-------|------|
| `/` | Landing page with octopus animation |
| `/dashboard` | Tool dashboard & execution |
| `/scenario_maker` | IFTTT scenario builder |
| `/wifipwn` | WiFi Pwn module |
| `/settings` | GPIO config, network interface, WPA-SEC key |
| `/logs` | Historical execution logs |
| `/help` | Built-in documentation |
| `/about` | Project information |
| `/updates` | Update management |
| `/demo` | Interactive demo |

---

## GPIO Hardware Integration

- **Scan Button** (GPIO 17) — trigger pre-configured scan scenarios headlessly
- **MAC Changer Button** (GPIO 23) — rotate MAC address on demand
- **Status LED** (GPIO 27) — visual feedback for scan progress and completion
- **Configurable** — pin assignments adjustable from the Settings page
- **Caching** — GPIO objects are cached to avoid re-initialisation errors

---

## Docker Deployment

The entire stack runs in a single container:

- **Base Image:** Ubuntu 22.04
- **Network:** `network_mode: host` — full access to host network and WiFi adapters
- **Privileges:** `privileged: true` with `NET_ADMIN` + `NET_RAW` capabilities
- **Volumes:** `logs/` and `scenarios/` bind-mounted for persistence
- **Build:** `docker compose up --build -d`

---

## Backend Architecture

- **Flask + Flask-SocketIO** — port 8080, `async_mode="threading"`
- **Thread-safe execution** — parallel tool runs with proper resource management
- **RESTful API** — complete JSON API for every feature (see [API Reference](API-Reference))
- **State persistence** — `settings.json` + `wifi_state.json`
- **Comprehensive logging** — timestamped execution logs with variable extraction