# Hosting - Web Hosting và Cloud Services

## 1. Hosting là gì?

Hosting là dịch vụ cho thuê không gian trên server để lưu trữ website, application, hoặc dữ liệu, cho phép người dùng truy cập qua Internet.

## 2. Các loại Hosting

### 2.1. Shared Hosting

```
┌─────────────────────────────────────┐
│         Physical Server             │
│                                     │
│  [Site A] [Site B] [Site C] [You]  │
│                                     │
│  Shared: CPU, RAM, Bandwidth       │
└─────────────────────────────────────┘

Characteristics:
├── Giá: $3-10/month
├── Resources: Shared với others
├── Performance: Thấp-Trung bình
├── Control: Limited
└── Phù hợp: Blog, small website

✅ Rẻ nhất
✅ Dễ sử dụng (cPanel/Plesk)
❌ Performance không ổn định
❌ Bị ảnh hưởng bởi sites khác
```

### 2.2. VPS (Virtual Private Server)

```
┌─────────────────────────────────────┐
│         Physical Server             │
├─────────────────────────────────────┤
│  VPS 1     │  VPS 2    │  VPS 3    │
│  2GB RAM   │  4GB RAM  │  8GB RAM  │
│  2 cores   │  4 cores  │  4 cores  │
│            │           │           │
│  Isolated resources (guaranteed)    │
└─────────────────────────────────────┘

Characteristics:
├── Giá: $10-50/month
├── Resources: Dedicated slice
├── Performance: Tốt, ổn định
├── Control: Full root access
└── Phù hợp: Medium traffic, apps

✅ Guaranteed resources
✅ Root access
✅ Cài đặt tùy ý
❌ Cần kiến thức server admin
```

### 2.3. Cloud Hosting

```
       ┌─────────────┐
       │   Website   │
       └──────┬──────┘
              │
    ┌─────────▼─────────┐
    │  Load Balancer    │
    └┬────────┬─────────┬┘
     │        │         │
  ┌──▼──┐  ┌─▼───┐  ┌──▼──┐
  │VM 1 │  │VM 2 │  │VM 3 │
  └─────┘  └─────┘  └─────┘
  
Auto-scale based on traffic

Characteristics:
├── Giá: Pay-as-you-go
├── Resources: Scalable
├── Performance: Excellent
├── Control: Via API/Dashboard
└── Phù hợp: Growing apps, APIs

✅ Auto-scaling
✅ High availability
✅ Global deployment
❌ Complex pricing
❌ Vendor lock-in risk
```

### 2.4. Dedicated Server

```
┌─────────────────────────────────────┐
│    Entire Physical Server           │
│         For You Only                │
│                                     │
│  Full hardware control              │
│  No sharing                         │
└─────────────────────────────────────┘

Characteristics:
├── Giá: $100-500+/month
├── Resources: All yours
├── Performance: Maximum
├── Control: Complete
└── Phù hợp: High traffic, enterprise

✅ Maximum performance
✅ Full control
✅ Security & isolation
❌ Most expensive
❌ Requires expertise
```

## 3. Cloud Providers Chi Tiết

### 3.1. AWS (Amazon Web Services)

```
Popular Services:
├── EC2 (Compute)
│   ├── Virtual servers
│   ├── Various instance types
│   └── On-demand, Reserved, Spot pricing
│
├── S3 (Storage)
│   ├── Object storage
│   ├── 99.999999999% durability
│   └── $0.023/GB/month
│
├── RDS (Database)
│   ├── Managed PostgreSQL, MySQL, etc.
│   ├── Automated backups
│   └── Multi-AZ deployment
│
├── Lambda (Serverless)
│   ├── Run code without servers
│   ├── Pay per request
│   └── Auto-scaling
│
└── CloudFront (CDN)
    └── Content delivery network
```

**Example: Deploy Node.js app on EC2**

```bash
# 1. Launch EC2 instance (Amazon Linux 2)
# Via AWS Console or CLI
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --key-name my-key-pair

# 2. Connect via SSH
ssh -i my-key-pair.pem ec2-user@your-instance-ip

# 3. Install Node.js
curl -sL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

# 4. Deploy app
git clone https://github.com/yourrepo/app.git
cd app
npm install
npm start

# 5. Configure security group (firewall)
# Allow port 80, 443, 22
```

