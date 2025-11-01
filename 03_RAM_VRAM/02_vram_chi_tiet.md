# VRAM - Video RAM (Bộ Nhớ Video)

## 1. VRAM là gì?

VRAM là bộ nhớ dành riêng cho GPU, tương tự như RAM cho CPU. VRAM lưu trữ textures, frame buffers, và dữ liệu cần cho rendering/computing.

## 2. VRAM vs RAM

```
┌──────────────────────────────────────────────────────┐
│                 System Architecture                   │
│                                                       │
│  CPU ←→ RAM (System Memory)                          │
│   ↕                                                   │
│  PCIe Bus (Slow)                                     │
│   ↕                                                   │
│  GPU ←→ VRAM (Video Memory)                          │
│                                                       │
└──────────────────────────────────────────────────────┘

Key differences:
├── VRAM: Dedicated to GPU, very high bandwidth
├── RAM: Shared, lower bandwidth to GPU
└── Transfer RAM ↔ VRAM: Slow bottleneck!
```

| Aspect | RAM | VRAM |
|--------|-----|------|
| **Purpose** | CPU, system | GPU, graphics/compute |
| **Bandwidth** | ~50 GB/s (DDR4) | ~500-1000 GB/s |
| **Latency** | Lower | Higher |
| **Capacity** | 8-128GB typical | 4-24GB typical |
| **Type** | DDR4/DDR5 | GDDR6/GDDR6X/HBM |
| **Upgradable** | ✅ Yes | ❌ No (soldered) |

## 3. Các loại VRAM

### 3.1. GDDR (Graphics DDR)

```
Evolution:
GDDR3 → GDDR5 → GDDR5X → GDDR6 → GDDR6X → GDDR7

GDDR5 (2008):
- Bandwidth: ~200 GB/s
- Used in: GTX 900/1000 series

GDDR6 (2018):
- Bandwidth: ~400-500 GB/s
- Voltage: 1.35V
- Used in: RTX 20/30/40 series (non-Ti)
- ✅ Current mainstream

GDDR6X (2020):
- Bandwidth: ~700-1000 GB/s
- PAM4 signaling (4 bits per cycle)
- Used in: RTX 3080/3090, RTX 4080/4090
- ✅ High-end gaming/AI

GDDR7 (2024+):
- Bandwidth: ~1400+ GB/s
- Future standard
```

### 3.2. HBM (High Bandwidth Memory)

```
HBM vs GDDR:
┌─────────────────────────────────────┐
│          GDDR Layout                │
│                                     │
│   GPU ←────→ [VRAM chips]          │
│       (Long distance, PCB traces)   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│          HBM Layout                 │
│                                     │
│   ┌─────────┐                       │
│   │ GPU     │                       │
│   ├─────────┤                       │
│   │ VRAM    │  (Stacked vertically) │
│   │ Stack   │                       │
│   └─────────┘                       │
└─────────────────────────────────────┘

HBM2 (2016):
- Bandwidth: ~600-900 GB/s per stack
- Used in: Tesla V100, MI100
- ✅ Professional/Data center

HBM2e (2018):
- Bandwidth: ~1000-1200 GB/s
- Used in: A100 (40GB), MI200

HBM3 (2022):
- Bandwidth: ~2000-3000 GB/s
- Used in: H100 (80GB), MI300
- ✅ Latest, highest bandwidth
```

## 4. VRAM trong Gaming vs AI

### 4.1. Gaming

```
Resolution | Setting | VRAM needed
-----------|---------|-------------
1080p      | High    | 4-6GB
1080p      | Ultra   | 6-8GB
1440p      | High    | 6-8GB
1440p      | Ultra   | 8-10GB
4K         | High    | 8-10GB
4K         | Ultra   | 10-12GB
4K + RT    | Ultra   | 12-16GB
```

**Bottleneck example:**
```python
# Game đang chạy
textures = 3GB     # High-res textures
geometry = 1GB     # 3D models
shaders = 0.5GB    # Shader programs
frame_buffer = 1GB # Current frame
total = 5.5GB

# Nếu card chỉ có 4GB VRAM:
# → Swap to RAM (slow)
# → Stutter, low FPS
# → Giảm texture quality
```

