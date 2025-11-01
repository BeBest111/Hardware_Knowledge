# GPU - Graphics Processing Unit (Bộ Xử Lý Đồ Họa)

## 1. GPU là gì?

GPU (Graphics Processing Unit) ban đầu được thiết kế để xử lý đồ họa, nhưng ngày nay đã trở thành công cụ mạnh mẽ cho tính toán song song, đặc biệt trong AI/ML.

## 2. Kiến trúc GPU

### 2.1. So sánh CPU vs GPU

```
CPU Architecture:                 GPU Architecture:
┌──────┐ ┌──────┐ ┌──────┐        ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐
│ Core │ │ Core │ │ Core │        │C││C││C││C││C││C││C││C│
│ [💪] │ │ [💪] │ │ [💪] │        │o││o││o││o││o││o││o││o│
└──────┘ └──────┘ └──────┘        │r││r││r││r││r││r││r││r│
                                  │e││e││e││e││e││e││e││e│
Ít cores, mỗi core mạnh           └─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘
                                  ... (hàng trăm/nghìn cores)
                                  Nhiều cores, mỗi core đơn giản
```

### 2.2. Thành phần GPU

```
┌────────────────────────────────────────┐
│              GPU                        │
│  ┌──────────────────────────────────┐  │
│  │  Streaming Multiprocessors (SMs) │  │
│  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐    │  │
│  │  │CUDA│ │CUDA│ │CUDA│ │CUDA│... │  │
│  │  │Core│ │Core│ │Core│ │Core│    │  │
│  │  └────┘ └────┘ └────┘ └────┘    │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │     Memory Controller            │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │     VRAM (Video RAM)             │  │
│  │     - GDDR6/GDDR6X               │  │
│  │     - HBM2/HBM3 (High-end)       │  │
│  └──────────────────────────────────┘  │
└────────────────────────────────────────┘
```

## 3. Các thông số quan trọng

### 3.1. CUDA Cores / Stream Processors
- **NVIDIA**: CUDA Cores
- **AMD**: Stream Processors
- **Càng nhiều = càng mạnh** (nhưng phụ thuộc kiến trúc)

### 3.2. VRAM (Video RAM)
- Bộ nhớ dành riêng cho GPU
- **4GB**: Entry-level, học tập cơ bản
- **8GB**: Mainstream, AI/ML nhỏ
- **12-16GB**: High-end, deep learning
- **24GB+**: Professional, large models

### 3.3. Memory Bandwidth
- Tốc độ truyền dữ liệu giữa GPU và VRAM
- Đo bằng GB/s
- Cao hơn = hiệu năng tốt hơn

### 3.4. Clock Speed
- Base Clock: Tốc độ cơ bản
- Boost Clock: Tốc độ tối đa khi cần
- Đo bằng MHz hoặc GHz

### 3.5. TDP (Thermal Design Power)
- Công suất tiêu thụ
- **75W**: Không cần nguồn phụ
- **150W**: Cần 1x 8-pin
- **300W+**: Cần nhiều nguồn phụ

## 4. Các dòng GPU phổ biến

### 4.1. NVIDIA (Dành cho AI/ML)

```
Consumer (Gaming + AI):
├── RTX 4090 (24GB) - Flagship, AI tốt nhất
├── RTX 4080 (16GB) - High-end
├── RTX 4070 Ti (12GB) - Performance
├── RTX 4060 Ti (8GB) - Mainstream
└── RTX 4060 (8GB) - Entry-level

Professional (AI/Deep Learning):
├── A100 (40/80GB) - Data center, training lớn
├── H100 (80GB) - Thế hệ mới nhất
├── A6000 (48GB) - Workstation
└── RTX 6000 Ada (48GB) - Professional

Budget (Học tập):
├── GTX 1660 Super (6GB) - Cũ nhưng tốt cho học
└── RTX 3050 (8GB) - Entry modern
```

### 4.2. AMD

```
Consumer:
├── RX 7900 XTX (24GB) - Flagship
├── RX 7900 XT (20GB) - High-end
├── RX 7800 XT (16GB) - Performance
└── RX 7600 (8GB) - Entry-level

Professional:
├── Radeon Pro W7900 (48GB)
└── Instinct MI300X (Data center)
```

