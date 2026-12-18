<h1 align='center'>Hardware Components</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

## Processors

### CPU (Central Processing Unit)

The CPU executes program instructions and does most of the processing. It's often called the "brain" of the computer.

- **Key features**:
  - **Clock speed**: Measured in GHz, the number of clock cycles per second. Actual performance also depends on how many instructions the CPU completes per cycle (IPC)
  - **Cores**: Independent processing units within a single CPU (dual-core, quad-core, etc.)
  - **Cache**: Small, fast memory (L1, L2, L3) built into the CPU that holds frequently used data
  - **Architecture**: x86-64 (also called x64), ARM, RISC-V, etc.

- **Popular manufacturers**: Intel and AMD (x86-64); Apple, Qualcomm and others design ARM-based CPUs (ARM licenses the architecture)

### GPU (Graphics Processing Unit)

Specialized processor with thousands of small cores, designed for graphics rendering and other highly parallel workloads.

- **Uses**:
  - Gaming and 3D rendering
  - AI and machine learning
  - Video editing and content creation
  - Scientific computing

- **Specifications**:
  - **VRAM**: Dedicated video memory (8GB to 32GB on consumer cards; data center GPUs have 80GB+ of HBM)
  - **CUDA cores (NVIDIA) / Stream processors (AMD)**: Parallel processing cores
  - **Memory bandwidth**: How fast data moves between the GPU and its VRAM

- **Popular manufacturers**: NVIDIA, AMD, Intel

## Motherboard

The main circuit board that connects all components of a computer system.

- **Key components**:
  - **Chipset**: Controls communication between CPU, memory, and peripherals
  - **BIOS/UEFI**: Firmware that initializes hardware during boot and starts the OS. UEFI is the modern replacement for the legacy BIOS (Basic Input/Output System)
  - **Expansion slots**: PCIe (formerly PCI) for adding components like graphics cards
  - **Socket and slots**: CPU socket, RAM (DIMM) slots and M.2 slots for SSDs
  - **Form factors**: ATX, Micro-ATX, Mini-ITX (different sizes)

## Memory

### RAM (Random Access Memory)

Fast, temporary memory that holds the programs and data the CPU is actively using.

- **Characteristics**:
  - **Volatile**: Loses data when power is cut
  - **Speed**: Measured in MT/s (megatransfers per second), often labeled as MHz
  - **Capacity**: Typically 8GB to 64GB in modern desktops and laptops; servers can have terabytes
  - **Types**: DDR (Double Data Rate) SDRAM, released in faster generations over time; LPDDR (Low-Power DDR) for laptops and phones
  - **Channels**: Single, dual, quad-channel configurations for increased bandwidth

### ROM (Read-Only Memory)

Non-volatile memory that keeps its data when power is turned off.

- **Characteristics**:
  - **Non-volatile**: Retains data without power
  - **Rarely written**: Classic ROM can't be modified. Modern systems use flash memory (EEPROM), so firmware can be updated
  - **Stores firmware** used to start and configure hardware

## Storage Devices

### HDD (Hard Disk Drive)

- **Mechanical storage** using magnetic platters and moving read/write heads
- Higher capacity for lower cost
- Slower access times (5-10ms)
- More susceptible to physical damage
- Typical capacities: 1TB to 30TB+

### SSD (Solid State Drive)

- **Flash memory-based** storage with no moving parts
- Faster access times (<0.1ms)
- More durable and energy-efficient
- Higher cost per GB than HDDs
- Typical capacities: 500GB to 8TB
- Interfaces: SATA, NVMe over PCIe (much faster)

### Optical Drives (CD/DVD/Blu-Ray)

Devices that read, and sometimes write, optical discs.

- **Types**:
  - **CD**: ~700MB capacity
  - **DVD**: 4.7GB to 8.5GB capacity
  - **Blu-Ray**: 25GB to 50GB capacity (up to 128GB with BDXL)

- **Uses**: Rare in modern systems, since software and media are distributed digitally

## PSU (Power Supply Unit)

Converts AC power from wall outlets to DC power for computer components.

- **Specifications**:
  - **Wattage**: Typically 450W to 1200W for consumer systems
  - **Efficiency ratings**: 80 PLUS (Bronze, Silver, Gold, Platinum, Titanium)
  - **Form factor**: ATX, SFX (for smaller cases)
  - **Modularity**: Non-modular, semi-modular, fully-modular (detachable cables)

## Cooling Systems

- **Air cooling**: Heat sinks and fans
- **Liquid cooling**: Closed-loop or custom water cooling systems
- **Passive cooling**: Heat sinks without fans for silent operation

## Input/Output Devices

- **Peripherals**: Keyboard, mouse, monitors
- **Ports**: USB, HDMI, DisplayPort, Ethernet, audio jacks
- **Expansion cards**: Sound cards, capture cards, network adapters

## Network Hardware

- **Network Interface Card (NIC)**: Built into most motherboards
- **Wi-Fi adapters**: For wireless connectivity
- **Bluetooth modules**: For connecting to Bluetooth peripherals
