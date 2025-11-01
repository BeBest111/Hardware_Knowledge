# Server - Máy chủ và Kiến trúc Server

## 1. Server là gì?

Server (máy chủ) là máy tính được cấu hình để cung cấp dịch vụ cho các máy khác (clients) qua mạng. Server có thể là physical hardware hoặc software application.

## 2. Các loại Server

### 2.1. Theo chức năng

```
Application Server Types:
├── Web Server (Apache, Nginx)
│   └── Phục vụ HTTP requests, static files
│
├── Application Server (Tomcat, Node.js, Gunicorn)
│   └── Xử lý business logic, dynamic content
│
├── Database Server (PostgreSQL, MySQL, MongoDB)
│   └── Quản lý và truy vấn dữ liệu
│
├── File Server (FTP, NFS, Samba)
│   └── Lưu trữ và chia sẻ files
│
├── Mail Server (Postfix, Exchange)
│   └── Gửi/nhận email
│
├── DNS Server (BIND, PowerDNS)
│   └── Phân giải domain names
│
├── Proxy Server (Squid, HAProxy)
│   └── Forward requests, caching
│
└── Game Server
    └── Multiplayer game hosting
```

### 2.2. Theo quy mô

```
Entry-level Server:
├── CPU: 4-8 cores (Xeon E, Ryzen)
├── RAM: 16-32GB ECC
├── Storage: 1-2TB SATA/SSD
├── Network: 1Gbps
└── Use: Small business, learning

Mid-range Server:
├── CPU: 8-16 cores, multiple sockets
├── RAM: 64-128GB ECC
├── Storage: Multiple drives, RAID
├── Network: 10Gbps
└── Use: Medium business, departmental

Enterprise Server:
├── CPU: 32+ cores, 2-4 sockets
├── RAM: 256GB-1TB+ ECC
├── Storage: SAN/NAS, all-flash
├── Network: 25/40/100Gbps
├── Redundancy: Dual PSU, hot-swap
└── Use: Data center, cloud providers
```

## 3. Server Hardware

### 3.1. Form Factors

```
Tower Server:
┌────────────┐
│            │
│   [HDD]    │
│   [HDD]    │
│   [PSU]    │
│            │
└────────────┘
✅ Giống PC desktop
✅ Dễ nâng cấp
❌ Chiếm nhiều chỗ

Rack Server (1U, 2U, 4U):
╔═══════════════════════════╗
║ [O] [HDD][HDD] [PSU]     ║ 1U
╚═══════════════════════════╝
✅ Tiết kiệm không gian
✅ Chuẩn data center
✅ Dễ quản lý cable

Blade Server:
┌───────────────────┐
│ [Blade 1]         │
│ [Blade 2]         │
│ [Blade 3]         │
│ [Shared chassis]  │
└───────────────────┘
✅ Mật độ cao nhất
✅ Shared cooling/power
❌ Đắt nhất
```

### 3.2. CPU (Server-grade)

```
Intel Xeon:
├── Xeon E (Entry): 4-8 cores
├── Xeon W (Workstation): 8-28 cores
├── Xeon Silver: 8-16 cores
├── Xeon Gold: 16-28 cores
└── Xeon Platinum: 28-56 cores

AMD EPYC:
├── EPYC 7002 series: 8-64 cores
├── EPYC 7003 series: 8-64 cores
└── EPYC 9004 series: 16-96 cores

Features:
✅ ECC memory support
✅ Multiple CPU sockets (2-8 CPUs)
✅ More PCIe lanes
✅ RAS features (reliability)
✅ Higher TDP (150-280W)
```

### 3.3. RAM (ECC Memory)

```
ECC (Error-Correcting Code):
├── Detects single-bit errors
├── Corrects single-bit errors
├── Detects multi-bit errors
└── ~5% performance overhead

Why ECC for servers:
✅ Data integrity
✅ System stability
✅ 24/7 operation
✅ Critical applications

Types:
├── RDIMM (Registered): Standard server
├── LRDIMM (Load-Reduced): High capacity
└── NVDIMM: Persistent memory
```

### 3.4. Storage

```
Server Storage Options:
├── SATA HDD (7200 RPM)
│   └── Capacity: High, Speed: Slow, Use: Archive
│
├── SAS HDD (10K/15K RPM)
│   └── Capacity: Medium, Speed: Fast, Use: Database
│
├── SATA SSD
│   └── Capacity: Medium, Speed: Very Fast, Use: General
│
├── NVMe SSD
│   └── Capacity: Medium, Speed: Fastest, Use: High-performance
│
└── SAN/NAS (Network Storage)
    └── Centralized storage, shared

RAID Configurations:
├── RAID 0: Striping (speed, no redundancy)
├── RAID 1: Mirroring (redundancy, 50% capacity)
├── RAID 5: Striping + parity (good balance)
├── RAID 6: Double parity (better redundancy)
└── RAID 10: Mirror + Stripe (best performance + redundancy)
```

## 4. Web Server

### 4.1. Nginx

