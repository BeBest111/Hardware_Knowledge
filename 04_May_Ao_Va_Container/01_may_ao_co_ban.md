# Máy Ảo (Virtual Machine) - Khái Niệm và Ứng Dụng

## 1. Máy ảo là gì?

Máy ảo (VM) là một môi trường máy tính được mô phỏng chạy trên một máy tính vật lý (host), hoạt động như một máy tính độc lập với hệ điều hành và ứng dụng riêng.

## 2. Kiến trúc Virtualization

### 2.1. Bare-metal vs Hosted Hypervisor

```
Type 1 - Bare Metal (Direct on Hardware):
┌────────────────────────────────────┐
│  VM1    │  VM2    │  VM3           │
│ (OS+App)│ (OS+App)│ (OS+App)       │
├────────────────────────────────────┤
│      Hypervisor (VMware ESXi,      │
│      Hyper-V, KVM, Xen)            │
├────────────────────────────────────┤
│         Hardware                    │
└────────────────────────────────────┘
✅ Hiệu năng tốt hơn
✅ Dùng trong data center, server

Type 2 - Hosted (On top of OS):
┌────────────────────────────────────┐
│  VM1    │  VM2    │  VM3           │
│ (OS+App)│ (OS+App)│ (OS+App)       │
├────────────────────────────────────┤
│      Hypervisor (VirtualBox,       │
│      VMware Workstation, Parallels)│
├────────────────────────────────────┤
│         Host OS (Windows/Linux)    │
├────────────────────────────────────┤
│         Hardware                    │
└────────────────────────────────────┘
✅ Dễ cài đặt, dùng trên desktop
❌ Hiệu năng thấp hơn Type 1
```

### 2.2. Resource Allocation

```
Physical Server (64GB RAM, 16 cores):
┌──────────────────────────────────────┐
│  VM1: Linux Server                   │
│  - CPU: 4 cores                      │
│  - RAM: 8GB                          │
│  - Disk: 100GB                       │
├──────────────────────────────────────┤
│  VM2: Windows Server                 │
│  - CPU: 8 cores                      │
│  - RAM: 16GB                         │
│  - Disk: 200GB                       │
├──────────────────────────────────────┤
│  VM3: Database Server                │
│  - CPU: 4 cores                      │
│  - RAM: 32GB                         │
│  - Disk: 500GB                       │
├──────────────────────────────────────┤
│  Host OS: 8GB RAM reserved           │
└──────────────────────────────────────┘

Total allocated: 16/16 cores, 56/64GB RAM
```

## 3. Các công nghệ Virtualization phổ biến

### 3.1. VMware

```
Products:
├── VMware Workstation Pro/Player (Desktop)
│   - Windows/Linux host
│   - Type 2 hypervisor
│   - $199 (Pro) / Free (Player)
│
├── VMware ESXi (Enterprise)
│   - Type 1 hypervisor
│   - Data center standard
│   - Quản lý bằng vCenter
│
└── VMware Fusion (macOS)
    - VM trên Mac
    - M1/M2 support
```

### 3.2. Oracle VirtualBox

```
VirtualBox (Free & Open Source):
├── Cross-platform (Windows/Linux/macOS)
├── Type 2 hypervisor
├── Features:
│   ├── Snapshot/Restore
│   ├── Shared folders
│   ├── USB support
│   └── Network modes
└── ✅ Best cho học tập, development
```

### 3.3. Microsoft Hyper-V

```
Hyper-V (Windows Pro/Enterprise):
├── Built into Windows
├── Type 1 khi enable
├── Features:
│   ├── Integration services
│   ├── Live migration
│   └── Checkpoints
└── ✅ Free nếu có Windows Pro
```

### 3.4. KVM (Linux)

```
KVM - Kernel-based Virtual Machine:
├── Built into Linux kernel
├── Type 1 hypervisor
├── Quản lý bằng:
│   ├── virt-manager (GUI)
│   ├── virsh (CLI)
│   └── Proxmox VE (Web UI)
└── ✅ Performance tốt nhất trên Linux
```

## 4. Cài đặt và sử dụng

### 4.1. VirtualBox - Cài đặt cơ bản

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install virtualbox virtualbox-ext-pack

