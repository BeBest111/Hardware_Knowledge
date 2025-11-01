# CUDA Programming - Lập trình song song trên GPU

## 1. CUDA là gì?

CUDA (Compute Unified Device Architecture) là nền tảng lập trình song song của NVIDIA, cho phép sử dụng GPU để tính toán đa năng (không chỉ đồ họa).

## 2. Mô hình lập trình CUDA

### 2.1. Host vs Device

```
┌─────────────────────────────────────────────────────┐
│                    System                            │
│                                                      │
│  ┌──────────────────┐        ┌──────────────────┐  │
│  │   HOST (CPU)     │◄──────►│  DEVICE (GPU)    │  │
│  │                  │  PCIe  │                  │  │
│  │  - CPU cores     │        │  - CUDA cores    │  │
│  │  - System RAM    │        │  - VRAM          │  │
│  │  - Sequential    │        │  - Parallel      │  │
│  └──────────────────┘        └──────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 2.2. Kiến trúc phân cấp

```
Grid (toàn bộ GPU)
├── Block 0
│   ├── Thread 0
│   ├── Thread 1
│   ├── Thread 2
│   └── ...
├── Block 1
│   ├── Thread 0
│   ├── Thread 1
│   └── ...
└── Block N
    └── ...

Ví dụ: 1024 threads = 4 blocks × 256 threads/block
```

## 3. Hello World CUDA

### 3.1. Basic CUDA C++ Program

```cuda
#include <stdio.h>
#include <cuda_runtime.h>

// Kernel: Chạy trên GPU
__global__ void hello_cuda() {
    printf("Hello from thread %d in block %d\n", 
           threadIdx.x, blockIdx.x);
}

// Host code: Chạy trên CPU
int main() {
    // Launch kernel với 2 blocks, mỗi block 4 threads
    hello_cuda<<<2, 4>>>();
    
    // Đợi GPU hoàn thành
    cudaDeviceSynchronize();
    
    return 0;
}
```

**Compile và chạy:**
```bash
nvcc hello.cu -o hello
./hello
```

### 3.2. Vector Addition - Ví dụ kinh điển

```cuda
#include <stdio.h>

// Kernel: Cộng 2 vector
__global__ void vectorAdd(float *a, float *b, float *c, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    
    if (idx < n) {
        c[idx] = a[idx] + b[idx];
    }
}

int main() {
    int n = 1000000;  // 1 triệu phần tử
    size_t bytes = n * sizeof(float);
    
    // Cấp phát bộ nhớ trên host
    float *h_a = (float*)malloc(bytes);
    float *h_b = (float*)malloc(bytes);
    float *h_c = (float*)malloc(bytes);
    
    // Khởi tạo dữ liệu
    for (int i = 0; i < n; i++) {
        h_a[i] = i;
        h_b[i] = i * 2;
    }
    
    // Cấp phát bộ nhớ trên device
    float *d_a, *d_b, *d_c;
    cudaMalloc(&d_a, bytes);
    cudaMalloc(&d_b, bytes);
    cudaMalloc(&d_c, bytes);
    
    // Copy dữ liệu từ host -> device
    cudaMemcpy(d_a, h_a, bytes, cudaMemcpyHostToDevice);
    cudaMemcpy(d_b, h_b, bytes, cudaMemcpyHostToDevice);
    
    // Launch kernel
    int blockSize = 256;
    int numBlocks = (n + blockSize - 1) / blockSize;
    vectorAdd<<<numBlocks, blockSize>>>(d_a, d_b, d_c, n);
    
    // Copy kết quả từ device -> host
    cudaMemcpy(h_c, d_c, bytes, cudaMemcpyDeviceToHost);
    
    // Verify
    for (int i = 0; i < 10; i++) {
        printf("c[%d] = %.2f\n", i, h_c[i]);
    }
    
    // Giải phóng bộ nhớ
    free(h_a); free(h_b); free(h_c);
    cudaFree(d_a); cudaFree(d_b); cudaFree(d_c);
    
    return 0;
}
```

## 4. Memory Management

### 4.1. Các loại memory

```
┌─────────────────────────────────────────────┐
│                GPU Memory                    │
├─────────────────────────────────────────────┤
│  Global Memory (VRAM)                       │
│  - Lớn nhất (GBs)                           │
│  - Chậm nhất                                │
│  - Accessible by all threads               │
├─────────────────────────────────────────────┤
│  Shared Memory                              │
│  - Nhanh hơn (KB per block)                │
│  - Shared trong block                       │
│  - User-managed cache                       │
├─────────────────────────────────────────────┤
│  Registers                                   │
│  - Nhanh nhất                               │
│  - Private per thread                       │
│  - Số lượng giới hạn                        │
├─────────────────────────────────────────────┤
│  Constant Memory                             │
│  - Read-only                                │
│  - Cached                                   │
│  - Broadcast to all threads                 │
└─────────────────────────────────────────────┘
```

### 4.2. Unified Memory (Đơn giản hóa)

```cuda
#include <cuda_runtime.h>