```nginx
# /etc/nginx/nginx.conf
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    # Basic settings
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;

    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript;

    # Virtual host
    server {
        listen 80;
        server_name example.com;

        # Static files
        location /static {
            alias /var/www/static;
            expires 30d;
        }

        # Proxy to application
        location / {
            proxy_pass http://localhost:8000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }

    # Load balancing
    upstream backend {
        least_conn;  # Load balancing method
        server app1.example.com:8000;
        server app2.example.com:8000;
        server app3.example.com:8000;
    }

    server {
        listen 80;
        server_name api.example.com;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

```bash
# Nginx commands
sudo nginx -t                 # Test configuration
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl reload nginx   # Reload config without downtime
sudo systemctl status nginx
```

### 4.2. Apache HTTP Server

```apache
# /etc/apache2/sites-available/example.conf
<VirtualHost *:80>
    ServerName example.com
    ServerAdmin admin@example.com
    DocumentRoot /var/www/html

    # Directory settings
    <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Logging
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    # Proxy to backend
    ProxyPass /api http://localhost:8000/api
    ProxyPassReverse /api http://localhost:8000/api
</VirtualHost>
```

```bash
# Apache commands
sudo a2ensite example.conf      # Enable site
sudo a2enmod rewrite proxy      # Enable modules
sudo systemctl restart apache2
sudo apache2ctl configtest      # Test config
```

## 5. Application Server

### 5.1. Node.js Application

```javascript
// server.js
const express = require('express');
const app = express();
const port = 3000;

// Middleware
app.use(express.json());

// Routes
app.get('/', (req, res) => {
    res.json({ message: 'Hello World' });
});

app.get('/api/users', (req, res) => {
    // Database query
    res.json([
        { id: 1, name: 'Alice' },
        { id: 2, name: 'Bob' }
    ]);
});

// Start server
app.listen(port, () => {
    console.log(`Server running on port ${port}`);
});
```

```bash
# Run with PM2 (process manager)
npm install -g pm2

pm2 start server.js --name "my-app"
pm2 list
pm2 logs my-app
pm2 restart my-app
pm2 stop my-app

# Auto-start on boot
pm2 startup
pm2 save
```

### 5.2. Python Application (Flask/Django)

```python
# Flask app
from flask import Flask, jsonify
app = Flask(__name__)

@app.route('/')
def hello():
    return jsonify(message='Hello World')

@app.route('/api/users')
def users():
    return jsonify([
        {'id': 1, 'name': 'Alice'},
        {'id': 2, 'name': 'Bob'}
    ])

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

```bash
# Run with Gunicorn (production WSGI server)
pip install gunicorn

# Development
flask run

# Production
gunicorn -w 4 -b 0.0.0.0:5000 app:app
# -w 4: 4 worker processes
# -b: bind address

# With Nginx as reverse proxy
# Nginx (port 80) → Gunicorn (port 5000)
```

### 5.3. Java Application (Spring Boot)

```java
// Application.java
@SpringBootApplication
@RestController
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public Map<String, String> hello() {
        return Map.of("message", "Hello World");
    }

    @GetMapping("/api/users")
    public List<User> users() {
        return List.of(
            new User(1, "Alice"),
            new User(2, "Bob")
        );
    }
}
```

```bash
# Build
./mvnw clean package

# Run
java -jar target/app.jar

# Run as service (systemd)
sudo systemctl start myapp
sudo systemctl enable myapp
```

## 6. Database Server

### 6.1. PostgreSQL

```bash
# Install PostgreSQL
sudo apt install postgresql postgresql-contrib

# Access PostgreSQL
sudo -u postgres psql

# Create database and user
CREATE DATABASE myapp;
CREATE USER myuser WITH ENCRYPTED PASSWORD 'mypass';
GRANT ALL PRIVILEGES ON DATABASE myapp TO myuser;

# Configure remote access
# /etc/postgresql/15/main/postgresql.conf
listen_addresses = '*'

# /etc/postgresql/15/main/pg_hba.conf
host    all    all    0.0.0.0/0    md5

# Restart
sudo systemctl restart postgresql
```

```sql
-- Performance tuning
-- /etc/postgresql/15/main/postgresql.conf

# Memory
shared_buffers = 256MB          # 25% of RAM
effective_cache_size = 1GB      # 50-75% of RAM
work_mem = 10MB                 # Per operation

# Connections
max_connections = 100

# Logging
log_min_duration_statement = 1000  # Log slow queries (>1s)

# Checkpoints
checkpoint_completion_target = 0.9
```

### 6.2. MySQL/MariaDB

```bash
# Install MySQL
sudo apt install mysql-server

# Secure installation
sudo mysql_secure_installation

# Access MySQL
sudo mysql -u root -p

# Create database and user
CREATE DATABASE myapp;
CREATE USER 'myuser'@'%' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON myapp.* TO 'myuser'@'%';
FLUSH PRIVILEGES;
```

### 6.3. Redis (Cache Server)

```bash
# Install Redis
sudo apt install redis-server

# Configure
sudo nano /etc/redis/redis.conf
# Set password
requirepass your_strong_password

# Allow remote connections
bind 0.0.0.0

# Restart
sudo systemctl restart redis

# Test
redis-cli
AUTH your_strong_password
SET key "value"
GET key
```