# Tạo VM mới (CLI)
VBoxManage createvm --name "Ubuntu-VM" --ostype "Ubuntu_64" --register

# Cấu hình
VBoxManage modifyvm "Ubuntu-VM" \
  --memory 2048 \
  --cpus 2 \
  --vram 128 \
  --nic1 nat

# Tạo ổ đĩa
VBoxManage createhd --filename ~/VMs/Ubuntu-VM.vdi --size 20000

# Attach disk
VBoxManage storagectl "Ubuntu-VM" --name "SATA Controller" --add sata
VBoxManage storageattach "Ubuntu-VM" \
  --storagectl "SATA Controller" \
  --port 0 --device 0 --type hdd \
  --medium ~/VMs/Ubuntu-VM.vdi

# Start VM
VBoxManage startvm "Ubuntu-VM" --type gui
```

### 4.2. KVM/QEMU - Linux

```bash
# Cài đặt KVM
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager

# Kiểm tra KVM support
egrep -c '(vmx|svm)' /proc/cpuinfo  # > 0 = supported

# Enable và start libvirtd
sudo systemctl enable libvirtd
sudo systemctl start libvirtd

# Add user to groups
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# Tạo VM bằng virt-manager (GUI)
virt-manager

# Hoặc CLI
virt-install \
  --name ubuntu-vm \
  --ram 2048 \
  --disk path=/var/lib/libvirt/images/ubuntu-vm.qcow2,size=20 \
  --vcpus 2 \
  --os-type linux \
  --os-variant ubuntu20.04 \
  --network bridge=virbr0 \
  --graphics vnc \
  --cdrom /path/to/ubuntu.iso
```

### 4.3. Hyper-V (Windows)

```powershell
# Enable Hyper-V
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

# Tạo VM
New-VM -Name "Ubuntu-VM" `
  -MemoryStartupBytes 2GB `
  -Generation 2 `
  -NewVHDPath "C:\VMs\Ubuntu-VM.vhdx" `
  -NewVHDSizeBytes 20GB

# Set CPU
Set-VMProcessor "Ubuntu-VM" -Count 2

# Create virtual switch
New-VMSwitch -Name "External" -NetAdapterName "Ethernet"

# Attach network
Connect-VMNetworkAdapter -VMName "Ubuntu-VM" -SwitchName "External"

# Start VM
Start-VM -Name "Ubuntu-VM"
```

## 5. Ứng dụng trong học tập

### 5.1. Development Environment

```
Use case: Học web development
├── Host OS: Windows 11
└── VM: Ubuntu 22.04 LTS
    ├── Node.js + npm
    ├── Python + pip
    ├── PostgreSQL
    ├── Redis
    └── Docker
    
Benefits:
✅ Môi trường giống production (Linux)
✅ Không làm "bẩn" host OS
✅ Dễ reset khi lỗi
✅ Snapshot để backup
```

### 5.2. Testing & Security

```
Use case: Test malware, học security
├── Host OS: Main work machine
└── VM: Isolated test environment
    ├── No shared folders
    ├── No network (hoặc isolated network)
    └── Snapshot trước khi test
    
Benefits:
✅ An toàn tuyệt đối cho host
✅ Có thể restore instant
✅ Test nhiều OS versions
```

### 5.3. Multi-OS Development

```
Scenario: Develop cross-platform app
Host: macOS
├── VM1: Windows 10 (test Windows build)
├── VM2: Ubuntu 22.04 (test Linux build)
└── VM3: CentOS 8 (test server deployment)

Benefits:
✅ Test trên nhiều OS cùng lúc
✅ Không cần multiple physical machines
✅ Dễ dàng reproduce bugs
```

## 6. Networking trong VM

### 6.1. Các chế độ mạng

```
NAT (Network Address Translation):
Host ←→ Internet
  ↕
 VM (can access Internet, hidden from outside)

Use case: VM cần Internet, không cần truy cập từ ngoài
✅ Default, dễ nhất

Bridged Adapter:
Router ←→ Host
        ↕
       VM (có IP riêng trên LAN)

Use case: VM như một máy riêng trên mạng
✅ Cho server, service cần access từ ngoài

