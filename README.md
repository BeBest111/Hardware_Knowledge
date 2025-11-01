# README - Hướng Dẫn Sử Dụng Tài Liệu

## 📚 Giới thiệu

Bộ tài liệu này được tạo ra để hỗ trợ việc học tập các môn:
- **Trí tuệ nhân tạo (AI/Machine Learning)**
- **Lập trình Web**
- **Cơ sở dữ liệu phân tán**
- Và các lĩnh vực liên quan

## 📂 Cấu trúc thư mục

```
o_cung_may_tinh/
├── 01_CPU/
│   └── 01_khai_niem_co_ban.md          # CPU: Kiến thức cơ bản về bộ xử lý
│
├── 02_GPU/
│   ├── 01_khai_niem_gpu.md             # GPU: Tổng quan và ứng dụng trong AI
│   └── 02_cuda_programming.md          # CUDA: Lập trình song song trên GPU
│
├── 03_RAM_VRAM/
│   ├── 01_ram_co_ban.md                # RAM: Bộ nhớ hệ thống
│   └── 02_vram_chi_tiet.md             # VRAM: Bộ nhớ GPU và quản lý
│
├── 04_May_Ao_Va_Container/
│   ├── 01_may_ao_co_ban.md             # Virtual Machine: Virtualization
│   └── 02_docker_containers.md         # Docker: Container hóa ứng dụng
│
├── 05_Server_Hosting/
│   ├── 01_server_co_ban.md             # Server: Kiến trúc và quản lý
│   └── 02_hosting_cloud.md             # Hosting: Cloud services và deployment
│
├── 06_Database/
│   └── 01_distributed_database.md      # Database phân tán: CAP, sharding, replication
│
└── README.md                            # File này
```

## 🎯 Lộ trình học tập đề xuất

### 1️⃣ Cơ bản (Foundation)
Bắt đầu với các khái niệm phần cứng cơ bản:

```
Day 1-2: CPU → Hiểu về processor, cores, threads
Day 3-4: RAM → Memory management, virtual memory
Day 5-6: GPU (basics) → So sánh CPU/GPU, use cases
```

**Mục tiêu:** Hiểu được phần cứng máy tính hoạt động như thế nào

### 2️⃣ Trí tuệ nhân tạo (AI/ML Focus)
Nếu học AI/Machine Learning, tập trung vào:

```
Week 1:
├── 02_GPU/01_khai_niem_gpu.md        # Tại sao cần GPU cho AI
├── 03_RAM_VRAM/02_vram_chi_tiet.md   # Quản lý VRAM trong training
└── 02_GPU/02_cuda_programming.md     # CUDA nếu muốn đi sâu

Week 2:
├── 04_May_Ao_Va_Container/02_docker_containers.md  # Containerize ML apps
└── 05_Server_Hosting/02_hosting_cloud.md           # Deploy models
```

**Mục tiêu:** 
- Biết cách chọn GPU cho deep learning
- Optimize VRAM usage
- Deploy AI models lên cloud

### 3️⃣ Lập trình Web (Web Development Focus)
Nếu học web development:

```
Week 1:
├── 01_CPU/01_khai_niem_co_ban.md     # CPU cho backend processing
└── 03_RAM_VRAM/01_ram_co_ban.md      # Memory management

Week 2:
├── 04_May_Ao_Va_Container/02_docker_containers.md  # Containerize apps
├── 05_Server_Hosting/01_server_co_ban.md           # Web servers, app servers
└── 05_Server_Hosting/02_hosting_cloud.md           # Deployment strategies

Week 3:
└── 06_Database/01_distributed_database.md          # Scalable databases
```

**Mục tiêu:**
- Hiểu server architecture
- Deploy web applications
- Scale với database phân tán

### 4️⃣ Cơ sở dữ liệu phân tán (Database Focus)
Nếu học distributed systems:

```
Week 1 (Basics):
├── 01_CPU/01_khai_niem_co_ban.md     # Multi-core processing
└── 03_RAM_VRAM/01_ram_co_ban.md      # Memory in DB systems

Week 2 (Infrastructure):
├── 04_May_Ao_Va_Container/01_may_ao_co_ban.md  # VM for DB nodes
├── 04_May_Ao_Va_Container/02_docker_containers.md  # Containerized DBs
└── 05_Server_Hosting/01_server_co_ban.md       # Server architecture

Week 3 (Advanced):
└── 06_Database/01_distributed_database.md      # Deep dive
```

