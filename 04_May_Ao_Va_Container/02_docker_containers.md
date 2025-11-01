# Docker & Containers - Công nghệ Container hóa

## 1. Container là gì?

Container là một đơn vị phần mềm tiêu chuẩn đóng gói code và tất cả dependencies, cho phép ứng dụng chạy nhanh chóng và đáng tin cậy trên nhiều môi trường khác nhau.

## 2. Docker Architecture

### 2.1. Kiến trúc tổng quan

```
┌─────────────────────────────────────────┐
│           Docker Client                  │
│         (docker command)                │
└──────────────┬──────────────────────────┘
               │ REST API
┌──────────────▼──────────────────────────┐
│         Docker Daemon (dockerd)         │
│  ┌────────────────────────────────────┐ │
│  │    Container Management            │ │
│  ├────────────────────────────────────┤ │
│  │    Image Management                │ │
│  ├────────────────────────────────────┤ │
│  │    Network Management              │ │
│  ├────────────────────────────────────┤ │
│  │    Volume Management               │ │
│  └────────────────────────────────────┘ │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│         Docker Registry                  │
│      (Docker Hub, private registry)     │
└─────────────────────────────────────────┘
```

### 2.2. Images vs Containers

```
Docker Image (Immutable):
┌─────────────────────────────┐
│  Layer 5: App code          │
├─────────────────────────────┤
│  Layer 4: Dependencies      │
├─────────────────────────────┤
│  Layer 3: Runtime          │
├─────────────────────────────┤
│  Layer 2: Binaries          │
├─────────────────────────────┤
│  Layer 1: Base OS           │
└─────────────────────────────┘
        ↓ docker run
┌─────────────────────────────┐
│  Container (Running)        │
│  - Writable layer on top    │
│  - Isolated process         │
│  - Own filesystem           │
│  - Own network              │
└─────────────────────────────┘
```

## 3. Cài đặt Docker

### 3.1. Linux (Ubuntu/Debian)

```bash
# Gỡ version cũ nếu có
sudo apt remove docker docker-engine docker.io containerd runc

# Cài đặt dependencies
sudo apt update
sudo apt install ca-certificates curl gnupg lsb-release

# Add Docker GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Cài Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Verify
sudo docker run hello-world

# Chạy docker không cần sudo
sudo usermod -aG docker $USER
newgrp docker

# Test
docker run hello-world
```

### 3.2. Windows/macOS

```
Docker Desktop:
1. Download từ docker.com
2. Install và restart
3. Enable WSL 2 (Windows)
4. Start Docker Desktop
5. Verify: docker --version
```

## 4. Docker Commands - Cơ bản

### 4.1. Working with Images

```bash
# Pull image từ Docker Hub
docker pull ubuntu:22.04
docker pull nginx:latest
docker pull python:3.11

# List images
docker images

# Remove image
docker rmi ubuntu:22.04

# Build image từ Dockerfile
docker build -t myapp:1.0 .

# Tag image
docker tag myapp:1.0 myapp:latest

# Push to registry
docker push username/myapp:1.0

# Search images
docker search python
```

### 4.2. Working with Containers

```bash
# Run container
docker run ubuntu:22.04

# Run interactive
docker run -it ubuntu:22.04 bash

# Run in background (detached)
docker run -d nginx

# Run with name
docker run --name my-nginx -d nginx

# Run with port mapping
docker run -p 8080:80 -d nginx
# Host:8080 → Container:80

# Run with volume
docker run -v /host/path:/container/path ubuntu

# Run with environment variables
docker run -e MYSQL_ROOT_PASSWORD=secret -d mysql

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop container
docker stop container_id

# Start stopped container
docker start container_id

# Restart container
docker restart container_id

# Remove container
docker rm container_id

# Remove running container (force)
docker rm -f container_id

# Execute command in running container
docker exec -it container_id bash

# View container logs
docker logs container_id
docker logs -f container_id  # Follow logs

# View container stats
docker stats

# Inspect container
docker inspect container_id
```