## 5. GPU cho Trí tuệ nhân tạo

### 5.1. Tại sao GPU quan trọng cho AI?

```python
# Ví dụ: Nhân ma trận - Task cơ bản trong AI

# CPU: Tính tuần tự
def matrix_multiply_cpu(A, B):
    result = []
    for i in range(len(A)):
        row = []
        for j in range(len(B[0])):
            sum = 0
            for k in range(len(B)):
                sum += A[i][k] * B[k][j]
            row.append(sum)
        result.append(row)
    return result
# Thời gian: Chậm, tính từng phần tử

# GPU: Tính song song
import torch

A = torch.tensor([[1, 2], [3, 4]]).cuda()
B = torch.tensor([[5, 6], [7, 8]]).cuda()
result = torch.mm(A, B)  # Tất cả phép tính cùng lúc
# Thời gian: Nhanh gấp 10-100 lần
```

### 5.2. Frameworks hỗ trợ GPU

#### CUDA (NVIDIA)
```python
# PyTorch
import torch
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = MyModel().to(device)
data = data.to(device)

# TensorFlow
import tensorflow as tf
with tf.device('/GPU:0'):
    model.fit(x_train, y_train)

# JAX
import jax
x = jax.numpy.array([1, 2, 3])  # Tự động dùng GPU
```

#### ROCm (AMD)
```python
# PyTorch với ROCm
import torch
device = torch.device('cuda')  # ROCm emulate CUDA
model = MyModel().to(device)
```

### 5.3. So sánh hiệu năng

```
Task: Training ResNet-50 (1 epoch)

CPU (i9-13900K):     ~2 hours
GPU (RTX 3060):      ~15 minutes  (8x faster)
GPU (RTX 4090):      ~5 minutes   (24x faster)
GPU (A100):          ~3 minutes   (40x faster)
```

## 6. VRAM và vai trò trong AI

### 6.1. VRAM cần cho các model

```
Model Size vs VRAM:
├── Small models (ResNet, MobileNet): 4-6GB
├── Medium models (BERT, GPT-2): 8-12GB
├── Large models (GPT-3, LLAMA 7B): 16-24GB
├── Very large (LLAMA 13B): 32GB+
└── Huge models (LLAMA 70B): 80GB+ hoặc multi-GPU
```

### 6.2. Kiểm tra VRAM usage

```python
import torch

# Xem VRAM available
print(torch.cuda.get_device_properties(0).total_memory / 1e9, "GB")

# Xem VRAM đang dùng
print(torch.cuda.memory_allocated() / 1e9, "GB")

# Xem VRAM cached
print(torch.cuda.memory_reserved() / 1e9, "GB")

# Clear cache
torch.cuda.empty_cache()
```

### 6.3. Tối ưu VRAM

```python
# 1. Mixed Precision Training (FP16)
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()
for data, target in dataloader:
    with autocast():
        output = model(data)
        loss = criterion(output, target)
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
# Tiết kiệm ~50% VRAM

# 2. Gradient Checkpointing
from torch.utils.checkpoint import checkpoint

def forward_with_checkpoint(model, x):
    return checkpoint(model, x)
# Đổi speed lấy memory

# 3. Batch size nhỏ hơn
# Thay vì batch_size=64, dùng batch_size=32 hoặc 16
```

## 7. GPU cho Lập trình Web & Database

### 7.1. Có cần GPU không?
- **Web development**: ❌ Không cần (CPU đủ)
- **Database**: ❌ Thường không cần
- **Exceptions**: 
  - ✅ Web app có AI features (recommendation, chatbot)
  - ✅ Database với GPU acceleration (PostgreSQL + GPU)
  - ✅ Real-time video processing

### 7.2. GPU-accelerated databases

```sql
-- PostgreSQL với PG-Strom (GPU acceleration)
CREATE EXTENSION pg_strom;

-- Query tự động dùng GPU khi có thể
SELECT customer_id, SUM(amount)
FROM transactions
WHERE date > '2024-01-01'
GROUP BY customer_id;
```

