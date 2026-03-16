# OpenSUN Driver

OpenSUN Driver is a Linux kernel driver for managing OpenSUN hardware devices and providing dynamic NUMA memory hotplug functionality through a ConfigFS interface.

## Features

1.  **Dynamic NUMA Node Management (Memory Hotplug)**
    -   Dynamically create memory nodes and memory ranges via the ConfigFS interface.
    -   Support hot-adding physical memory ranges to designated NUMA nodes.
    -   Support memory online and offline operations.

2.  **PCI Device Register Access**
    -   Automatic probing of OpenSUN devices (based on the current OpenSUN device implementation using the Agilex 7 I Series FPGA, the driver currently hard-codes identification for Vendor: 0x8086, Device: 0x0ddb).
    -   Expose PCI BAR2 space registers via ConfigFS with read/write support.
    -   Automatically initialize specific register values when the driver is loaded.

## ConfigFS Directory Structure

After loading the driver, the following directory structure is created under `/sys/kernel/config/opensun/`:

```text
/sys/kernel/config/opensun/
├── devices/                 # PCI device group (auto-managed)
│   └── 0000:xx:xx.1/        # PCI device name (Function 1 only)
│       ├── info                        # Device info (RO)
│       ├── test_reg                    # Register 0x100
│       ├── axi_size                    # Register 0x700
│       ├── device_bias                 # Register 0x800
│       ├── axi_user                    # Register 0x900
│       ├── byte_enable                 # Register 0x1200
│       ├── add_latency                 # Register 0x2a00
│       ├── enable                      # Register 0x2b00
│       ├── enable_dma_engine           # Register 0x2c00
│       ├── base_addr                   # Register 0x3900
│       ├── function_write_base_addr    # Register 0x3a00
│       ├── addr_remap_table_index      # Register 0x4000
│       └── addr_remap_table_value      # Register 0x4100
│
└── memory_nodes/            # Memory node group (user-managed)
    └── node_group_X/        # User-created NUMA node group
        ├── os_node_nid      # Set the NUMA Node ID
        └── mem_range_Y/     # User-created memory range
            ├── os_range_addr   # Physical start address
            ├── os_range_size   # Memory size
            └── os_range_state  # State control (online/offline)
```

## Usage

### 1. Load the Driver

Build and install the entire kernel:
```bash
make -j
make modules_install
make install
```

Or install only the driver module (only the OpenSUN register configuration functionality will be available):
```bash
make modules M=drivers/opensun
insmod ./drivers/opensun/opensun_driver.ko
```

### 2. Memory Hotplug Operations

#### Step 1: Create a NUMA Node Group
```bash
cd /sys/kernel/config/opensun/memory_nodes/
mkdir node0
```

#### Step 2: Specify the NUMA Node ID
Associate the group with a NUMA node in the system (this kernel has reserved NUMA node IDs 0–15 by hacking the SRAT table, so any value from 0 to 15 can be used):
```bash
echo 1 > node0/os_node_nid
```

#### Step 3: Define a Memory Range
Create a memory range object under the node group:
```bash
mkdir node0/range0
```

#### Step 4: Configure Address and Size
Set the physical memory start address and size (must be aligned to `memory_block_size_bytes`):
```bash
# Example: address 0x100000000, size 1GB (0x40000000)
echo 0x100000000 > node0/range0/os_range_addr
echo 0x40000000 > node0/range0/os_range_size
```

#### Step 5: Bring Memory Online
Write `online` or `1` to trigger memory hot-add:
```bash
echo online > node0/range0/os_range_state
```
*On success, check the logs via `dmesg`, or inspect the newly added memory blocks under `/sys/devices/system/memory/`.*

#### Step 6: Take Memory Offline
Write `offline` or `0` to remove the memory:
```bash
echo offline > node0/range0/os_range_state
```

### 3. PCI Device Control

When a matching PCI device is inserted or the driver is loaded, a corresponding device directory automatically appears under `/sys/kernel/config/opensun/devices/`.

Read a register:
```bash
cat /sys/kernel/config/opensun/devices/0000\:01\:00.1/test_reg
```

Write a register:
```bash
echo 0x1234 > /sys/kernel/config/opensun/devices/0000\:01\:00.1/test_reg
```