__global__ void kernel(float *data, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        data[idx] *= 2;
    }
}

int main() {
    int n = 1000;
    float *data;
    
    // Unified Memory - tự động quản lý
    cudaMallocManaged(&data, n * sizeof(float));
    
    // Khởi tạo trên CPU
    for (int i = 0; i < n; i++) {
        data[i] = i;
    }
    
    // Kernel tự động access
    kernel<<<4, 256>>>(data, n);
    cudaDeviceSynchronize();
    
    // Đọc kết quả trên CPU
    printf("data[0] = %.2f\n", data[0]);
    
    cudaFree(data);
    return 0;
}
```

## 5. CUDA với PyTorch

### 5.1. Custom CUDA Kernel trong PyTorch

```python
import torch
import torch.nn as nn

# File: custom_kernel.cu
"""
#include <torch/extension.h>

__global__ void add_kernel(float* a, float* b, float* c, int n) {
    int idx = blockIdx.x * blockDim.x + threadIdx.x;
    if (idx < n) {
        c[idx] = a[idx] + b[idx];
    }
}

torch::Tensor add_cuda(torch::Tensor a, torch::Tensor b) {
    auto c = torch::zeros_like(a);
    int n = a.numel();
    int threads = 256;
    int blocks = (n + threads - 1) / threads;
    
    add_kernel<<<blocks, threads>>>(
        a.data_ptr<float>(),
        b.data_ptr<float>(),
        c.data_ptr<float>(),
        n
    );
    
    return c;
}

PYBIND11_MODULE(TORCH_EXTENSION_NAME, m) {
    m.def("add", &add_cuda, "Add two tensors (CUDA)");
}
"""

# File: setup.py
"""
from setuptools import setup
from torch.utils.cpp_extension import BuildExtension, CUDAExtension

setup(
    name='custom_cuda',
    ext_modules=[
        CUDAExtension('custom_cuda', [
            'custom_kernel.cu',
        ])
    ],
    cmdclass={
        'build_ext': BuildExtension
    }
)
"""

# Sử dụng
# python setup.py install
# import custom_cuda
# result = custom_cuda.add(a, b)
```

### 5.2. CUDA trong PyTorch (Built-in)

```python
import torch
import time

# Tạo tensors lớn
n = 10000000
a = torch.randn(n)
b = torch.randn(n)

# CPU
start = time.time()
c_cpu = a + b
print(f"CPU time: {time.time() - start:.4f}s")

# GPU
a_gpu = a.cuda()
b_gpu = b.cuda()
torch.cuda.synchronize()

start = time.time()
c_gpu = a_gpu + b_gpu
torch.cuda.synchronize()
print(f"GPU time: {time.time() - start:.4f}s")

# Speedup
```

## 6. Optimization Techniques

### 6.1. Coalesced Memory Access

```cuda
// BAD: Uncoalesced access
__global__ void bad_kernel(float *data) {
    int idx = threadIdx.x;
    // Thread 0 access data[0], Thread 1 access data[1000]
    data[idx * 1000] = idx;  // Chậm!
}

// GOOD: Coalesced access
__global__ void good_kernel(float *data) {
    int idx = threadIdx.x;
    // Thread 0 access data[0], Thread 1 access data[1]
    data[idx] = idx;  // Nhanh!
}
```

### 6.2. Shared Memory

```cuda
__global__ void matrix_multiply(float *A, float *B, float *C, int N) {
    __shared__ float shared_A[16][16];
    __shared__ float shared_B[16][16];
    
    int row = blockIdx.y * 16 + threadIdx.y;
    int col = blockIdx.x * 16 + threadIdx.x;
    
    float sum = 0.0f;
    
    for (int tile = 0; tile < N/16; tile++) {
        // Load tile vào shared memory
        shared_A[threadIdx.y][threadIdx.x] = A[row * N + tile * 16 + threadIdx.x];
        shared_B[threadIdx.y][threadIdx.x] = B[(tile * 16 + threadIdx.y) * N + col];
        __syncthreads();
        
        // Compute từ shared memory (nhanh hơn global memory)
        for (int k = 0; k < 16; k++) {
            sum += shared_A[threadIdx.y][k] * shared_B[k][threadIdx.x];
        }
        __syncthreads();
    }
    
    C[row * N + col] = sum;
}
```

### 6.3. Streams (Concurrent Execution)

```cuda
#include <cuda_runtime.h>

