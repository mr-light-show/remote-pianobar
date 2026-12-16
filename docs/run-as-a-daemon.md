# How can I run pianobar in web mode as a daemon on system startup?

[Back to the README](../README.md)

You can use systemd to automatically start pianobar in daemon mode on boot. This works identically on both headless and GUI Ubuntu installations.

**Step 1: Configure pianobar for daemon mode**

Create or edit `~/.config/pianobar/config`:

```ini
# Pandora credentials
user = your_email@example.com
password = your_password

# Daemon mode settings
ui_mode = web
websocket_port = 8080
websocket_host = 0.0.0.0

# Daemon-specific settings
pid_file = /tmp/pianobar.pid
log_file = ~/.config/pianobar/pianobar.log
```

**Step 2: Create systemd user service**

Create `~/.config/systemd/user/pianobar.service`:

```ini
[Unit]
Description=Remote Pianobar Daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
ExecStartPre=/bin/sleep 5
ExecStart=/usr/local/bin/pianobar
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

**Step 3: Enable and start the service**

```bash
# Reload systemd configuration
systemctl --user daemon-reload

# Enable service to start on boot
systemctl --user enable pianobar

# Start service now
systemctl --user start pianobar

# Check status
systemctl --user status pianobar
```

**Step 4: Enable lingering for headless systems**

On headless systems (no GUI login), the user's systemd manager only starts after login, which never happens. Enable "lingering" to start the user manager at boot:

```bash
# Required for headless systems (e.g., Raspberry Pi without desktop)
loginctl enable-linger $USER

# Verify lingering is enabled
loginctl show-user $USER | grep Linger
```

Skip this step if you always log in via GUI or SSH before needing pianobar.

**Managing the daemon:**

```bash
# View logs in real-time
journalctl --user -u pianobar -f

# Stop the service
systemctl --user stop pianobar

# Restart the service
systemctl --user restart pianobar

# Disable autostart
systemctl --user disable pianobar
```

Access the web interface at `http://localhost:8080/` (or use your server's IP if `websocket_host` is set to `0.0.0.0`).