**Mục tiêu:**
- Hiểu CAP theorem
- Implement sharding/replication
- Design distributed systems

## 🛠️ Cách sử dụng hiệu quả

### Đọc tuần tự (Sequential)
```
1. Đọc toàn bộ file từ đầu đến cuối
2. Chạy các code examples
3. Làm bài tập (nếu có)
4. Ghi chú những phần quan trọng
```

### Đọc theo chủ đề (Topic-based)
```
1. Dùng Ctrl+F để search keywords
2. Đọc section liên quan
3. Xem cross-references
4. Thực hành hands-on
```

### Tham khảo nhanh (Quick Reference)
```
1. Xem mục lục đầu mỗi file
2. Jump đến section cần thiết
3. Copy-paste code snippets
4. Modify cho use case của bạn
```

## 📝 Ví dụ thực hành

### Ví dụ 1: Setup môi trường học AI
```bash
# 1. Đọc: 02_GPU/01_khai_niem_gpu.md
#    Hiểu về GPU và VRAM requirements

# 2. Check GPU
nvidia-smi

# 3. Setup Docker (từ 04_May_Ao_Va_Container/02_docker_containers.md)
docker pull pytorch/pytorch:latest

# 4. Run Jupyter trong Docker
docker run -it --gpus all -p 8888:8888 \
  pytorch/pytorch:latest jupyter notebook --allow-root

# 5. Test GPU trong Python
python -c "import torch; print(torch.cuda.is_available())"
```

### Ví dụ 2: Deploy web app lên cloud
```bash
# 1. Đọc: 04_May_Ao_Va_Container/02_docker_containers.md
#    Containerize app

# 2. Create Dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]

# 3. Build
docker build -t myapp .

# 4. Đọc: 05_Server_Hosting/02_hosting_cloud.md
#    Choose cloud provider (DigitalOcean)

# 5. Deploy
docker push myapp
# ... follow cloud provider docs
```

### Ví dụ 3: Setup database phân tán
```bash
# 1. Đọc: 06_Database/01_distributed_database.md
#    Understand Cassandra architecture

# 2. Docker Compose (từ 04_May_Ao_Va_Container/02_docker_containers.md)
version: '3'
services:
  cassandra1:
    image: cassandra:4
    environment:
      - CASSANDRA_CLUSTER_NAME=MyCluster
  cassandra2:
    image: cassandra:4
    environment:
      - CASSANDRA_SEEDS=cassandra1
  cassandra3:
    image: cassandra:4
    environment:
      - CASSANDRA_SEEDS=cassandra1

# 3. Start cluster
docker-compose up -d

# 4. Test
docker exec -it cassandra1 cqlsh
```

## 🔗 Liên kết giữa các chủ đề

```
AI/ML Project Flow:
├─► 02_GPU (Choose hardware)
├─► 03_RAM_VRAM (Optimize memory)
├─► 04_Docker (Containerize)
├─► 05_Hosting (Deploy to cloud)
└─► 06_Database (Store results)

Web App Flow:
├─► 01_CPU (Backend processing)
├─► 04_Docker (Development environment)
├─► 05_Server (Production setup)
└─► 06_Database (Data persistence)

Distributed System:
├─► 01_CPU (Multi-core processing)
├─► 03_RAM (Memory management)
├─► 04_VM (Node setup)
└─► 06_Database (Distributed storage)
```

## 💡 Tips học tập

### ✅ Nên làm:
1. **Hands-on practice**: Chạy mọi code example
2. **Take notes**: Ghi chú những điểm quan trọng
3. **Build projects**: Áp dụng ngay vào project
4. **Ask questions**: Google khi không hiểu
5. **Regular review**: Xem lại định kỳ

### ❌ Không nên:
1. Đọc lướt qua không thực hành
2. Bỏ qua code examples
3. Không test trên máy thực
4. Học quá nhiều cùng lúc
5. Không ghi chú

## 🎓 Kiến thức bổ sung

