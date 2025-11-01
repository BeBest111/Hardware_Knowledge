# CPU - Central Processing Unit (Bộ Xử Lý Trung Tâm)

## 1. CPU là gì?

CPU (Central Processing Unit) là bộ não của máy tính, thực hiện tất cả các phép tính và xử lý logic. CPU đọc các lệnh từ bộ nhớ, giải mã và thực thi chúng.

## 2. Kiến trúc CPU

### 2.1. Các thành phần chính:

```
┌─────────────────────────────────────┐
│             CPU                      │
│  ┌──────────────────────────────┐   │
│  │   Control Unit (CU)          │   │
│  │   - Điều khiển luồng dữ liệu │   │
│  │   - Giải mã lệnh             │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │   ALU (Arithmetic Logic Unit)│   │
│  │   - Phép toán số học         │   │
│  │   - Phép toán logic          │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │   Registers (Thanh ghi)      │   │
│  │   - Bộ nhớ siêu nhanh        │   │
│  │   - Lưu dữ liệu tạm thời     │   │
│  └──────────────────────────────┘   │
│                                      │
│  ┌──────────────────────────────┐   │
│  │   Cache Memory               │   │
│  │   - L1, L2, L3 Cache         │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
```

### 2.2. Cấu trúc Cache:
- **L1 Cache**: Nhỏ nhất (32-64KB), nhanh nhất, gần core nhất
- **L2 Cache**: Trung bình (256KB-512KB), tốc độ vừa phải
- **L3 Cache**: Lớn nhất (8-32MB), chậm hơn nhưng chia sẻ giữa các core

## 3. Các thông số quan trọng

### 3.1. Clock Speed (Tốc độ xung nhịp)
- Đo bằng GHz (Gigahertz)
- Ví dụ: CPU 3.5 GHz = 3.5 tỷ chu kỳ/giây
- Tốc độ cao hơn ≠ hiệu năng tốt hơn (phụ thuộc kiến trúc)

### 3.2. Number of Cores (Số lõi)
- **Single-core**: 1 lõi xử lý
- **Dual-core**: 2 lõi
- **Quad-core**: 4 lõi
- **Octa-core**: 8 lõi
- **16, 32, 64+ cores**: Server/Workstation

### 3.3. Threads (Luồng)
- **Hyper-Threading** (Intel) / **SMT** (AMD)
- 1 core có thể xử lý 2 threads đồng thời
- Ví dụ: 8 cores, 16 threads

### 3.4. TDP (Thermal Design Power)
- Công suất tiêu thụ và nhiệt tỏa ra
- Đo bằng Watts (W)
- Quan trọng cho việc làm mát

## 4. Các loại CPU phổ biến

### 4.1. Intel
```
Dòng sản phẩm (từ cao xuống thấp):
├── Intel Core i9 (High-end, gaming, workstation)
├── Intel Core i7 (Performance)
├── Intel Core i5 (Mainstream)
├── Intel Core i3 (Budget)
├── Intel Pentium (Entry-level)
└── Intel Celeron (Basic)

Server:
├── Intel Xeon (Server, workstation)
└── Intel Xeon Scalable (Data center)
```

### 4.2. AMD
```
Dòng sản phẩm:
├── AMD Ryzen 9 (High-end)
├── AMD Ryzen 7 (Performance)
├── AMD Ryzen 5 (Mainstream)
├── AMD Ryzen 3 (Budget)

Server:
├── AMD EPYC (Server, data center)
└── AMD Threadripper (Workstation, nhiều core)
```

## 5. Ứng dụng trong các lĩnh vực

### 5.1. Trí tuệ nhân tạo (AI)
- **Training**: CPU xử lý data preprocessing, I/O operations
- **Inference**: CPU có thể chạy model nhỏ
- **Bottleneck**: CPU thường chậm hơn GPU cho deep learning

