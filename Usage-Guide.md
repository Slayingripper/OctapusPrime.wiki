# Usage Guide

## Accessing the Web UI

After starting OctapusPrime (via Docker or bare-metal), open your browser to:

```
http://<device-ip>:8080
```

You'll see the **landing page** with octopus-themed navigation to all modules.

---

## Navigation

| Page | Route | Description |
|------|-------|-------------|
| Landing | `/` | Main page with links to all features |
| Dashboard | `/dashboard` | Tool execution dashboard with 40+ tools |
| Scenario Builder | `/scenario_maker` | IFTTT workflow builder |
| WiFi Pwn | `/wifipwn` | WiFi handshake capture module |
| Settings | `/settings` | GPIO, network, WPA-SEC configuration |
| Logs | `/logs` | Historical execution logs |
| Help | `/help` | Built-in documentation |
| About | `/about` | Project info |
| Updates | `/updates` | Update management |
| Demo | `/demo` | Interactive demo |

---

## Dashboard — Running Tools

1. Navigate to `/dashboard`
2. Select a **tool category** from the dropdown (Network Discovery, Web Testing, etc.)
3. Choose a specific **tool** (e.g. Nmap, Gobuster)
4. Enter **arguments** — use the variable picker to insert dynamic values
5. Click **Run** to execute
6. Watch **real-time output** stream in the log panel

---

## Scenario Builder — IFTTT Workflows

Navigate to `/scenario_maker` to create multi-step penetration testing workflows.

### Creating a Scenario

1. Click **Add Step**
2. Select a tool and configure arguments
3. Set the **condition** for when the step should execute:
   - **Always** — runs unconditionally
   - **Previous Step Contains** — runs if previous output contains text
   - **Previous Step Matches Regex** — regex match on output
   - **Variable Exists** — runs if a variable has been set
   - **Variable Equals** — runs if variable matches a value
   - **Previous Step Success/Failure** — based on exit code
4. Optionally add **variable extraction** regex to capture data
5. Repeat for each step
6. **Save** the scenario (stored as JSON in `scenarios/`)

### Running a Scenario

- Click **Run Scenario** from the builder
- Or trigger via API: `POST /api/run_scenario`
- Or trigger via the **GPIO button** (GPIO 17)

### Example Scenarios

Pre-built scenarios are included in `scenarios/`:

| File | Description |
|------|-------------|
| `quick_discovery.json` | Fast port scan + service detection |
| `full_bruteforce.json` | Comprehensive credential attack |
| `web_audit.json` | Web application security audit |

### Built-in Variables

| Variable | Value |
|----------|-------|
| `{target}` | Primary scan target |
| `{network}` | Network range |
| `{timestamp}` | Current timestamp |
| `{scan_id}` | Unique scan identifier |

Custom variables are extracted from tool output using regex patterns and available in subsequent steps.

---

## WiFi Pwn Module

See the dedicated **[WiFi Pwn Module](WiFi-Pwn-Module)** page for full documentation on:

- Monitor mode, scanning, deauth, handshake capture
- Auto Hunt with AP whitelisting
- Live spectrum scanner
- WPA-SEC integration

---

## Settings

Navigate to `/settings` to configure:

### GPIO Configuration
- **Scan Button Pin** (default: GPIO 17)
- **MAC Changer Button Pin** (default: GPIO 23)
- **Status LED Pin** (default: GPIO 27)
- **Test** buttons to verify hardware

### Network Configuration
- **Network Interface** — select the interface for CIDR detection
- **Target** — default scan target

### WPA-SEC Configuration
- **API Key** — your wpa-sec.stanev.org key
- **Test Key** — verify the key works

---

## Physical GPIO Buttons

For headless operation on ARM boards:

| Button | GPIO | Action |
|--------|------|--------|
| Scan | 17 | Trigger the configured scan scenario |
| MAC Changer | 23 | Rotate MAC address on the network interface |
| LED | 27 | Indicates scan status (on = running, off = idle) |

Connect a momentary push button between the GPIO pin and ground. The LED connects to its GPIO pin through an appropriate resistor.

---

## Viewing Logs

Navigate to `/logs` to see:

- Historical execution results
- Tool output with timestamps
- Variable extraction results
- Conditional logic decisions

Logs are also accessible at `./logs/` on the host (bind-mounted from the container).