## 5. Dockerfile - Tạo custom images

### 5.1. Basic Dockerfile

```dockerfile
# Base image
FROM ubuntu:22.04

# Maintainer info
LABEL maintainer="your-email@example.com"

# Set working directory
WORKDIR /app

# Copy files
COPY . /app

# Run commands
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    pip3 install -r requirements.txt

# Expose port
EXPOSE 8000

# Environment variables
ENV APP_ENV=production

# Default command
CMD ["python3", "app.py"]
```

### 5.2. Multi-stage Build (Optimize size)

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]

# Result: Smaller image (no build tools in final image)
```

### 5.3. Python Application Example

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Run as non-root user
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app
USER appuser

EXPOSE 5000

CMD ["python", "app.py"]
```

```bash
# Build
docker build -t python-app:1.0 .

# Run
docker run -p 5000:5000 python-app:1.0
```

## 6. Docker Compose - Multi-container Applications

### 6.1. docker-compose.yml Example

```yaml
version: '3.8'

services:
  # Web application
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - ./app:/app
    networks:
      - app-network

  # PostgreSQL database
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

  # Redis cache
  redis:
    image: redis:7-alpine
    networks:
      - app-network

  # Nginx reverse proxy
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - web
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

### 6.2. Docker Compose Commands

```bash
# Start all services
docker-compose up

# Start in background
docker-compose up -d

# Stop all services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# View logs
docker-compose logs
docker-compose logs -f web

# List services
docker-compose ps

# Execute command in service
docker-compose exec web bash

# Rebuild services
docker-compose build

# Scale service
docker-compose up -d --scale web=3
```

## 7. Docker Networks

### 7.1. Network Types

```
Bridge (default):
├── Containers on same bridge can communicate
├── Isolated from host network
└── Need port publishing for external access

Host:
├── Container shares host network
├── No isolation
└── Best performance

None:
├── No network
└── Maximum isolation

Custom bridge:
├── User-defined bridge
├── Automatic DNS resolution
└── Better isolation control
```

### 7.2. Network Commands

```bash
# List networks
docker network ls

# Create network
docker network create my-network

# Run container on specific network
docker run --network my-network nginx

# Connect running container to network
docker network connect my-network container_id

# Inspect network
docker network inspect my-network

# Remove network
docker network rm my-network
```

### 7.3. Container Communication

```bash
# Create network
docker network create app-net

# Run database
docker run -d \
  --name postgres-db \
  --network app-net \
  -e POSTGRES_PASSWORD=secret \
  postgres

# Run app (can connect using hostname "postgres-db")
docker run -d \
  --name my-app \
  --network app-net \
  -e DB_HOST=postgres-db \
  my-app-image

# Inside my-app, connect to: postgres-db:5432
```

## 8. Docker Volumes - Persistent Data

### 8.1. Volume Types

```
Named Volumes (Managed by Docker):
docker run -v mydata:/app/data nginx

Bind Mounts (Host path):
docker run -v /host/path:/container/path nginx

tmpfs Mounts (Memory):
docker run --tmpfs /app/temp nginx
```

### 8.2. Volume Commands

```bash
# Create volume
docker volume create mydata

# List volumes
docker volume ls

# Inspect volume
docker volume inspect mydata

# Remove volume
docker volume rm mydata

# Remove unused volumes
docker volume prune

# Backup volume
docker run --rm \
  -v mydata:/data \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/backup.tar.gz /data

# Restore volume
docker run --rm \
  -v mydata:/data \
  -v $(pwd):/backup \
  ubuntu tar xzf /backup/backup.tar.gz -C /
```

## 9. Use Cases cho Học tập

### 9.1. Development Environment

```yaml
# docker-compose.yml cho web development
version: '3.8'

services:
  # Node.js app với hot reload
  web:
    image: node:18
    working_dir: /app
    volumes:
      - ./:/app
      - /app/node_modules  # Don't overwrite node_modules
    ports:
      - "3000:3000"
    command: npm run dev
    environment:
      - NODE_ENV=development

  # Database
  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=dev
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres-data:
```

```bash
# Start dev environment
docker-compose up