### 3.2. Google Cloud Platform (GCP)

```
Popular Services:
├── Compute Engine (VMs)
├── Cloud Storage
├── Cloud SQL (Managed DB)
├── Cloud Functions (Serverless)
├── Cloud Run (Container hosting)
└── Firebase (Mobile/Web backend)
```

**Example: Deploy to Cloud Run**

```bash
# 1. Create Dockerfile
# Dockerfile
FROM node:18-slim
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
CMD ["node", "server.js"]

# 2. Build and push
gcloud builds submit --tag gcr.io/PROJECT_ID/myapp

# 3. Deploy
gcloud run deploy myapp \
  --image gcr.io/PROJECT_ID/myapp \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated

# Auto-scales to 0 when no traffic!
```

### 3.3. Azure (Microsoft)

```
Popular Services:
├── Virtual Machines
├── Azure App Service (PaaS)
├── Azure SQL Database
├── Azure Functions
├── Azure Blob Storage
└── Azure DevOps
```

### 3.4. DigitalOcean

```
Simplified Cloud:
├── Droplets (VMs)
│   ├── Starting $4/month
│   └── Easy to use
│
├── Managed Databases
│   ├── PostgreSQL, MySQL, Redis
│   └── Automated backups
│
├── Spaces (Object Storage)
│   └── S3-compatible
│
└── App Platform
    └── PaaS for apps

✅ Beginner-friendly
✅ Predictable pricing
✅ Great documentation
✅ Good for learning
```

**Example: Deploy on DigitalOcean Droplet**

```bash
# 1. Create Droplet (Ubuntu 22.04)
# $6/month: 1GB RAM, 1 vCPU, 25GB SSD

# 2. SSH to droplet
ssh root@your-droplet-ip

# 3. Setup
apt update && apt upgrade -y
apt install -y nginx nodejs npm

# 4. Configure Nginx
cat > /etc/nginx/sites-available/myapp <<EOF
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host \$host;
        proxy_cache_bypass \$http_upgrade;
    }
}
EOF

ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx

# 5. Run app with PM2
npm install -g pm2
pm2 start app.js
pm2 startup
pm2 save
```

## 4. Platform as a Service (PaaS)

### 4.1. Heroku

```
Easy Deployment:
1. Install Heroku CLI
2. heroku create myapp
3. git push heroku main
4. Done!

Features:
├── Auto deployment from Git
├── Add-ons (DB, Redis, etc.)
├── Automatic SSL
└── Simple scaling

Pricing:
├── Free tier (dyno sleeps after 30min)
├── Hobby: $7/month
└── Production: $25+/month

✅ Easiest to use
✅ Great for prototypes
❌ Expensive at scale
❌ Cold start on free tier
```

**Example: Deploy Flask app**

```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello from Heroku!'

if __name__ == '__main__':
    port = int(os.environ.get('PORT', 5000))
    app.run(host='0.0.0.0', port=port)
```

```
# Procfile
web: gunicorn app:app

# requirements.txt
flask
gunicorn
```

```bash
# Deploy
heroku create
git push heroku main
heroku open

# Scale
heroku ps:scale web=2  # 2 dynos

# View logs
heroku logs --tail
```

### 4.2. Vercel (Frontend)

```
Optimized for:
├── Next.js (best support)
├── React, Vue, Svelte
├── Static sites
└── Serverless functions

Features:
├── Auto deploy from Git
├── Global CDN
├── Instant rollback
├── Preview deployments
└── Analytics

Pricing:
├── Hobby: Free
└── Pro: $20/month

✅ Extremely fast
✅ Great DX
✅ Built-in CI/CD
❌ Only for frontend/JAMstack
```

```bash
# Deploy Next.js app
npm install -g vercel
vercel  # That's it!

# Or connect GitHub repo
# Auto-deploy on every push
```

### 4.3. Netlify

```
Similar to Vercel:
├── Static site hosting
├── Serverless functions
├── Forms & Identity
└── Split testing

✅ Free SSL
✅ Continuous deployment
✅ Form handling
```

### 4.4. Railway

```
Modern PaaS:
├── Deploy from GitHub
├── Databases included
├── Environment variables
├── Automatic HTTPS
└── Simple pricing

Starting $5/month
✅ Simple like Heroku
✅ Better pricing
✅ Modern stack
```

