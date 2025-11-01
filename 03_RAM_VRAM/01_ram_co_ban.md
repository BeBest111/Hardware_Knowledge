# RAM - Random Access Memory (Bộ Nhớ Truy Cập Ngẫu Nhiên)

## 1. RAM là gì?

RAM là bộ nhớ tạm thời (volatile) của máy tính, lưu trữ dữ liệu và chương trình đang chạy. Khi tắt máy, dữ liệu trong RAM sẽ mất.

## 2. Kiến trúc bộ nhớ

### 2.1. Phân cấp bộ nhớ

```
Tốc độ & Giá thành (Cao -> Thấp)
┌─────────────────────────────────────┐
│   CPU Registers (ns)                │ ← Nhanh nhất, nhỏ nhất
├─────────────────────────────────────┤
│   L1 Cache (1-2ns)                  │ ← 32-64KB
├─────────────────────────────────────┤
│   L2 Cache (3-10ns)                 │ ← 256KB-1MB
├─────────────────────────────────────┤
│   L3 Cache (10-20ns)                │ ← 8-32MB
├─────────────────────────────────────┤
│   RAM (50-100ns)                    │ ← 8-128GB
├─────────────────────────────────────┤
│   SSD (0.1ms)                       │ ← 256GB-4TB
├─────────────────────────────────────┤
│   HDD (10ms)                        │ ← 1-10TB
└─────────────────────────────────────┘
```

### 2.2. Virtual Memory

```
┌────────────────────────────────────────┐
│     Process Address Space              │
│  (Virtual Memory - Bộ nhớ ảo)         │
│                                        │
│  ┌──────────────────────────────┐     │
│  │     Code (text)              │     │
│  ├──────────────────────────────┤     │
│  │     Data (initialized)       │     │
│  ├──────────────────────────────┤     │
│  │     BSS (uninitialized)      │     │
│  ├──────────────────────────────┤     │
│  │     Heap (dynamic)           │     │
│  │           ↓                  │     │
│  │           ...                │     │
│  │           ↑                  │     │
│  │     Stack (local vars)       │     │
│  └──────────────────────────────┘     │
│                                        │
│           Memory Management Unit       │
│                   ↓↓↓                  │
├────────────────────────────────────────┤
│        Physical RAM                    │
│  [Page 0][Page 1][Page 2]...[Page N]  │
└────────────────────────────────────────┘
              ↓↓↓
         Swap (Disk)
```

## 3. Các loại RAM

### 3.1. DDR (Double Data Rate)

```
Evolution:
DDR → DDR2 → DDR3 → DDR4 → DDR5

DDR3 (2007):
- Speed: 800-2133 MHz
- Voltage: 1.5V
- Transfer rate: 6.4-17 GB/s

DDR4 (2014):
- Speed: 2133-3200 MHz
- Voltage: 1.2V
- Transfer rate: 17-25.6 GB/s
- ✅ Hiện tại phổ biến nhất

DDR5 (2020):
- Speed: 4800-8400 MHz
- Voltage: 1.1V
- Transfer rate: 38.4-67.2 GB/s
- ✅ Mới nhất, giá cao
```

### 3.2. Các form factor

```
DIMM (Desktop):
┌─────────────────────────┐
│ ╔═══╗ ╔═══╗ ╔═══╗      │
│ ║   ║ ║   ║ ║   ║  ... │
│ ╚═══╝ ╚═══╝ ╚═══╝      │
└─────────────────────────┘
         288 pins (DDR4)

SO-DIMM (Laptop):
┌──────────────┐
│ ╔═╗ ╔═╗ ╔═╗ │
│ ║ ║ ║ ║ ║ ║ │
│ ╚═╝ ╚═╝ ╚═╝ │
└──────────────┘
    260 pins (DDR4)
```

## 4. Thông số quan trọng

### 4.1. Capacity (Dung lượng)
- **4GB**: Minimum cho OS hiện đại
- **8GB**: Office work, web browsing
- **16GB**: Gaming, programming, light AI
- **32GB**: Heavy multitasking, AI/ML
- **64GB+**: Professional workstation, large datasets

### 4.2. Speed (Tốc độ)
```
Format: DDR4-3200 hoặc PC4-25600

DDR4-3200:
- Memory clock: 1600 MHz
- I/O Bus clock: 3200 MHz (double data rate)
- Transfer rate: 25600 MB/s = 25.6 GB/s

Cao hơn = tốt hơn (nhưng phải CPU hỗ trợ)
```

### 4.3. Latency (CAS Latency - CL)
```
CL16, CL18, CL20, etc.

CL16: 16 clock cycles để truy cập dữ liệu
Thấp hơn = tốt hơn

Real latency = CL / Frequency
- DDR4-3200 CL16: 16/3200 = 10ns
- DDR4-3600 CL18: 18/3600 = 10ns
→ Same real latency!
```

