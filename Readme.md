# 🚀 Django Application Deployment on AWS EC2

A complete production deployment of a Django-based Social Media Web Application on AWS EC2 using **Gunicorn**, **Nginx**, **Route 53**, and **SSL (Let's Encrypt)**.

🌐 **Live URL:** [clouddevopspro.online](https://clouddevopspro.online)

---

## 🏗️ Architecture

```
User Request
     │
     ▼
  Internet
     │
     ▼
  Route 53 (DNS)
     │
     ▼
  AWS EC2 (Ubuntu 22.04)
     │
     ▼
  Nginx (Reverse Proxy) ──► Static/Media Files
     │
     ▼
  Gunicorn (WSGI Server)
     │
     ▼
  Django Application
     │
     ▼
  SQLite Database
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Cloud Provider | AWS EC2 |
| Operating System | Ubuntu 22.04 LTS |
| Web Framework | Django (Python) |
| WSGI Server | Gunicorn |
| Reverse Proxy | Nginx |
| DNS Management | AWS Route 53 |
| SSL Certificate | Let's Encrypt (Certbot) |
| Process Manager | systemd |
| Firewall | UFW |

---

## 📋 Deployment Steps

### Step 1 — Launch EC2 Instance
- Ubuntu 22.04 LTS AMI
- Configure Security Groups: ports 22 (SSH), 80 (HTTP), 443 (HTTPS)

### Step 2 — Server Setup
```bash
apt update && apt upgrade -y
apt install -y python3 python3-pip python3-venv nginx gunicorn git
```

### Step 3 — Clone & Configure Project
```bash
cd /dj/social_media
git clone https://github.com/sunilkumar0633/social_media.git
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Step 4 — Run Migrations & Collect Static Files
```bash
python manage.py migrate
python manage.py collectstatic --noinput
```

### Step 5 — Configure Gunicorn as systemd Service
```ini
# /etc/systemd/system/gunicorn.service
[Unit]
Description=Gunicorn daemon for Django app
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/dj/social_media
ExecStart=/dj/social_media/venv/bin/gunicorn \
          --workers 3 \
          --bind unix:/dj/social_media/social.sock \
          social.wsgi:application

[Install]
WantedBy=multi-user.target
```
```bash
systemctl daemon-reload
systemctl enable gunicorn
systemctl start gunicorn
```

### Step 6 — Configure Nginx as Reverse Proxy
```nginx
# /etc/nginx/sites-available/social_media
server {
    server_name clouddevopspro.online www.clouddevopspro.online;

    location / {
        include proxy_params;
        proxy_pass http://unix:/dj/social_media/social.sock;
    }

    location /static/ {
        root /dj/social_media;
    }

    location /media/ {
        root /dj/social_media;
    }
}
```
```bash
ln -s /etc/nginx/sites-available/social_media /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx
```

### Step 7 — Domain Setup with Route 53
- Created Hosted Zone for `clouddevopspro.online`
- Added **A Record** pointing to EC2 Public IP
- Added **CNAME Record** for `www` subdomain

### Step 8 — SSL Certificate with Certbot
```bash
apt install certbot python3-certbot-nginx
certbot --nginx -d clouddevopspro.online -d www.clouddevopspro.online
```
✅ HTTPS successfully enabled!

---

## ⚔️ Challenges Faced & Solutions

### 1. Gunicorn Service Failed to Start
**Issue:** `systemctl status gunicorn` mein service repeatedly fail ho rahi thi.

**Root Cause:** Systemd service file mein `WorkingDirectory` aur `ExecStart` configuration galat thi.

**Solution:** Service file correct ki, daemon reload karke service restart ki.

---

### 2. Django Worker Failed to Boot
**Issue:**
```
gunicorn.errors.HaltServer: Worker failed to boot
```
**Root Cause:** `settings.py` mein syntax error tha. `ALLOWED_HOSTS` incorrectly configured tha.

**Solution:** Django logs analyze kiye, syntax error fix ki aur `ALLOWED_HOSTS` properly set kiya.

---

### 3. Website Showing Nginx Default Page
**Issue:** Domain open karne par Django app ki jagah "Welcome to nginx!" page aa raha tha.

**Root Cause:** Default Nginx site enabled thi, custom site active nahi thi.

**Solution:** Default site disable ki, custom Nginx server block configure kiya.

---

### 4. Domain Not Routing Correctly
**Issue:** EC2 Public IP par website chal rahi thi, domain par nahi.

**Root Cause:** DNS records aur `server_name` configuration verify karni padi.

**Solution:** Route 53 mein A Record aur CNAME records configure kiye, Nginx `server_name` update kiya.

---

### 5. Static Files Not Loading
**Issue:** CSS/JS files load nahi ho rahi thi after deployment.

**Solution:** `collectstatic` run ki, Nginx mein `/static/` aur `/media/` locations properly configure ki.

---

### 6. Linux & Server Administration Learning Curve
First time working with production Linux server. Learned:
- SSH access & key management
- File permissions & ownership
- systemd service management
- Nginx configuration & debugging
- Log analysis (`journalctl`, `nginx error.log`)
- Python virtual environments on server
- UFW firewall rules

---

## 📈 Key Learnings

- How a real production web stack works end-to-end
- Difference between development server and production deployment
- DNS propagation and domain routing
- SSL/TLS certificate setup and auto-renewal
- Debugging production issues using system logs
- Linux server administration fundamentals

---

## 📊 Result

| Metric | Status |
|--------|--------|
| Application | ✅ Live |
| HTTPS | ✅ Enabled |
| Domain | ✅ Configured |
| Gunicorn | ✅ Running as systemd service |
| Nginx | ✅ Configured as reverse proxy |
| Static Files | ✅ Served correctly |