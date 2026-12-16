# How can I have pianobar use port 80 on Ubuntu?

[Back to the README](../README.md)

Port 80 is a privileged port (below 1024) and requires special permissions. Here are your options:

**Option 1: Use setcap (Recommended for development/home use)**

Grant pianobar permission to bind to privileged ports without running as root:

```bash
# Give pianobar capability to bind to privileged ports
sudo setcap 'cap_net_bind_service=+ep' /usr/local/bin/pianobar

# Verify it worked
getcap /usr/local/bin/pianobar
```

Then configure `~/.config/pianobar/config`:

```ini
websocket_port = 80
websocket_host = 0.0.0.0
```

Note: You'll need to reapply `setcap` after each pianobar upgrade/rebuild.

**Option 2: Port forwarding with iptables**

Keep pianobar on a high port and forward port 80 to it:

```bash
# Forward port 80 to port 8080
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080

# Make persistent
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

Configure `~/.config/pianobar/config`:

```ini
websocket_port = 8080
websocket_host = 0.0.0.0
```

Access at `http://your-ip/` (externally routes to port 8080 internally).

**Option 3: Reverse proxy with nginx (Recommended for production)**

Install and configure nginx:

```bash
sudo apt install nginx
```

Create `/etc/nginx/sites-available/pianobar`:

```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

Use long timeouts (e.g. 3600s) for `proxy_read_timeout` and `proxy_send_timeout` so the proxy does not close idle WebSocket connections before the server or clients do.

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/pianobar /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Configure `~/.config/pianobar/config`:

```ini
websocket_port = 8080
websocket_host = 127.0.0.1
```

This provides better security, logging, and SSL support. Note that `websocket_host` is set to `127.0.0.1` so only nginx can access pianobar directly.