### 4.2. AI/Machine Learning

```
Model                  | VRAM (FP32) | VRAM (FP16/Mixed)
-----------------------|-------------|-------------------
ResNet-50             | 2GB         | 1GB
BERT-base             | 4GB         | 2GB
GPT-2 (125M params)   | 2GB         | 1GB
GPT-2 (1.5B params)   | 12GB        | 6GB
LLAMA 7B              | 28GB        | 14GB
LLAMA 13B             | 52GB        | 26GB
LLAMA 70B             | 280GB       | 140GB (multi-GPU)
Stable Diffusion 1.5  | 4GB         | 2GB
Stable Diffusion XL   | 8GB         | 4GB
```

**Memory breakdown:**
```python
import torch

model = YourModel()
model = model.cuda()

# Memory components:
# 1. Model parameters (weights)
params = sum(p.numel() * p.element_size() for p in model.parameters())

# 2. Gradients (during training)
grads = params  # Same size as parameters

# 3. Optimizer state (Adam = 2x parameters)
optimizer_state = params * 2

# 4. Activations (depends on batch size)
activations = batch_size * ...

# Total VRAM needed:
total = params + grads + optimizer_state + activations
print(f"Total VRAM: {total / 1e9:.2f} GB")
```

## 5. VRAM Management trong Deep Learning

### 5.1. Monitoring VRAM

```python
import torch

# Xem VRAM available
total_vram = torch.cuda.get_device_properties(0).total_memory
print(f"Total VRAM: {total_vram / 1e9:.2f} GB")

# VRAM đang dùng
allocated = torch.cuda.memory_allocated()
print(f"Allocated: {allocated / 1e9:.2f} GB")

# VRAM reserved (cached)
reserved = torch.cuda.memory_reserved()
print(f"Reserved: {reserved / 1e9:.2f} GB")

# VRAM free
free = total_vram - reserved
print(f"Free: {free / 1e9:.2f} GB")

# Real-time monitoring
nvidia-smi -l 1  # Update every 1 second
```

### 5.2. Giải quyết Out of VRAM

```python
# Problem: Model quá lớn
model = HugeModel()  # 20GB parameters
model = model.cuda()  # CUDA out of memory!

# Solution 1: Mixed Precision (FP16)
from torch.cuda.amp import autocast, GradScaler

model = model.cuda()
scaler = GradScaler()

for data, target in dataloader:
    with autocast():  # Use FP16 automatically
        output = model(data)
        loss = loss_fn(output, target)
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
# Saves ~50% VRAM

# Solution 2: Gradient Checkpointing
import torch.utils.checkpoint as checkpoint

class ModelWithCheckpoint(nn.Module):
    def forward(self, x):
        # Don't store intermediate activations
        x = checkpoint.checkpoint(self.layer1, x)
        x = checkpoint.checkpoint(self.layer2, x)
        return x
# Trades compute for memory

# Solution 3: Smaller batch size
# Instead of batch_size=64
batch_size = 32  # or 16, 8, 4...

# Solution 4: Gradient Accumulation
accumulation_steps = 4
for i, (data, target) in enumerate(dataloader):
    output = model(data)
    loss = loss_fn(output, target)
    loss = loss / accumulation_steps
    loss.backward()
    
    if (i + 1) % accumulation_steps == 0:
        optimizer.step()
        optimizer.zero_grad()
# Effective batch size = batch_size * accumulation_steps

# Solution 5: Model Parallelism (Multi-GPU)
class ModelParallel(nn.Module):
    def __init__(self):
        super().__init__()
        self.part1 = Part1().cuda(0)  # GPU 0
        self.part2 = Part2().cuda(1)  # GPU 1
    
    def forward(self, x):
        x = self.part1(x)
        x = x.cuda(1)  # Move to GPU 1
        x = self.part2(x)
        return x

# Solution 6: CPU Offloading
# Move unused layers to CPU
def forward_with_offload(model, x):
    for layer in model.layers:
        layer = layer.cuda()
        x = layer(x)
        layer = layer.cpu()  # Free VRAM
    return x

# Solution 7: Quantization (int8)
from torch.quantization import quantize_dynamic

model_int8 = quantize_dynamic(
    model, {nn.Linear}, dtype=torch.qint8
)
# 4x smaller, faster inference
```