### 4.4. Channels (Kênh)
```
Single Channel:
CPU ←──────→ RAM [8GB]
Bandwidth: 25.6 GB/s

Dual Channel:
        ┌──────→ RAM [8GB]
CPU ────┤
        └──────→ RAM [8GB]
Bandwidth: 51.2 GB/s (x2)

✅ Always use dual channel if possible!
```

## 5. RAM trong các ứng dụng

### 5.1. Hệ điều hành

```bash
# Linux: Xem RAM usage
free -h

# Output:
#               total   used   free   shared  buff/cache  available
# Mem:           15Gi   5.2Gi  3.1Gi    892Mi     7.5Gi      9.8Gi
# Swap:         2.0Gi      0B  2.0Gi

# Giải thích:
# - total: Tổng RAM
# - used: RAM đang dùng
# - free: RAM hoàn toàn trống
# - buff/cache: OS cache (có thể giải phóng)
# - available: RAM thực sự có thể dùng
```

```python
# Python: Xem RAM usage
import psutil

# Thông tin RAM
ram = psutil.virtual_memory()
print(f"Total: {ram.total / 1e9:.2f} GB")
print(f"Available: {ram.available / 1e9:.2f} GB")
print(f"Used: {ram.used / 1e9:.2f} GB")
print(f"Percentage: {ram.percent}%")

# RAM của process hiện tại
import os
process = psutil.Process(os.getpid())
print(f"Process RAM: {process.memory_info().rss / 1e9:.2f} GB")
```

### 5.2. Trí tuệ nhân tạo / Machine Learning

```python
# Ví dụ: Load dataset vào RAM

import numpy as np
import pandas as pd

# Dataset lớn
df = pd.read_csv('large_dataset.csv')  # Giả sử 5GB
print(f"Dataset size in RAM: {df.memory_usage(deep=True).sum() / 1e9:.2f} GB")

# Numpy array
X = np.random.randn(1000000, 1000)  # 1M samples, 1K features
print(f"Array size: {X.nbytes / 1e9:.2f} GB")
# Float64: 8 bytes × 1M × 1K = 8GB RAM!

# Giải pháp: Dùng float32
X = X.astype(np.float32)
print(f"Array size (float32): {X.nbytes / 1e9:.2f} GB")
# Float32: 4 bytes × 1M × 1K = 4GB RAM (tiết kiệm 50%)
```

**RAM cần cho AI/ML:**

```
Task                          | RAM needed
------------------------------|------------------
Small dataset (<1GB)          | 8GB
Medium dataset (1-10GB)       | 16GB
Large dataset (10-50GB)       | 32-64GB
Very large (50-100GB)         | 128GB+
Distributed training          | Server-grade
```

### 5.3. Lập trình Web

```javascript
// Node.js: Memory usage
console.log(process.memoryUsage());
// {
//   rss: 25165824,        // Resident Set Size: total RAM
//   heapTotal: 6537216,   // V8 heap allocated
//   heapUsed: 4043472,    // V8 heap used
//   external: 1234567,    // C++ objects
//   arrayBuffers: 123456  // ArrayBuffers
// }

// Monitor memory leaks
const v8 = require('v8');
const heapStats = v8.getHeapStatistics();
console.log(`Heap limit: ${heapStats.heap_size_limit / 1e6} MB`);
```

**RAM cho web development:**
- **Frontend only**: 8GB đủ
- **Full-stack dev**: 16GB recommended
- **Microservices + Docker**: 16-32GB
- **Heavy DB + multiple containers**: 32GB+

### 5.4. Cơ sở dữ liệu

```sql
-- PostgreSQL: Xem RAM usage
SHOW shared_buffers;  -- RAM cho cache
SHOW effective_cache_size;  -- OS + DB cache

-- MySQL: Memory usage
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
```

**Principle: Database loves RAM**
- Càng nhiều data trong RAM = càng nhanh
- Index nên fit trong RAM
- Working set (frequently accessed data) trong RAM

```
Database size | RAM recommended
--------------|------------------
< 10GB        | 8GB
10-50GB       | 16GB
50-100GB      | 32GB
100-500GB     | 64-128GB
> 500GB       | 128GB+ và partitioning
```

## 6. Memory Management

### 6.1. Memory Leaks

```python
# BAD: Memory leak
class BadClass:
    cache = []  # Class variable
    
    def add_data(self, data):
        self.cache.append(data)  # Mãi không xóa!

# GOOD: Proper cleanup
class GoodClass:
    def __init__(self):
        self.cache = []
    
    def add_data(self, data):
        self.cache.append(data)
    
    def clear_cache(self):
        self.cache.clear()

# BETTER: Use generator
def process_large_file(filename):
    with open(filename) as f:
        for line in f:  # Không load hết vào RAM
            yield process(line)
```

### 6.2. Memory Profiling