int main() {
    int n = 1000000;
    size_t bytes = n * sizeof(float);
    
    float *h_data, *d_data;
    cudaMallocHost(&h_data, bytes);  // Pinned memory
    cudaMalloc(&d_data, bytes);
    
    // Tạo streams
    cudaStream_t stream1, stream2;
    cudaStreamCreate(&stream1);
    cudaStreamCreate(&stream2);
    
    // Async operations
    cudaMemcpyAsync(d_data, h_data, bytes/2, 
                    cudaMemcpyHostToDevice, stream1);
    cudaMemcpyAsync(d_data + n/2, h_data + n/2, bytes/2,
                    cudaMemcpyHostToDevice, stream2);
    
    // Kernels chạy song song
    kernel1<<<grid, block, 0, stream1>>>(d_data);
    kernel2<<<grid, block, 0, stream2>>>(d_data + n/2);
    
    // Cleanup
    cudaStreamDestroy(stream1);
    cudaStreamDestroy(stream2);
    
    return 0;
}
```

## 7. Profiling và Debugging

### 7.1. NVIDIA Nsight Systems

```bash
# Profile application
nsys profile --stats=true ./my_cuda_app

# Xem timeline
nsys-ui report.nsys-rep
```

### 7.2. CUDA Error Checking

```cuda
#define CUDA_CHECK(call) \
    do { \
        cudaError_t err = call; \
        if (err != cudaSuccess) { \
            fprintf(stderr, "CUDA error in %s:%d: %s\n", \
                    __FILE__, __LINE__, cudaGetErrorString(err)); \
            exit(EXIT_FAILURE); \
        } \
    } while(0)

// Sử dụng
CUDA_CHECK(cudaMalloc(&d_data, bytes));
CUDA_CHECK(cudaMemcpy(d_data, h_data, bytes, cudaMemcpyHostToDevice));
```

### 7.3. Compute Sanitizer

```bash
# Kiểm tra lỗi memory
compute-sanitizer ./my_cuda_app

# Kiểm tra race conditions
compute-sanitizer --tool racecheck ./my_cuda_app
```

## 8. CUDA trong Deep Learning

### 8.1. cuDNN (CUDA Deep Neural Network library)

```python
import torch
import torch.nn as nn

# PyTorch tự động dùng cuDNN
model = nn.Sequential(
    nn.Conv2d(3, 64, 3),    # cuDNN convolution
    nn.ReLU(),               # cuDNN activation
    nn.MaxPool2d(2),         # cuDNN pooling
).cuda()

# Benchmark mode (tối ưu hơn)
torch.backends.cudnn.benchmark = True
```

### 8.2. TensorCores (FP16/Mixed Precision)

```python
from torch.cuda.amp import autocast, GradScaler

model = MyModel().cuda()
optimizer = torch.optim.Adam(model.parameters())
scaler = GradScaler()

for data, target in dataloader:
    data, target = data.cuda(), target.cuda()
    
    # Automatic Mixed Precision
    with autocast():
        output = model(data)
        loss = criterion(output, target)
    
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
```

## 9. Multi-GPU Programming

### 9.1. Data Parallel

```python
import torch
import torch.nn as nn

model = MyModel()

# Tự động chia data cho nhiều GPU
if torch.cuda.device_count() > 1:
    print(f"Using {torch.cuda.device_count()} GPUs")
    model = nn.DataParallel(model)

model = model.cuda()

# Training như bình thường
for data, target in dataloader:
    output = model(data)  # Tự động chia cho GPUs
```

### 9.2. Distributed Data Parallel (Tốt hơn)

```python
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

# Initialize process group
dist.init_process_group(backend='nccl')

# Create model
model = MyModel().cuda()
model = DDP(model)

# Training
for data, target in dataloader:
    output = model(data)
```

## 10. Best Practices

✅ **Optimization:**
- Maximize occupancy (threads per SM)
- Coalesced memory access
- Minimize divergent branches
- Use shared memory effectively
- Profile before optimizing

✅ **Error Handling:**
- Always check CUDA errors
- Use compute-sanitizer
- Test on different GPUs

✅ **Memory:**
- Use streams for overlap
- Minimize host-device transfers
- Pin host memory for async transfers

## Tài liệu tham khảo
- CUDA C++ Programming Guide
- CUDA Best Practices Guide
- PyTorch CUDA Semantics
- Professional CUDA C Programming (Book)
