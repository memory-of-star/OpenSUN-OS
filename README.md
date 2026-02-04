# OpenSUN Driver

OpenSUN Driver 是一个 Linux 内核驱动，用于管理 OpenSUN 硬件设备以及通过 ConfigFS 接口提供动态 NUMA 内存热插拔功能。

## 功能特性

1.  **动态 NUMA 节点管理 (Memory Hotplug)**
    -   通过 ConfigFS 接口动态创建内存节点和内存范围。
    -   支持将物理内存范围热添加到指定的 NUMA 节点。
    -   支持内存上线 (online) 和下线 (offline) 操作。

2.  **PCI 设备寄存器访问**
    -   自动探测 OpenSUN 设备 (基于目前OpenSUN设备采用Agilex 7 I Series FPGA的实现，目前硬编码为识别 Vendor: 0x8086, Device: 0x0ddb)。
    -   通过 ConfigFS 暴露 PCI BAR2 空间的寄存器，支持读写操作。
    -   驱动加载时自动初始化特定的寄存器值。

## ConfigFS 目录结构

驱动加载后，会在 `/sys/kernel/config/opensun/` 下创建以下目录结构：

```text
/sys/kernel/config/opensun/
├── devices/                 # PCI 设备组（自动管理）
│   └── 0000:xx:xx.1/        # PCI 设备名 (仅 Function 1)
│       ├── info                        # 设备信息 (RO)
│       ├── test_reg                    # 寄存器 0x100
│       ├── axi_size                    # 寄存器 0x700
│       ├── device_bias                 # 寄存器 0x800
│       ├── axi_user                    # 寄存器 0x900
│       ├── byte_enable                 # 寄存器 0x1200
│       ├── add_latency                 # 寄存器 0x2a00
│       ├── enable                      # 寄存器 0x2b00
│       ├── enable_dma_engine           # 寄存器 0x2c00
│       ├── base_addr                   # 寄存器 0x3900
│       ├── function_write_base_addr    # 寄存器 0x3a00
│       ├── addr_remap_table_index      # 寄存器 0x4000
│       └── addr_remap_table_value      # 寄存器 0x4100
│
└── memory_nodes/            # 内存节点组（用户管理）
    └── node_group_X/        # 用户创建的 NUMA 节点组
        ├── os_node_nid      # 设置 NUMA Node ID
        └── mem_range_Y/     # 用户创建的内存范围
            ├── os_range_addr   # 物理起始地址
            ├── os_range_size   # 内存大小
            └── os_range_state  # 状态控制 (online/offline)
```

## 使用说明

### 1. 加载驱动

直接编译整个内核并安装
```bash
make -j
make modules_install
make install
```

或仅安装驱动（仅能使用对OpenSUN寄存器的配置功能）
```bash
make modules M=drivers/opensun
insmod ./drivers/opensun/opensun_driver.ko
```

### 2. 内存热插拔操作

#### 步骤 1: 创建 NUMA 节点组
```bash
cd /sys/kernel/config/opensun/memory_nodes/
mkdir node0
```

#### 步骤 2: 指定 NUMA Node ID
将该组关联到系统中的某个 NUMA 节点（在本kernel中已经通过hack srat table的方式预留了0-15的numa node id，即可以选用0-15中的任意值）：
```bash
echo 1 > node0/os_node_nid
```

#### 步骤 3: 定义内存范围
在节点组下创建一个内存范围对象：
```bash
mkdir node0/range0
```

#### 步骤 4: 配置地址和大小
设置物理内存的起始地址和大小（需对齐到 `memory_block_size_bytes`）：
```bash
# 示例：地址 0x100000000，大小 1GB (0x40000000)
echo 0x100000000 > node0/range0/os_range_addr
echo 0x40000000 > node0/range0/os_range_size
```

#### 步骤 5: 上线内存
写入 `online` 或 `1` 触发内存热添加：
```bash
echo online > node0/range0/os_range_state
```
*成功后，可以通过 `dmesg` 查看日志，或在 `/sys/devices/system/memory/` 下查看新添加的内存块。*

#### 步骤 6: 下线内存
写入 `offline` 或 `0` 移除内存：
```bash
echo offline > node0/range0/os_range_state
```

### 3. PCI 设备控制

当匹配的 PCI 设备插入或驱动加载时，`/sys/kernel/config/opensun/devices/` 下会自动出现对应的设备目录。

读取寄存器：
```bash
cat /sys/kernel/config/opensun/devices/0000\:01\:00.1/test_reg
```

写入寄存器：
```bash
echo 0x1234 > /sys/kernel/config/opensun/devices/0000\:01\:00.1/test_reg
```