### Prerequisites (Kiến thức cần có)
```
Basic:
├── Linux command line
├── Git basics
├── Programming (Python/JavaScript)
└── Network basics

Intermediate:
├── SQL queries
├── HTTP/REST APIs
├── JSON/YAML
└── Environment variables
```

### Recommended Tools
```
Development:
├── VS Code / PyCharm
├── Docker Desktop
├── Git
└── Terminal (WSL on Windows)

Monitoring:
├── htop / nvidia-smi
├── Docker stats
└── Browser DevTools

Cloud:
├── AWS Free Tier
├── Google Colab
└── DigitalOcean ($100 credit)
```

## 📊 Progress Tracking

### Checklist học tập

#### Week 1: Foundations
- [ ] Đọc xong CPU basics
- [ ] Đọc xong RAM basics
- [ ] Hiểu được CPU vs GPU
- [ ] Test commands trên máy

#### Week 2: Specialization (chọn 1)
**AI/ML Track:**
- [ ] Đọc GPU for AI
- [ ] VRAM management
- [ ] Setup PyTorch/TensorFlow
- [ ] Train 1 model nhỏ

**Web Track:**
- [ ] Docker basics
- [ ] Deploy local web app
- [ ] Setup Nginx
- [ ] Test load balancing

**Database Track:**
- [ ] CAP theorem
- [ ] Setup MongoDB/Cassandra
- [ ] Test replication
- [ ] Implement sharding

#### Week 3: Integration
- [ ] Combine multiple technologies
- [ ] Deploy full project
- [ ] Monitor performance
- [ ] Document setup

## 🆘 Troubleshooting

### Vấn đề thường gặp

#### 1. GPU không nhận
```bash
# Check driver
nvidia-smi

# Reinstall (Ubuntu)
sudo apt install nvidia-driver-525
sudo reboot
```

#### 2. Docker không chạy
```bash
# Linux: Permission denied
sudo usermod -aG docker $USER
newgrp docker

# Windows: WSL 2 not enabled
wsl --install
```

#### 3. Out of memory
```python
# AI: Reduce batch size
batch_size = 16  # Thay vì 64

# Clear cache
torch.cuda.empty_cache()
```

#### 4. Database connection failed
```bash
# Check service running
systemctl status postgresql

# Check firewall
sudo ufw allow 5432

# Check config
nano /etc/postgresql/15/main/pg_hba.conf
```

## 📞 Tài nguyên bổ sung

### Online Courses (Free)
- **Fast.ai**: Practical Deep Learning
- **CS50**: Harvard's Intro to CS
- **MIT OpenCourseWare**: Distributed Systems
- **Docker Tutorial**: Official docs

### Communities
- **Stack Overflow**: Q&A
- **Reddit**: r/learnmachinelearning, r/webdev, r/docker
- **Discord**: Various tech communities
- **GitHub**: Open source projects

### Documentation
- PyTorch: pytorch.org/docs
- Docker: docs.docker.com
- AWS: aws.amazon.com/documentation
- PostgreSQL: postgresql.org/docs

## 🎯 Mục tiêu cuối khóa

Sau khi hoàn thành tài liệu này, bạn sẽ có thể:

### Technical Skills
✅ Hiểu và chọn hardware phù hợp cho projects
✅ Deploy applications lên cloud
✅ Setup và quản lý distributed databases
✅ Optimize performance (CPU, GPU, Memory)
✅ Containerize applications với Docker
✅ Monitor và troubleshoot systems

### Projects có thể làm
1. **AI Project**: Deploy ML model lên cloud với GPU
2. **Web App**: Full-stack app với Docker + Database
3. **Distributed System**: Multi-node database cluster
4. **DevOps**: CI/CD pipeline với containers

## 📅 Update Log

```
Version 1.0 (Nov 2024):
- Initial release
- 11 comprehensive documents
- Covers: CPU, GPU, RAM, VRAM, VM, Docker, Server, Hosting, Distributed DB
- Vietnamese language
- Code examples in Python, JavaScript, Bash, SQL
```

---

## 🙏 Đóng góp

Nếu phát hiện lỗi hoặc muốn bổ sung:
1. Tạo issue trên GitHub
2. Fork và pull request
3. Hoặc email trực tiếp

---

**Chúc bạn học tập hiệu quả! 🚀**

*"The best way to learn is by doing" - Practice every day!*