# Code changes auto-reload!
# Database persists across restarts
```

### 9.2. Learning Multiple Technologies

```bash
# Try Redis
docker run -d -p 6379:6379 redis
redis-cli -h localhost

# Try MongoDB
docker run -d -p 27017:27017 mongo
mongosh mongodb://localhost:27017

# Try Elasticsearch
docker run -d -p 9200:9200 -e "discovery.type=single-node" elasticsearch:8.11.0

# Try RabbitMQ
docker run -d -p 5672:5672 -p 15672:15672 rabbitmq:3-management

# No installation needed, just docker run!
```

### 9.3. Microservices Architecture

```yaml
# Microservices với Docker Compose
version: '3.8'

services:
  # API Gateway
  gateway:
    build: ./gateway
    ports:
      - "8080:8080"
    depends_on:
      - user-service
      - product-service

  # User Service
  user-service:
    build: ./user-service
    environment:
      - DB_HOST=user-db
    depends_on:
      - user-db

  user-db:
    image: postgres:15
    environment:
      - POSTGRES_DB=users

  # Product Service
  product-service:
    build: ./product-service
    environment:
      - DB_HOST=product-db
    depends_on:
      - product-db

  product-db:
    image: postgres:15
    environment:
      - POSTGRES_DB=products

  # Message Queue
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"
```

## 10. Best Practices

### 10.1. Image Optimization

```dockerfile
# ❌ BAD
FROM ubuntu:22.04
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get install -y pip
COPY . /app
# Large image, many layers

# ✅ GOOD
FROM python:3.11-slim
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    build-essential && \
    rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . /app
# Smaller image, fewer layers
```

### 10.2. Security

```dockerfile
# Don't run as root
RUN adduser --disabled-password --gecos '' appuser
USER appuser

# Use specific versions
FROM python:3.11.6-slim  # Not just "latest"

# Scan images
docker scan myapp:1.0

# Keep images updated
docker pull python:3.11-slim
docker build --no-cache -t myapp:1.0 .
```

### 10.3. .dockerignore

```
# .dockerignore file
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.vscode
__pycache__
*.pyc
.pytest_cache
```

## 11. Troubleshooting

### 11.1. Common Issues

```bash
# Container exits immediately
docker logs container_id  # Check logs

# Port already in use
docker ps  # Find container using port
docker stop container_id

# Out of disk space
docker system prune  # Remove unused data
docker system df  # Check disk usage

# Container can't connect to other containers
docker network inspect bridge  # Check network
docker-compose logs  # Check service logs

# Permission denied
sudo chmod 666 /var/run/docker.sock
# Or add user to docker group
```

### 11.2. Cleanup

```bash
# Stop all containers
docker stop $(docker ps -aq)

# Remove all containers
docker rm $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Complete cleanup
docker system prune -a --volumes

# Remove specific types
docker container prune
docker image prune
docker volume prune
docker network prune
```

## 12. Docker vs Virtual Machines

| Feature | Docker | VM |
|---------|--------|-----|
| Startup time | Seconds | Minutes |
| Size | MBs | GBs |
| Performance | Near-native | Overhead |
| Isolation | Process | Complete |
| OS | Shares host kernel | Full OS |
| Use case | Microservices, Dev | Different OS, Complete isolation |

## 13. Next Steps: Kubernetes

```
Container Orchestration:
Docker Compose → Kubernetes

Docker Compose:
- Single host
- Simple applications
- Development

Kubernetes:
- Multi-host cluster
- Production applications
- Auto-scaling
- Self-healing
- Load balancing
```

## Tài liệu tham khảo
- Docker Documentation (docs.docker.com)
- Docker Hub (hub.docker.com)
- Play with Docker (labs.play-with-docker.com)
- Awesome Docker (github.com/veggiemonk/awesome-docker)