```python
# Ví dụ: Training trên CPU vs GPU
import tensorflow as tf

# Chạy trên CPU
with tf.device('/CPU:0'):
    model = create_model()
    model.fit(x_train, y_train)  # Chậm hơn

# Chạy trên GPU
with tf.device('/GPU:0'):
    model = create_model()
    model.fit(x_train, y_train)  # Nhanh hơn nhiều
```

### 5.2. Lập trình Web
- **Backend processing**: Node.js, Python, PHP
- **Multiple requests**: Nhiều cores = xử lý nhiều request đồng thời
- **Load balancing**: Phân phối tải giữa các cores

### 5.3. Cơ sở dữ liệu phân tán
- **Query processing**: CPU xử lý các truy vấn
- **Transaction management**: ACID properties
- **Indexing**: Tạo và quản lý index
- **Nhiều cores**: Xử lý parallel queries

## 6. CPU vs GPU - So sánh

| Tiêu chí | CPU | GPU |
|----------|-----|-----|
| Số cores | Ít (4-64) | Nhiều (1000+) |
| Tốc độ mỗi core | Nhanh | Chậm hơn |
| Phù hợp | Xử lý tuần tự, logic phức tạp | Xử lý song song, tính toán đơn giản |
| AI/ML | Data prep, inference nhỏ | Training, inference lớn |
| Giá | Thấp đến trung bình | Cao |

## 7. Lựa chọn CPU cho các mục đích học tập

### 7.1. Học AI/Machine Learning
- **Tối thiểu**: Intel i5/AMD Ryzen 5 (6+ cores)
- **Khuyến nghị**: Intel i7/AMD Ryzen 7 (8+ cores)
- **Lý do**: Xử lý data, preprocessing, chạy code nhanh

### 7.2. Lập trình Web
- **Tối thiểu**: Intel i3/AMD Ryzen 3 (4 cores)
- **Khuyến nghị**: Intel i5/AMD Ryzen 5 (6 cores)
- **Lý do**: Chạy server local, container, database

### 7.3. Cơ sở dữ liệu phân tán
- **Tối thiểu**: Intel i5/AMD Ryzen 5 (6 cores)
- **Khuyến nghị**: Intel i7/AMD Ryzen 7 (8+ cores)
- **Lý do**: Chạy nhiều database instance, cluster

## 8. Kiểm tra thông tin CPU

### Linux:
```bash
# Xem thông tin CPU
lscpu

# Số cores
nproc

# Tốc độ CPU
cat /proc/cpuinfo | grep MHz
```

### Python:
```python
import psutil
import platform

# Thông tin CPU
print(f"Processor: {platform.processor()}")
print(f"Physical cores: {psutil.cpu_count(logical=False)}")
print(f"Logical cores: {psutil.cpu_count(logical=True)}")
print(f"CPU frequency: {psutil.cpu_freq().max} MHz")
```

## 9. Tối ưu sử dụng CPU

### 9.1. Multiprocessing (Python)
```python
from multiprocessing import Pool

def process_data(data):
    # Xử lý dữ liệu
    return result

# Sử dụng tất cả cores
with Pool() as pool:
    results = pool.map(process_data, data_list)
```

### 9.2. Threading
```python
import threading

def task():
    # Công việc cần làm
    pass

threads = []
for i in range(4):
    t = threading.Thread(target=task)
    threads.append(t)
    t.start()

for t in threads:
    t.join()
```

## 10. Lưu ý quan trọng

✅ **Nên:**
- Chọn CPU dựa trên workload thực tế
- Cân nhắc số cores vs clock speed
- Đầu tư vào cooling tốt cho hiệu năng ổn định
- Cập nhật BIOS và drivers thường xuyên

❌ **Không nên:**
- Chỉ nhìn vào clock speed để đánh giá
- Overclock nếu không có cooling tốt
- Bỏ qua TDP khi chọn nguồn và tản nhiệt
- Nghĩ CPU đắt luôn phù hợp cho mọi nhu cầu

## Tài liệu tham khảo
- Intel Developer Zone
- AMD Developer Central
- Computer Architecture: A Quantitative Approach (Hennessy & Patterson)