Host-only Adapter:
Host ←→ VM
(Isolated network, no Internet)

Use case: VM chỉ cần communicate với host
✅ Testing, development, security

Internal Network:
VM1 ←→ VM2 ←→ VM3
(VMs can talk, no host/Internet access)

Use case: Cluster, distributed system testing
✅ Database clustering, microservices
```

### 6.2. Port Forwarding (NAT mode)

```bash
# VirtualBox: Forward port 8080 host → 80 guest
VBoxManage modifyvm "Ubuntu-VM" \
  --natpf1 "web,tcp,,8080,,80"

# Truy cập web server trong VM:
# http://localhost:8080 (from host)
# → forwards to → VM:80

# Example: Multiple ports
VBoxManage modifyvm "Ubuntu-VM" \
  --natpf1 "ssh,tcp,,2222,,22" \
  --natpf1 "web,tcp,,8080,,80" \
  --natpf1 "db,tcp,,5432,,5432"
```

## 7. Snapshots và Cloning

### 7.1. Snapshots (Checkpoints)

```
Timeline:
├── Snapshot 1: Fresh install
│   └── (work for 2 hours)
│       ├── Snapshot 2: After installing packages
│       │   └── (test something, broke it)
│       │       ├── Snapshot 3: Broken state
│       │       └── ❌ Restore to Snapshot 2
│       └── Continue working
└── Create Snapshot 4: Final stable state

Benefits:
✅ Instant backup
✅ Instant restore
✅ Try risky operations safely
✅ Multiple save points
```

```bash
# VirtualBox snapshots
VBoxManage snapshot "Ubuntu-VM" take "Fresh Install" \
  --description "Clean Ubuntu install"

VBoxManage snapshot "Ubuntu-VM" list

VBoxManage snapshot "Ubuntu-VM" restore "Fresh Install"

# KVM/virsh snapshots
virsh snapshot-create-as ubuntu-vm \
  --name "fresh-install" \
  --description "Clean install"

virsh snapshot-list ubuntu-vm

virsh snapshot-revert ubuntu-vm fresh-install
```

### 7.2. Cloning VMs

```bash
# VirtualBox: Clone VM
VBoxManage clonevm "Original-VM" \
  --name "Cloned-VM" \
  --register

# KVM: Clone VM
virt-clone \
  --original ubuntu-vm \
  --name ubuntu-vm-clone \
  --file /var/lib/libvirt/images/ubuntu-vm-clone.qcow2

# Use cases:
├── Template VM → Clone for each project
├── Testing → Clone production for testing
└── Multi-node cluster → Clone same config
```

## 8. Performance Tuning

### 8.1. CPU Settings

```bash
# VirtualBox: Enable hardware virtualization
VBoxManage modifyvm "Ubuntu-VM" --nested-hw-virt on

# CPU execution cap (limit CPU usage)
VBoxManage modifyvm "Ubuntu-VM" --cpuexecutioncap 50  # Max 50%

# KVM: CPU pinning (dedicate specific cores)
virsh vcpupin ubuntu-vm 0 2  # vCPU 0 → physical CPU 2
virsh vcpupin ubuntu-vm 1 3  # vCPU 1 → physical CPU 3
```

### 8.2. Memory Settings

```bash
# VirtualBox: Dynamic memory
# Not available in VirtualBox

# Hyper-V: Dynamic memory
Set-VMMemory "Ubuntu-VM" `
  -DynamicMemoryEnabled $true `
  -MinimumBytes 1GB `
  -StartupBytes 2GB `
  -MaximumBytes 4GB

# KVM: Balloon memory (dynamic)
virsh setmem ubuntu-vm 2G --current
```

### 8.3. Disk Performance

```bash
# VirtualBox: Use SSD host partition
# Use VDI instead of VMDK (faster)

# KVM: Use virtio (paravirtualized drivers)
# Much faster than IDE/SATA

# QEMU disk caching modes:
# - none: Direct I/O, safe but slower
# - writeback: Fast but risk data loss
# - writethrough: Balance (recommended)
```

### 8.4. 3D Acceleration

```bash
# VirtualBox: Enable 3D
VBoxManage modifyvm "Windows-VM" \
  --accelerate3d on \
  --vram 128