```python
# memory_profiler
from memory_profiler import profile

@profile
def my_function():
    a = [1] * (10 ** 6)  # 1 triệu phần tử
    b = [2] * (2 * 10 ** 7)  # 20 triệu phần tử
    del b
    return a

# Run: python -m memory_profiler script.py
# Output:
# Line    Mem usage    Increment   Line Contents
# ================================================
#   3     20.0 MiB     20.0 MiB   @profile
#   4     20.0 MiB      0.0 MiB   def my_function():
#   5     27.6 MiB      7.6 MiB       a = [1] * (10 ** 6)
#   6    180.2 MiB    152.6 MiB       b = [2] * (2 * 10 ** 7)
#   7     27.6 MiB   -152.6 MiB       del b
#   8     27.6 MiB      0.0 MiB       return a
```

### 6.3. Out of Memory (OOM) - Xử lý

```python
# 1. Batch processing
def process_large_dataset(data, batch_size=1000):
    for i in range(0, len(data), batch_size):
        batch = data[i:i+batch_size]
        process(batch)
        # Memory freed after each batch

# 2. Streaming
import pandas as pd

# BAD: Load all
df = pd.read_csv('huge.csv')  # OOM!

# GOOD: Chunk processing
for chunk in pd.read_csv('huge.csv', chunksize=10000):
    process(chunk)

# 3. Memory-mapped files
import numpy as np

# BAD
data = np.load('huge_array.npy')  # Load all to RAM

# GOOD
data = np.load('huge_array.npy', mmap_mode='r')  # OS manages
```

## 7. Swap Space

### 7.1. Swap là gì?

```
Khi RAM đầy:
├── OS di chuyển ít dùng data → Disk (Swap)
├── Giải phóng RAM cho process quan trọng
└── Khi cần, swap data trở lại RAM

Swap = Slow (1000x chậm hơn RAM)
```

### 7.2. Quản lý Swap (Linux)

```bash
# Xem swap
swapon --show

# Tạo swap file (8GB)
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Permanent (add to /etc/fstab)
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Điều chỉnh swappiness (0-100)
# 0 = tránh swap
# 100 = swap aggressive
sudo sysctl vm.swappiness=10
```

## 8. Lựa chọn RAM

### 8.1. Cho học tập AI/ML

**Budget build (~$50):**
- 2x8GB DDR4-3200 CL16
- Total: 16GB dual channel
- Đủ cho học và project nhỏ

**Recommended (~$100):**
- 2x16GB DDR4-3200 CL16
- Total: 32GB dual channel
- Thoải mái cho large datasets

**Professional (~$200+):**
- 2x32GB DDR4-3200 CL16
- Total: 64GB dual channel
- Large models, multiple experiments

### 8.2. Cho Web Development

**Minimum:**
- 8GB (single channel OK)
- Đủ cho frontend dev

**Recommended:**
- 16GB (dual channel)
- Comfortable multitasking

**Heavy (Docker/Kubernetes):**
- 32GB+
- Multiple containers, DBs

### 8.3. Compatibility Check

```
Checklist:
✅ DDR generation (DDR4, DDR5) match motherboard
✅ Speed supported by CPU/Motherboard
✅ Capacity per slot (check max)
✅ Number of slots available
✅ ECC vs non-ECC (servers need ECC)
```

## 9. Monitoring Tools

### 9.1. Command line

```bash
# Linux
free -h
top
htop
vmstat 1

# macOS
vm_stat
top

# Windows
wmic memorychip get capacity
```

### 9.2. Python monitoring

```python
import psutil
import time

def monitor_ram():
    while True:
        ram = psutil.virtual_memory()
        print(f"RAM: {ram.percent}% | "
              f"Available: {ram.available/1e9:.2f}GB")
        time.sleep(1)

# Run in background
monitor_ram()
```

## 10. Best Practices

✅ **Nên:**
- Dùng dual channel (2 sticks) cho bandwidth tốt hơn
- Mua RAM cùng brand/model/speed khi upgrade
- Enable XMP/DOCP trong BIOS
- Monitor RAM usage thường xuyên
- Optimize code trước khi mua thêm RAM

❌ **Không nên:**
- Mix DDR4 và DDR5
- Overclock RAM nếu không hiểu
- Ignore memory leaks
- Mua RAM quá nhu cầu (waste money)
- Chạy production server không có swap

## 11. Troubleshooting

### 11.1. RAM không nhận đủ

```bash
# Check trong BIOS/UEFI
# Check slots đã gắn đúng chưa
# Reseat RAM (tháo ra gắn lại)

# Linux: Xem hardware
sudo dmidecode --type memory
```

### 11.2. Memory errors

```bash
# Test RAM với memtest86+
# Boot vào memtest
# Chạy test qua đêm
# Nếu có errors → Bad RAM stick
```

## Tài liệu tham khảo
- Computer Systems: A Programmer's Perspective (Bryant & O'Hallaron)
- Linux Memory Management Documentation
- What Every Programmer Should Know About Memory (Ulrich Drepper)
