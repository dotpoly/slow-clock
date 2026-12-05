# Slow Clock deployment on toys-server

Slow Clock uses the native static-site release pattern on `toys-server`: a dedicated unprivileged user polls GitHub `main` every 15 minutes, extracts only root public files plus `assets/published/` into an immutable release directory, and atomically switches Nginx to the new release. Nginx listens only on `127.0.0.1:8085`; Tailscale Serve provides the Tailnet route.

## First deployment

Run these privileged commands on `toys-server` from a checkout of this repository:

```bash
sudo useradd --system --user-group --home-dir /var/lib/slow-clock --shell /usr/sbin/nologin slow-clock-deploy
sudo install -d -o slow-clock-deploy -g slow-clock-deploy -m 0755 /usr/local/lib/slow-clock

sudo install -o root -g root -m 0644 deploy/slow-clock.nginx.conf /etc/nginx/sites-available/slow-clock
sudo ln -sfn /etc/nginx/sites-available/slow-clock /etc/nginx/sites-enabled/slow-clock

sudo install -o root -g root -m 0755 deploy/update-site.py /usr/local/lib/slow-clock/update-site.py
sudo install -o root -g root -m 0644 deploy/slow-clock-update.service /etc/systemd/system/slow-clock-update.service
sudo install -o root -g root -m 0644 deploy/slow-clock-update.timer /etc/systemd/system/slow-clock-update.timer

sudo systemctl daemon-reload
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl enable --now slow-clock-update.timer
sudo systemctl start slow-clock-update.service
```

Confirm that Nginx is serving the first release locally:

```bash
sudo systemctl status slow-clock-update.service --no-pager
curl -I http://127.0.0.1:8085/
```

Then expose the local site to the Tailnet. This command keeps the service private to Tailnet members:

```bash
sudo tailscale serve --bg --https=443 http://127.0.0.1:8085
tailscale serve status
```

## Ongoing publishing

Each push to GitHub `main` is collected within 15 minutes. To publish immediately after a push:

```bash
sudo systemctl start slow-clock-update.service
```

If `deploy/update-site.py` changes, install its updated copy before starting the service:

```bash
sudo install -o root -g root -m 0755 deploy/update-site.py /usr/local/lib/slow-clock/update-site.py
sudo systemctl start slow-clock-update.service
```