# Note: Not recommended for AI/ML
# GPU passthrough is different (see next)
```

## 9. GPU Passthrough (Advanced)

### 9.1. PCI Passthrough (VFIO)

```
Concept: Pass physical GPU to VM
┌────────────────────────────────┐
│  Host (Linux)                  │
│  - Integrated GPU for display  │
│                                │
│  ┌──────────────────────────┐ │
│  │  VM (Windows)            │ │
│  │  - Dedicated GPU         │ │
│  │  - Full GPU performance  │ │
│  │  - For gaming/AI         │ │
│  └──────────────────────────┘ │
└────────────────────────────────┘

Requirements:
✅ CPU: VT-d/AMD-Vi support
✅ Motherboard: IOMMU support
✅ 2 GPUs (one for host, one for VM)
✅ Linux host (KVM)
```

### 9.2. Cấu hình GPU Passthrough

```bash
# 1. Enable IOMMU in GRUB
sudo nano /etc/default/grub
# Add: intel_iommu=on (Intel) or amd_iommu=on (AMD)
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on"

sudo update-grub
sudo reboot

# 2. Verify IOMMU
dmesg | grep -i iommu

# 3. Find GPU PCI address
lspci -nn | grep -i nvidia
# Output: 01:00.0 VGA compatible controller [0300]: NVIDIA ...

# 4. Bind GPU to VFIO
echo "options vfio-pci ids=10de:1b80" | sudo tee /etc/modprobe.d/vfio.conf
sudo update-initramfs -u

# 5. Create VM with GPU
virt-install \
  --name gaming-vm \
  --ram 16384 \
  --vcpus 8 \
  --disk path=/var/lib/libvirt/images/gaming-vm.qcow2,size=100 \
  --os-variant win10 \
  --network bridge=virbr0 \
  --graphics spice \
  --video qxl \
  --hostdev 01:00.0  # GPU PCI address

# VM giờ có full access to GPU!
```

## 10. Docker vs VMs

```
Virtual Machines:
┌──────────────────────────────┐
│ App A │ App B │ App C        │
├───────┴───────┴──────────────┤
│ OS    │ OS    │ OS           │
├──────────────────────────────┤
│      Hypervisor              │
├──────────────────────────────┤
│      Hardware                │
└──────────────────────────────┘
Size: GBs per VM
Boot: Minutes
Isolation: Complete

Docker Containers:
┌──────────────────────────────┐
│ App A │ App B │ App C        │
├──────────────────────────────┤
│      Docker Engine           │
├──────────────────────────────┤
│      Host OS                 │
├──────────────────────────────┤
│      Hardware                │
└──────────────────────────────┘
Size: MBs per container
Boot: Seconds
Isolation: Process-level

When to use VMs:
✅ Cần OS khác (Windows on Linux)
✅ Complete isolation (security)
✅ Legacy applications
✅ Learning different OSes

When to use Docker:
✅ Microservices
✅ CI/CD pipelines
✅ Development environments
✅ Scalable applications
```

## 11. Best Practices

### 11.1. Resource Planning

```
Rule of thumb:
├── Don't overcommit RAM (no swap in VMs!)
├── Leave 25% CPU for host
├── Use thin provisioning for disk
└── Monitor host performance

Example: 16GB RAM host
├── Host OS: 4GB reserved
├── VM1: 4GB
├── VM2: 4GB
└── VM3: 4GB
Total: 16GB (at limit, but OK if not all running)
```

### 11.2. Backup Strategy

```
1. Regular snapshots (before changes)
2. Export VMs periodically
3. Store VM disk files on separate drive
4. Use version control for configs
5. Document VM setup (Infrastructure as Code)
```

### 11.3. Security

```
✅ Do:
├── Keep host OS updated
├── Use different passwords for VMs
├── Disable unnecessary services
├── Use host-only network for sensitive VMs
└── Regular backups

❌ Don't:
├── Share folders with untrusted VMs
├── Run VMs with full host access
├── Ignore VM updates
└── Use same credentials everywhere
```

## Tài liệu tham khảo
- VirtualBox Documentation
- KVM/QEMU Documentation
- VMware vSphere Documentation
- r/VFIO (GPU passthrough community)