### 5.3. VRAM Optimization Best Practices

```python
# 1. Clear cache regularly
torch.cuda.empty_cache()

# 2. Delete unused tensors
del large_tensor
torch.cuda.empty_cache()

# 3. Use in-place operations
x.add_(y)  # Instead of x = x + y

# 4. Avoid unnecessary copies
# BAD
y = x.cuda()
z = y.cuda()  # y already on GPU!

# GOOD
y = x.cuda()
z = y  # Just reference

# 5. Use context managers
with torch.no_grad():
    # No gradients = less VRAM
    predictions = model(data)

# 6. Pin memory for faster transfers
dataloader = DataLoader(
    dataset,
    pin_memory=True,  # Faster CPU->GPU
    num_workers=4
)

# 7. Use memory-efficient attention
from torch.nn.functional import scaled_dot_product_attention

# Instead of regular attention
attn = scaled_dot_product_attention(
    query, key, value,
    is_causal=True  # Memory efficient for causal masking
)
```

## 6. VRAM Bandwidth

### 6.1. Tại sao bandwidth quan trọng?

```python
# Example: Matrix multiplication
A = torch.randn(10000, 10000).cuda()  # 400MB
B = torch.randn(10000, 10000).cuda()  # 400MB

# GPU needs to:
# 1. Read A from VRAM: 400MB
# 2. Read B from VRAM: 400MB
# 3. Write C to VRAM: 400MB
# Total: 1200MB transfer

# With 500 GB/s bandwidth:
transfer_time = 1.2 GB / 500 GB/s = 0.0024s = 2.4ms

# With 1000 GB/s bandwidth:
transfer_time = 1.2 GB / 1000 GB/s = 0.0012s = 1.2ms

# 2x bandwidth = 2x faster (if memory-bound)
```

### 6.2. Memory-bound vs Compute-bound

```python
import torch
import time

def benchmark_operation(op, name):
    # Warmup
    for _ in range(10):
        op()
    torch.cuda.synchronize()
    
    # Benchmark
    start = time.time()
    for _ in range(100):
        op()
    torch.cuda.synchronize()
    elapsed = time.time() - start
    
    print(f"{name}: {elapsed:.4f}s")

# Memory-bound: Simple operations
x = torch.randn(10000, 10000).cuda()
benchmark_operation(lambda: x + 1, "Add scalar (memory-bound)")

# Compute-bound: Complex operations
benchmark_operation(lambda: torch.matmul(x, x), "Matrix mul (compute-bound)")

# Memory-bound operations benefit more from high bandwidth
# Compute-bound operations benefit more from more CUDA cores
```

## 7. ECC Memory (Error-Correcting Code)

### 7.1. ECC vs Non-ECC

```
Non-ECC (Consumer GPUs):
- Cheaper
- Slightly faster
- No error correction
- ✅ Fine for gaming, most AI

ECC (Professional GPUs):
- More expensive
- Slightly slower (~5%)
- Detects and corrects memory errors
- ✅ Critical for:
  - Scientific computing
  - Medical/financial applications
  - Long-running training
  - Production servers
```

### 7.2. Kiểm tra ECC

```python
import torch

# Check if GPU supports ECC
props = torch.cuda.get_device_properties(0)
print(f"ECC enabled: {props.total_memory}")  # On professional cards

# Linux command
nvidia-smi --query-gpu=ecc.mode.current --format=csv
```

## 8. Multi-GPU VRAM

### 8.1. Data Parallelism

```python
import torch
import torch.nn as nn

model = YourModel()

# Method 1: nn.DataParallel (Simple but slower)
if torch.cuda.device_count() > 1:
    model = nn.DataParallel(model)
model = model.cuda()

# VRAM usage:
# - Each GPU holds full model
# - Data split across GPUs
# Example: 2 GPUs, model = 8GB
# - GPU 0: 8GB model + 4GB data
# - GPU 1: 8GB model + 4GB data

# Method 2: DistributedDataParallel (Recommended)
from torch.nn.parallel import DistributedDataParallel as DDP

model = model.cuda(local_rank)
model = DDP(model, device_ids=[local_rank])

# More efficient, better scaling
```