## 5. Serverless Computing

### 5.1. Concept

```
Traditional:
Server always running → Pay 24/7

Serverless:
Code runs only when triggered → Pay per execution

┌──────────┐
│  Event   │ (HTTP request, file upload, etc.)
└────┬─────┘
     │
     ▼
┌────────────┐
│  Function  │ (Auto-scaled)
│  Executes  │
└────┬───────┘
     │
     ▼
┌────────────┐
│  Response  │
└────────────┘

Benefits:
✅ No server management
✅ Auto-scaling
✅ Pay only for use
✅ High availability

Use cases:
├── API endpoints
├── Background jobs
├── Image processing
├── Webhooks
└── Scheduled tasks
```

### 5.2. AWS Lambda Example

```python
# lambda_function.py
import json

def lambda_handler(event, context):
    # Event: HTTP request data
    name = event.get('name', 'World')
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'message': f'Hello {name}!'
        })
    }

# Deploy via AWS Console or SAM CLI
# Trigger: API Gateway
# URL: https://xxx.execute-api.region.amazonaws.com/hello
```

```bash
# Test locally with SAM
sam init
sam build
sam local start-api

# Deploy
sam deploy --guided
```

### 5.3. Google Cloud Functions

```javascript
// index.js
exports.helloWorld = (req, res) => {
    const name = req.query.name || 'World';
    res.send(`Hello ${name}!`);
};
```

```bash
# Deploy
gcloud functions deploy helloWorld \
  --runtime nodejs18 \
  --trigger-http \
  --allow-unauthenticated

# Get URL
gcloud functions describe helloWorld --format='value(httpsTrigger.url)'
```

## 6. Database Hosting

### 6.1. Managed Database Services

```
AWS RDS:
├── PostgreSQL, MySQL, MariaDB
├── Automated backups
├── Multi-AZ replication
├── Read replicas
└── Point-in-time recovery

Google Cloud SQL:
├── Similar to RDS
├── Automatic storage increase
└── Integration with GCP

Azure Database:
├── Fully managed
└── Built-in HA

DigitalOcean Managed DB:
├── Simple setup
├── Good for startups
└── $15/month starting
```

### 6.2. Database-as-a-Service (DBaaS)

```
Specialized providers:

MongoDB Atlas:
├── Managed MongoDB
├── Free tier: 512MB
├── Global clusters
└── $9/month paid tier

Supabase:
├── PostgreSQL + Auth + Storage
├── Open source Firebase alternative
├── Free tier
└── Realtime subscriptions

PlanetScale:
├── MySQL-compatible (Vitess)
├── Branching (like Git)
├── Free tier
└── Serverless scaling

Neon:
├── Serverless PostgreSQL
├── Branching
├── Auto-scaling
└── Free tier
```

### 6.3. Example: MongoDB Atlas

```javascript
// Connect to MongoDB Atlas
const { MongoClient } = require('mongodb');

const uri = "mongodb+srv://user:pass@cluster.mongodb.net/mydb?retryWrites=true&w=majority";
const client = new MongoClient(uri);

async function run() {
    try {
        await client.connect();
        const database = client.db('mydb');
        const collection = database.collection('users');
        
        // Insert
        await collection.insertOne({ name: 'Alice', age: 30 });
        
        // Find
        const user = await collection.findOne({ name: 'Alice' });
        console.log(user);
    } finally {
        await client.close();
    }
}

run();
```

## 7. CDN (Content Delivery Network)

### 7.1. How CDN Works

```
Without CDN:
User (Vietnam) → Server (US) = High latency

With CDN:
User (Vietnam) → CDN Edge (Singapore) → Server (US)
                 ↑ Cached content

Benefits:
✅ Faster loading
✅ Reduced server load
✅ DDoS protection
✅ Global reach
```

### 7.2. Popular CDNs

```
Cloudflare:
├── Free tier (unlimited bandwidth!)
├── DNS + CDN + Security
├── DDoS protection
└── Workers (edge computing)

AWS CloudFront:
├── Integrated with AWS
├── Low latency
└── Pay per use

Fastly:
├── Real-time purge
├── Edge computing
└── Instant configuration updates

BunnyCDN:
├── Cheap ($0.01/GB)
└── Simple pricing
```

