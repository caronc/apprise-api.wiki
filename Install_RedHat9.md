# 📦 Installing and Running Apprise API on RHEL 9.x

This guide explains how to install [Apprise API](https://github.com/caronc/apprise-api) on **Red Hat Enterprise Linux 9 or Rocky Linux 9**, configure it to run as a `systemd` service with **Gunicorn**, and use **NGINX** to serve static files and proxy traffic — required for Django to operate in production mode.

This tutorial can also be adapted to:
- Rocky Linux 9.x
- Oracle Linux 9.x

---

## 🛠️ Prerequisites

Install required system packages:

```sh
sudo dnf install -y python3 python3-pip python3-virtualenv git nginx
```

Enable and start the NGINX service:

```sh
sudo systemctl enable --now nginx
```

## 📥 Step 1: Clone and Prepare Apprise API
```sh
cd /opt
sudo git clone https://github.com/caronc/apprise-api.git
cd apprise-api

# Optional: assign proper ownership
sudo chown -R nginx:nginx .
```

## 🐍 Step 2: Set Up Virtual Environment
```sh
python3 -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## 🔧 Step 3: Create systemd Service
Create the unit file:
```sh
sudo nano /etc/systemd/system/apprise.service
```

Paste this:
```ini
[Unit]
Description=Apprise API Service
After=network.target

[Service]
User=nginx
Group=nginx
WorkingDirectory=/opt/apprise-api
ExecStart=/opt/apprise-api/venv/bin/gunicorn apprise_api.wsgi:application \
    --bind 127.0.0.1:8000 \
    --chdir /opt/apprise-api
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## ▶️ Step 4: Start the Apprise API Service
Reload systemd and enable the service:

```sh
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable --now apprise
```

## 🌐 Step 5: Configure NGINX Reverse Proxy for Static Files
Edit or create the file:

```sh
sudo nano /etc/nginx/conf.d/apprise.conf
```

Use this structure (based on [official example](https://github.com/caronc/apprise-api/blob/master/apprise_api/etc/nginx.conf)):

```nginx
server {
    listen 80;
    server_name your.domain.com;

    location /static/ {
        alias /opt/apprise-api/static/;
    }

    location / {
        proxy_pass         http://127.0.0.1:8000;
        proxy_redirect     off;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host $server_name;
    }
}
```

Enable and start NGINX:

```sh
ssudo nginx -t
sudo systemctl reload nginx
```

## 🧪 Step 6: Access Website

Visit https://127.0.0.1 and see if the Apprise API loads up okay.

## 🗂️ Log and Runtime Files
- App directory: `/opt/apprise-api`
- Static files: `/opt/apprise-api/static/`
- Gunicorn logs: `journalctl -u apprise`
- NGINX logs: `/var/log/nginx/access.log` and `/var/log/nginx/error.log`

Ensure the user (www by default) has permission to access/write these.

## 🧼 Service Management Commands
```sh
# Manage Apprise API
sudo systemctl start apprise
sudo systemctl restart apprise
sudo systemctl stop apprise
sudo systemctl status apprise

# Manage NGINX
sudo systemctl restart nginx
```