### 8.2. Model Parallelism

```python
# Split model across GPUs
class BigModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.encoder = Encoder().cuda(0)  # GPU 0
        self.decoder = Decoder().cuda(1)  # GPU 1
    
    def forward(self, x):
        x = self.encoder(x)
        x = x.cuda(1)  # Transfer to GPU 1
        x = self.decoder(x)
        return x

# VRAM usage:
# - GPU 0: Encoder parameters + encoder activations
# - GPU 1: Decoder parameters + decoder activations
# - Total model can be larger than single GPU VRAM
```

### 8.3. Pipeline Parallelism

```python
# PyTorch pipeline parallelism
from torch.distributed.pipeline.sync import Pipe

model = nn.Sequential(
    Layer1(),  # Will be on GPU 0
    Layer2(),  # Will be on GPU 0
    Layer3(),  # Will be on GPU 1
    Layer4(),  # Will be on GPU 1
)

model = Pipe(model, chunks=8)

# Processes micro-batches in pipeline
# More efficient GPU utilization
```

## 9. VRAM Requirements - Practical Guide

### 9.1. Cho học tập AI/ML

```
Budget: 6-8GB VRAM
├── RTX 3060 (12GB) - Best value
├── RTX 4060 (8GB)
└── Use cases:
    ├── ResNet, VGG, MobileNet
    ├── BERT-base
    ├── Small datasets
    └── Learning & prototyping

Recommended: 10-12GB VRAM
├── RTX 3060 Ti (8GB)
├── RTX 4070 (12GB)
└── Use cases:
    ├── GPT-2 small
    ├── Stable Diffusion
    ├── Medium datasets
    └── Most university projects

Professional: 16-24GB VRAM
├── RTX 4080 (16GB)
├── RTX 4090 (24GB)
├── A6000 (48GB)
└── Use cases:
    ├── Large language models
    ├── High-res image generation
    ├── Research
    └── Production prototyping
```

### 9.2. Google Colab Alternative

```python
# If no local GPU, use Colab:

# Free tier:
# - Tesla K80 (12GB) / T4 (16GB)
# - Limited hours (~12h session)
# - Good for learning

# Colab Pro ($10/month):
# - P100 (16GB) / V100 (16GB)
# - Longer sessions
# - Better for serious work

# Colab Pro+ ($50/month):
# - V100 (16GB) / A100 (40GB)
# - Priority access
# - Background execution
```

## 10. Troubleshooting

### 10.1. CUDA Out of Memory

```python
# Error: CUDA out of memory

# Debug steps:
# 1. Check current usage
import torch
print(torch.cuda.memory_summary())

# 2. Find memory-hungry operations
torch.cuda.reset_peak_memory_stats()
# ... run code ...
print(torch.cuda.max_memory_allocated() / 1e9, "GB")

# 3. Profile with PyTorch profiler
from torch.profiler import profile, ProfilerActivity

with profile(activities=[ProfilerActivity.CUDA],
             profile_memory=True) as prof:
    # Your code here
    pass

print(prof.key_averages().table(sort_by="cuda_memory_usage"))
```

### 10.2. Memory Fragmentation

```python
# Problem: VRAM fragmented after many allocations

# Solution: Clear and reset
torch.cuda.empty_cache()
torch.cuda.reset_peak_memory_stats()
torch.cuda.reset_accumulated_memory_stats()

# Prevention: Pre-allocate tensors
# Instead of growing tensors in loop
results = []
for i in range(1000):
    results.append(model(data[i]))

# Pre-allocate
results = torch.empty(1000, output_size).cuda()
for i in range(1000):
    results[i] = model(data[i])
```

## Best Practices Summary

✅ **Do:**
- Monitor VRAM usage continuously
- Use mixed precision when possible
- Clear cache between experiments
- Optimize batch size for your VRAM
- Consider Cloud GPU if budget-limited

❌ **Don't:**
- Assume more VRAM always = better performance
- Forget to use `.cuda()` on tensors
- Keep unused models in VRAM
- Ignore memory fragmentation
- Train without VRAM monitoring

## Tài liệu tham khảo
- PyTorch Memory Management
- NVIDIA CUDA Best Practices Guide
- Efficient PyTorch (Hugging Face)