## 7. Server Architecture Patterns

### 7.1. Monolithic

```
┌─────────────────────────────┐
│      Single Application     │
│                             │
│  ┌───────────────────────┐  │
│  │   Web Layer           │  │
│  ├───────────────────────┤  │
│  │   Business Logic      │  │
│  ├───────────────────────┤  │
│  │   Data Access         │  │
│  └───────────────────────┘  │
│             ↓               │
│        Database             │
└─────────────────────────────┘

✅ Simple to develop & deploy
✅ Easy to test
❌ Hard to scale
❌ Technology lock-in
```

### 7.2. Microservices

```
┌─────────┐    ┌─────────┐    ┌─────────┐
│ User    │    │ Product │    │ Order   │
│ Service │    │ Service │    │ Service │
└────┬────┘    └────┬────┘    └────┬────┘
     │              │              │
     └──────┬───────┴───────┬──────┘
            │               │
        ┌───▼───────────────▼───┐
        │    API Gateway        │
        └───────────────────────┘
                   ↕
              Load Balancer
                   ↕
                Client

✅ Independent scaling
✅ Technology flexibility
✅ Fault isolation
❌ Complex deployment
❌ Network overhead
```

### 7.3. Load Balancing

```
                Internet
                   ↓
            [Load Balancer]
             /     |     \
            /      |      \
       Server1  Server2  Server3
          |        |        |
          └────────┴────────┘
                   |
              [Database]

Algorithms:
├── Round Robin: Rotate servers
├── Least Connections: Fewest active connections
├── IP Hash: Same client → same server
└── Weighted: Based on server capacity
```

## 8. Server Security

### 8.1. Firewall (UFW)

```bash
# Enable firewall
sudo ufw enable

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow specific IP
sudo ufw allow from 192.168.1.100

# Deny specific port
sudo ufw deny 3306/tcp

# Check status
sudo ufw status verbose
```

### 8.2. SSL/TLS (Let's Encrypt)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate for Nginx
sudo certbot --nginx -d example.com -d www.example.com

# Auto-renewal (crontab)
sudo certbot renew --dry-run

# Nginx config with SSL
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://localhost:8000;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}
```

### 8.3. Security Best Practices

```bash
# Disable root login
sudo nano /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no  # Use SSH keys only

# Fail2ban (block brute force)
sudo apt install fail2ban
sudo systemctl enable fail2ban

# Keep system updated
sudo apt update && sudo apt upgrade -y

# Use strong passwords
# Install password generator
sudo apt install pwgen
pwgen -s 20 1  # Generate 20-char password

# Regular backups
# Automated backup script
#!/bin/bash
DATE=$(date +%Y%m%d)
tar czf /backup/db-$DATE.tar.gz /var/lib/postgresql
# Upload to cloud storage
```

## 9. Monitoring và Logging

### 9.1. System Monitoring

```bash
# CPU, Memory, Disk
htop
top
free -h
df -h

# Network
netstat -tulpn
ss -tulpn

# Disk I/O
iostat
iotop

# Process monitoring
ps aux | grep nginx
pgrep -af python
```

### 9.2. Application Monitoring

```python
# Prometheus + Grafana
from prometheus_client import Counter, Histogram, start_http_server
import time

# Metrics
requests_total = Counter('requests_total', 'Total requests')
request_duration = Histogram('request_duration_seconds', 'Request duration')

@request_duration.time()
def handle_request():
    requests_total.inc()
    # Process request
    time.sleep(0.1)

# Expose metrics
start_http_server(8000)
```

### 9.3. Centralized Logging (ELK Stack)

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│  App 1   │───▶│          │───▶│          │
│  Logs    │    │ Logstash │    │ Elastic- │
├──────────┤    │  (Parse) │    │  search  │
│  App 2   │───▶│          │───▶│ (Store)  │
│  Logs    │    │          │    │          │
└──────────┘    └──────────┘    └────┬─────┘
                                     │
                                     ▼
                                ┌──────────┐
                                │ Kibana   │
                                │ (Visuali-│
                                │  ze)     │
                                └──────────┘
```

## 10. Cloud Server vs Physical Server

| Aspect | Cloud | Physical |
|--------|-------|----------|
| **Cost** | Pay-as-you-go | Upfront hardware |
| **Scalability** | Easy, instant | Limited, manual |
| **Maintenance** | Provider handles | You handle |
| **Control** | Limited | Full |
| **Location** | Anywhere | Fixed |
| **Setup time** | Minutes | Days/weeks |

**Cloud Providers:**
- AWS (EC2, RDS, S3)
- Google Cloud (Compute Engine, Cloud SQL)
- Azure (Virtual Machines, Azure SQL)
- DigitalOcean (Droplets)
- Linode, Vultr, Hetzner

## Tài liệu tham khảo
- Nginx Documentation
- Apache HTTP Server Documentation
- PostgreSQL Documentation
- System Administration (RHEL/Ubuntu guides)
- High Performance Browser Networking (Ilya Grigorik)