## 8. Cloud GPU vs Local GPU

### 8.1. Cloud GPU Services

```
Provider          | GPU Type      | Price (approx)     | Use Case
-----------------|---------------|-------------------|------------------
Google Colab     | T4/A100       | Free/Paid         | Học tập, prototyping
Kaggle           | P100/T4       | Free              | Competitions
AWS EC2          | V100/A100     | $3-30/hour        | Production
Google Cloud     | T4/A100       | $2-20/hour        | Production
Azure            | K80/V100      | $2-25/hour        | Enterprise
Lambda Labs      | RTX 3090/A100 | $0.5-2/hour       | Training
```

### 8.2. Khi nào dùng Cloud?

✅ **Cloud GPU phù hợp:**
- Học tập, không cần GPU 24/7
- Training model thỉnh thoảng
- Thử nghiệm nhiều loại GPU
- Không đủ tiền mua GPU

✅ **Local GPU phù hợp:**
- Dùng thường xuyên (>4 giờ/ngày)
- Privacy quan trọng
- Latency thấp
- Sau ~6 tháng sẽ break-even

## 9. Lựa chọn GPU cho học tập

### 9.1. AI/Machine Learning

**Budget: ~$300-500**
- RTX 3060 (12GB) - Tốt nhất trong tầm giá
- RTX 4060 (8GB) - Mới hơn nhưng ít VRAM

**Budget: ~$700-1000**
- RTX 4070 (12GB) - Hiệu năng tốt
- RTX 3080 (10/12GB) - Cũ nhưng mạnh

**Budget: $1500+**
- RTX 4080 (16GB) - Very strong
- RTX 4090 (24GB) - Best consumer GPU

**Khuyến nghị sinh viên:**
- Dùng Google Colab Free + Kaggle
- Khi cần nhiều hơn: Colab Pro ($10/tháng)
- Nếu mua: RTX 3060 12GB (giá tốt, VRAM cao)

### 9.2. Web Development
- ❌ Không cần GPU riêng
- ✅ Dùng integrated GPU (Intel/AMD)

### 9.3. Database
- ❌ Thường không cần
- ✅ Nếu cần: GPU entry-level đủ

## 10. Cài đặt và kiểm tra GPU

### 10.1. Kiểm tra GPU

```bash
# NVIDIA GPU
nvidia-smi

# Thông tin chi tiết
nvidia-smi -L
nvidia-smi -q
```

### 10.2. Cài đặt CUDA & cuDNN

```bash
# Ubuntu/Debian
# 1. Cài NVIDIA Driver
sudo ubuntu-drivers autoinstall

# 2. Cài CUDA Toolkit
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.0-1_all.deb
sudo dpkg -i cuda-keyring_1.0-1_all.deb
sudo apt update
sudo apt install cuda

# 3. Cài cuDNN (cần NVIDIA account)
# Download từ nvidia.com/cudnn
sudo dpkg -i cudnn-local-repo-*.deb
```

### 10.3. Verify trong Python

```python
import torch
import tensorflow as tf

# PyTorch
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"CUDA version: {torch.version.cuda}")
print(f"GPU name: {torch.cuda.get_device_name(0)}")
print(f"GPU count: {torch.cuda.device_count()}")

# TensorFlow
print(f"TensorFlow version: {tf.__version__}")
print(f"GPUs available: {tf.config.list_physical_devices('GPU')}")
```

## 11. Best Practices

✅ **Nên:**
- Monitor VRAM usage để tránh OOM
- Dùng mixed precision training
- Clear cache khi chuyển model
- Benchmark trước khi mua GPU
- Cân nhắc Cloud GPU nếu không dùng nhiều

❌ **Không nên:**
- Chạy code không tối ưu và đổ lỗi GPU
- Quên `.to(device)` khi training
- Dùng batch size quá lớn
- Mining crypto với GPU học tập
- Overclock mà không hiểu rõ

## Tài liệu tham khảo
- NVIDIA CUDA Programming Guide
- PyTorch Documentation
- TensorFlow GPU Support
- ROCm Documentation (AMD)