### 7.3. Setup Cloudflare

```
1. Sign up at cloudflare.com
2. Add your domain
3. Update nameservers at domain registrar
4. Configure settings:
   ├── SSL: Full (strict)
   ├── Auto Minify: CSS, JS, HTML
   ├── Brotli compression
   └── Caching rules

5. All traffic now goes through Cloudflare
```

## 8. Domain & DNS

### 8.1. Domain Registration

```
Popular Registrars:
├── Namecheap ($8-12/year)
├── Google Domains ($12/year)
├── Cloudflare ($8.57/year)
├── GoDaddy
└── Porkbun

Tips:
✅ Use privacy protection
✅ Enable 2FA
✅ Auto-renewal
```

### 8.2. DNS Records

```
A Record:
example.com → 192.0.2.1 (IPv4)

AAAA Record:
example.com → 2001:db8::1 (IPv6)

CNAME Record:
www.example.com → example.com

MX Record:
Mail server for example.com

TXT Record:
Verification, SPF, DKIM
```

```bash
# Example DNS configuration
Type    Name    Value                   TTL
A       @       192.0.2.1              Auto
A       www     192.0.2.1              Auto
CNAME   api     api.example.com        Auto
MX      @       mail.example.com       Auto
TXT     @       "v=spf1 include:..."   Auto
```

## 9. Cost Optimization

### 9.1. Pricing Comparison (Small App)

```
Shared Hosting:
├── $5/month fixed
└── Total: $60/year

VPS (DigitalOcean):
├── $6/month
└── Total: $72/year

Cloud (AWS t2.micro):
├── $8-10/month
└── Total: $96-120/year

PaaS (Heroku Hobby):
├── $7/dyno + $9/PostgreSQL
└── Total: $192/year

Serverless (AWS Lambda):
├── 1M requests/month
├── ~$0.20/month
└── Total: $2.4/year (if low traffic!)
```

### 9.2. Cost-Saving Tips

```
✅ Do:
├── Use reserved instances (AWS/GCP)
├── Turn off dev/test environments when not used
├── Use spot instances for batch jobs
├── Enable auto-scaling
├── Monitor and optimize
├── Use free tiers
└── Set billing alerts

❌ Don't:
├── Leave unused resources running
├── Over-provision
├── Ignore data transfer costs
├── Use default configurations
```

## 10. Choosing the Right Hosting

### 10.1. Decision Tree

```
Start Here:
│
├─ Learning / Personal Project?
│  └─ Yes → Free tier (AWS/GCP/Azure) or DigitalOcean ($6)
│
├─ Static site only?
│  └─ Yes → Netlify/Vercel (free) or GitHub Pages
│
├─ Simple web app?
│  └─ Yes → Heroku/Railway ($5-10) or VPS ($6+)
│
├─ Need scaling?
│  └─ Yes → Cloud (AWS/GCP) or Kubernetes
│
├─ API only?
│  └─ Yes → Serverless (Lambda/Cloud Functions)
│
└─ High traffic / Enterprise?
   └─ Yes → Dedicated servers or multi-cloud
```

### 10.2. Recommendations by Use Case

```
Blog / Portfolio:
→ Netlify, GitHub Pages, Vercel (FREE)

E-commerce:
→ Shopify, WooCommerce on VPS ($20-50)

SaaS Application:
→ Cloud (AWS/GCP) with auto-scaling ($50-500+)

Mobile App Backend:
→ Firebase (free-$25) or AWS ($20-100)

AI/ML Application:
→ GPU cloud (AWS p3, GCP with GPUs) ($300-1000+)

Learning & Experiments:
→ DigitalOcean, Railway, Free tiers
```

## Best Practices

✅ **Do:**
- Start small, scale as needed
- Use managed services when possible
- Automate deployments (CI/CD)
- Monitor costs regularly
- Have backups
- Use version control

❌ **Don't:**
- Premature optimization
- Ignore security
- Hardcode credentials
- Skip testing
- Ignore monitoring

## Tài liệu tham khảo
- AWS Well-Architected Framework
- Google Cloud Best Practices
- DigitalOcean Community Tutorials
- Heroku Dev Center
