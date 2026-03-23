# Prerequisites

## Hardware Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | Debian 12 / Ubuntu 22.04 | DietPi, Kali Linux |
| **RAM** | 2 GB | 4 GB+ |
| **Storage** | 10 GB | 20 GB+ |
| **Privileges** | root / sudo | root / sudo |
| **Network** | Port 8080 reachable | Static IP |

## Software Requirements

| Component | Version | Notes |
|-----------|---------|-------|
| Python | 3.8+ | Installed via distro packages |
| Docker | 20.10+ | Only if using Docker deployment |
| Docker Compose | v2+ | Plugin or standalone |

## Optional Hardware

| Component | Purpose |
|-----------|---------|
| **WiFi adapter** (monitor-mode capable) | WiFi Pwn module — handshake capture, scanning, deauth |
| **GPIO header** (RPi / Neo Pi) | Physical scan button (GPIO 17), MAC changer (GPIO 23), status LED (GPIO 27) |
| **ZeroTier** | Remote access to headless deployment |

## Python Dependencies

Installed automatically from `requirements.txt`:

| Package | Purpose |
|---------|---------|
| Flask | Web server |
| Flask-SocketIO | Real-time WebSocket communication |
| eventlet | Async networking |
| requests | HTTP client for WPA-SEC API |
| netifaces | Network interface detection |
| gpiozero / lgpio | GPIO hardware control (optional) |

## Supported WiFi Adapters

Any adapter with **monitor mode** support works. Tested chipsets:

- Atheros AR9271 (ath9k_htl) — e.g. Alfa AWUS036NHA
- Realtek RTL8812AU — e.g. Alfa AWUS036ACH
- Ralink RT3070 — e.g. Alfa AWUS036NH

---

See [Installation Guide](Installation-Guide) for setup instructions.
