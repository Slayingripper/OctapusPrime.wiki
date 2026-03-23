# Troubleshooting

## Docker Issues

### Container won't start

```bash
# Check logs
sudo docker compose logs -f

# Rebuild from scratch
sudo docker compose down
sudo docker compose up --build -d
```

### Port 8080 already in use

```bash
# Find what's using port 8080
sudo lsof -i :8080
# Kill it or change the port in server.py
```

---

## WiFi Module Issues

### No wireless interfaces detected

1. Verify the adapter is plugged in: `lsusb`
2. Check kernel detection: `dmesg | tail -20`
3. Verify driver loaded: `lsmod | grep ath9k` (or your driver)
4. Inside Docker, ensure `privileged: true` and `network_mode: host` are set

### Monitor mode fails

```bash
# Kill processes that interfere
sudo airmon-ng check kill

# Try manually
sudo airmon-ng start wlan0

# Verify
iwconfig
```

### Scan returns 0 networks

- Ensure monitor mode is enabled (interface shows as `wlan0mon` or similar)
- Try a longer scan duration (30+ seconds)
- Check that the adapter supports the 2.4 GHz and/or 5 GHz bands you're scanning
- Root-owned temp files can interfere — the app handles cleanup automatically

### Handshake capture fails

- Not all capture attempts will succeed — clients must reconnect during the capture window
- Use **Retry Capture** on failed attempts
- Networks with active clients are more likely to yield handshakes
- Targeted per-client deauth (when clients are detected) has a higher success rate

### WPA-SEC submission fails

- Verify your API key in Settings → WPA-SEC Configuration → Test Key
- Only verified handshakes (marked "✓ Valid") can be submitted
- Check network connectivity to wpa-sec.stanev.org

---

## GPIO Issues

### Permission denied

```bash
# Run as root or add user to gpio group
sudo usermod -aG gpio $USER
# In Docker, ensure privileged: true
```

### Button not responding

- Verify pin numbers in Settings match your wiring
- Use the **Test** button in Settings to check hardware
- Ensure pull-up/pull-down resistors are correct for your button type

---

## General Issues

### Settings not saving

- Check file permissions on `settings.json` in the project root
- In Docker, the settings file is inside the container — use `docker cp` to back up

### Logs not appearing

- Check `./logs/` directory exists and is writable
- In Docker, verify the volume mount: `./logs:/opt/octapusprime/bin/logs`

### WebSocket connection fails

- Ensure you're accessing the UI from the same network
- Check firewall rules for port 8080
- Try clearing browser cache and refreshing

---

## Debug Commands

```bash
# Docker: shell into container
sudo docker exec -it octapus bash

# Check service status
sudo systemctl status octapus-web.service

# View live logs
sudo journalctl -u octapus-web.service -f

# Test API
curl http://localhost:8080/api/wifi/status | python3 -m json.tool

# Verify tool installations
for tool in nmap gobuster sqlmap hydra aircrack-ng; do
  command -v $tool && echo "OK: $tool" || echo "MISSING: $tool"
done
```

---

## Getting Help

- Open an issue on [GitHub](https://github.com/Slayingripper/OctapusPrime/issues)
- Check the [Help page](/help) in the web UI for built-in documentation
