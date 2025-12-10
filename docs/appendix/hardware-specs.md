---
title: Hardware Specifications
---

# Hardware Specifications

This appendix provides detailed technical specifications for the hardware components commonly used in humanoid robotics projects, including actuators, sensors, computing platforms, and structural elements.

## Actuator Specifications

### Servo Motor Comparison

| Model | Type | Torque (N·m) | Speed (deg/s) | Weight (g) | Dimensions (mm) | Voltage (V) | Resolution (bits) | Price Range |
|-------|------|--------------|---------------|------------|-----------------|-------------|-------------------|-------------|
| Dynamixel AX-12A | Smart Servo | 1.5 | 378 | 53.5 | 32×50×38 | 10-12.6 | 10 | $40-50 |
| Dynamixel XL430-W250 | Smart Servo | 2.5 | 108 | 76 | 36×50×45 | 10-12.6 | 12 | $80-90 |
| Dynamixel XH430-V350 | Smart Servo | 3.5 | 108 | 78 | 36×50×45 | 10-12.6 | 12 | $120-130 |
| Dynamixel XM430-W350 | Smart Servo | 3.5 | 108 | 78 | 36×50×45 | 10-12.6 | 12 | $100-110 |
| Dynamixel XH430-W350 | Smart Servo | 3.5 | 108 | 78 | 36×50×45 | 10-12.6 | 12 | $110-120 |
| Herkulex DRS-0101 | Smart Servo | 1.2 | 360 | 54 | 32×50×38 | 10-12.6 | 12 | $70-80 |
| Herkulex DRS-0201 | Smart Servo | 2.0 | 360 | 76 | 36×50×45 | 10-12.6 | 12 | $100-110 |

### High-Torque Actuators

| Model | Type | Torque (N·m) | Continuous Torque (N·m) | Weight (kg) | Gear Ratio | Encoder Resolution | Price Range |
|-------|------|--------------|------------------------|-------------|------------|-------------------|-------------|
| Trossen AX-18A | High Torque Servo | 1.8 | 1.2 | 0.07 | 256:1 | 10-bit | $60-70 |
| Trossen RX-28 | High Torque Servo | 2.5 | 1.8 | 0.10 | 256:1 | 10-bit | $100-120 |
| Trossen RX-64 | High Torque Servo | 6.0 | 4.0 | 0.18 | 256:1 | 10-bit | $200-250 |
| Robotis DYNAMIXEL Pro L54-30-S500-R | Pro Servo | 30 | 20 | 0.74 | Variable | 12-bit | $400-500 |
| Robotis DYNAMIXEL Pro L54-50-S500-R | Pro Servo | 50 | 33 | 0.78 | Variable | 12-bit | $500-600 |
| Robotis DYNAMIXEL Pro M54-40-S260-R | Pro Servo | 40 | 26 | 0.92 | Variable | 12-bit | $600-700 |
| Robotis DYNAMIXEL Pro M54-60-S260-R | Pro Servo | 60 | 39 | 0.96 | Variable | 12-bit | $700-800 |

## Computing Platform Specifications

### NVIDIA Jetson Series

| Model | GPU | CPU | RAM | Storage | Power (W) | Temp Range (°C) | Price Range |
|-------|-----|-----|-----|---------|-----------|------------------|-------------|
| Jetson Nano | 128-core Maxwell | Quad-core ARM A57 | 4GB LPDDR4 | 16GB eMMC | 5-10 | -25 to 80 | $99-150 |
| Jetson Nano 2GB | 128-core Maxwell | Quad-core ARM A57 | 2GB LPDDR4 | 16GB eMMC | 5-10 | -25 to 80 | $89-100 |
| Jetson TX2 | 256-core Pascal | Dual Denver 2 + Quad ARM A57 | 8GB LPDDR4 | 32GB eMMC | 7-15 | -25 to 80 | $300-400 |
| Jetson Xavier NX | 384-core Volta | Hexa-core ARM Carmel | 8GB LPDDR4x | 16GB eMMC | 10-15 | -25 to 80 | $399-450 |
| Jetson AGX Xavier | 512-core Volta | Hexa-core ARM Carmel | 32GB LPDDR4x | 32GB eMMC | 10-30 | -25 to 80 | $1,299-1,500 |
| Jetson Orin Nano | 1024-core Ada | Quad-core ARM Cortex-A78AE | 4GB/8GB LPDDR5 | 16GB eMMC | 7-15 | -25 to 80 | $99-150 |
| Jetson Orin NX | 2048-core Ada | Hexa-core ARM Cortex-A78AE | 8GB/16GB LPDDR5 | 16GB eMMC | 15-25 | -25 to 80 | $399-599 |

### Alternative Computing Platforms

| Platform | GPU | CPU | RAM | Storage | Power (W) | Use Case | Price Range |
|----------|-----|-----|-----|---------|-----------|----------|-------------|
| Intel NUC 12 Pro | Intel Iris Xe | Intel i5/i7 | 8-64GB | 256GB-2TB SSD | 15-65 | Development, Simulation | $300-1,000 |
| Raspberry Pi 4B | VideoCore VI | Quad-core ARM Cortex-A72 | 2-8GB LPDDR4 | MicroSD, USB | 5-25 | Simple tasks, Learning | $75-100 |
| UP Board | Intel HD 505 | Quad-core Intel Atom | 2-8GB | 32-128GB eMMC | 12-20 | Compact computing | $150-300 |
| Odroid N2+ | Mali-G52 | Octa-core ARM Cortex-A73 | 4-8GB | 32-128GB eMMC | 10-20 | Budget option | $60-150 |

## Sensor Specifications

### IMU Sensors

| Model | Accelerometer | Gyroscope | Magnetometer | Interface | Power (mA) | Price Range |
|-------|---------------|-----------|--------------|-----------|------------|-------------|
| BNO055 | ±2/4/8/16g | ±2000°/s | 3D | I2C/SPI | 12.5 | $15-25 |
| MPU6050 | ±2/4/8/16g | ±250/500/1000/2000°/s | No | I2C | 3.6 | $3-8 |
| MPU9250 | ±2/4/8/16g | ±250/500/1000/2000°/s | 3D | I2C/SPI | 4.5 | $8-15 |
| LSM6DSOX | ±2/4/8/16g | ±125/250/500/1000/2000°/s | No | I2C/SPI | 0.95 | $5-12 |
| ICM-20689 | ±2/4/8/16g | ±250/500/1000/2000°/s | No | I2C/SPI | 3.25 | $10-20 |
| BMI160 | ±2/4/8/16g | ±125/250/500/1000/2000°/s | No | I2C/SPI | 0.96 | $8-15 |

### Vision Sensors

#### RGB-D Cameras

| Model | Resolution | FPS | Depth Range | Depth Accuracy | Interface | Price Range |
|-------|------------|-----|-------------|----------------|-----------|-------------|
| Intel RealSense D435 | 1280×720 | 30 | 0.3-10m | ±2% | USB 3.0 | $75-100 |
| Intel RealSense D435i | 1280×720 | 30 | 0.3-10m | ±2% | USB 3.0 (with IMU) | $100-150 |
| Intel RealSense D455 | 1280×720 | 30 | 0.2-9m | ±1% | USB 3.0 | $350-400 |
| Azure Kinect DK | 2048×1536 | 30 | 0.25-3m | ±2mm | USB-C | $399-450 |
| Stereolabs ZED | 2208×1242 | 15-60 | 0.5-20m | Variable | USB 3.0 | $450-600 |
| Stereolabs ZED Mini | 1080p | 60 | 0.5-20m | Variable | USB 3.0 | $400-450 |

#### LiDAR Sensors

| Model | Range (m) | Accuracy (cm) | FOV (H×V) | Resolution | Interface | Price Range |
|-------|-----------|---------------|------------|------------|-----------|-------------|
| Hokuyo URG-04LX-UG01 | 0.06-4.0 | 1.0 | 240°×180° | 682 points | Ethernet/RS485 | $1,500-2,000 |
| Hokuyo UTM-30LX-EW | 0.1-30.0 | 3.0 | 270°×1° | 1081 points | Ethernet | $3,500-4,000 |
| Velodyne Puck | 0.1-100.0 | 2.0 | 360°×30° | 428,800 pts/sec | Ethernet | $8,000-10,000 |
| Velodyne VLP-16 | 0.2-100.0 | 3.0 | 360°×30° | 300,000 pts/sec | Ethernet | $8,000-9,000 |
| Livox Mid-360 | 0.2-200.0 | 2.0 | 360°×98.9° | 450,000 pts/sec | Ethernet | $12,000-15,000 |
| Slamtec RPLIDAR A2 | 0.2-12.0 | 1.5 | 360°×360° | 2000 pts/sec | USB | $300-400 |

### Force/Torque Sensors

| Model | Axes | Max Force (N) | Max Torque (Nm) | Resolution | Interface | Price Range |
|-------|------|---------------|-----------------|------------|-----------|-------------|
| ATI Mini58 | 6-axis | 440 | 10 | <0.05% | USB/RS232 | $8,000-12,000 |
| Robotiq FT300 | 6-axis | 300 | 10 | <1% | Ethernet/CAN | $5,000-7,000 |
| OMRON E5CC-FTE1-000 | 6-axis | 500 | 50 | <0.5% | EtherCAT | $10,000-15,000 |
| SCHUNK MVTIP-100-6A | 6-axis | 100 | 10 | <0.1% | CAN | $15,000-20,000 |

## Structural Components

### Frame Materials Properties

| Material | Density (g/cm³) | Tensile Strength (MPa) | Young's Modulus (GPa) | Cost Factor | Applications |
|----------|-----------------|------------------------|-----------------------|-------------|--------------|
| Carbon Fiber | 1.6-1.8 | 3000-7000 | 200-400 | High | Limbs, Torso |
| Aluminum 6061 | 2.7 | 290 | 69 | Medium | Joints, Mounts |
| Aluminum 7075 | 2.8 | 570 | 72 | High | High-stress joints |
| Steel | 7.8 | 400-2000 | 200 | Low | High-load applications |
| PLA (3D Print) | 1.24 | 50-70 | 3.5 | Low | Prototypes, Covers |
| ABS (3D Print) | 1.05 | 40-60 | 2.5 | Low | Prototypes, Housings |
| PETG (3D Print) | 1.38 | 60-80 | 3.0 | Medium | Functional parts |

### Common Fasteners for Robotics

| Type | Size | Material | Grade | Torque (N·m) | Typical Use |
|------|------|----------|-------|--------------|-------------|
| Socket Head Cap Screw | M3×8 | Stainless Steel | 12.9 | 1.3 | Sensor mounts |
| Socket Head Cap Screw | M4×12 | Stainless Steel | 12.9 | 2.5 | Joint assemblies |
| Socket Head Cap Screw | M5×16 | Stainless Steel | 12.9 | 5.0 | Structural joints |
| Socket Head Cap Screw | M6×20 | Stainless Steel | 12.9 | 10.0 | High-load joints |
| Button Head Cap Screw | M3×6 | Stainless Steel | 12.9 | 1.3 | Flush mounting |
| Flat Head Cap Screw | M4×10 | Stainless Steel | 12.9 | 2.5 | Countersunk joints |

## Power System Components

### Battery Specifications

| Type | Voltage (V) | Capacity (mAh) | C-Rating | Weight (g) | Dimensions (mm) | Cycle Life | Price Range |
|------|-------------|----------------|----------|------------|-----------------|------------|-------------|
| LiPo 3S 10000mAh | 11.1 | 10000 | 20C | 380 | 165×48×24 | 300-500 | $80-120 |
| LiPo 4S 5000mAh | 14.8 | 5000 | 25C | 320 | 150×35×22 | 300-500 | $60-90 |
| LiPo 3S 5000mAh | 11.1 | 5000 | 30C | 280 | 148×35×22 | 300-500 | $45-70 |
| LiFePO4 12V 20Ah | 12.8 | 20000 | 5C | 1200 | 180×170×75 | 2000-3000 | $200-300 |
| LiFePO4 24V 100Ah | 25.6 | 100000 | 1C | 6000 | 330×171×216 | 2000-3000 | $800-1200 |

### Voltage Regulators

| Model | Input Range (V) | Output (V) | Max Current (A) | Efficiency | Package | Price Range |
|-------|-----------------|------------|-----------------|------------|---------|-------------|
| LM2596 | 4.5-40 | 1.23-37 (adjustable) | 3 | 92% | TO-220 | $2-5 |
| XL4016 | 8-40 | 1.25-36 (adjustable) | 5 | 96% | TO-220 | $3-8 |
| MP1584 | 4.5-28 | 0.8-26 (adjustable) | 3 | 94% | SOT-223 | $2-4 |
| Pololu 5V 5A | 6-16 | 5.0 | 5 | 90% | DIP | $10-15 |
| Traco Power TEP 150-1212 | 9-18 | 12.0 | 6.3 | 88% | 2x4" | $40-60 |

## Communication Interfaces

### CAN Bus Components

| Component | Type | Baud Rate | Isolation | Price Range |
|-----------|------|-----------|-----------|-------------|
| MCP2515 | CAN Controller | 5K-1Mbps | No | $3-8 |
| TJA1050 | CAN Transceiver | Up to 1Mbps | No | $2-5 |
| Isolated CAN Module | Controller + Transceiver | Up to 1Mbps | Yes | $15-30 |
| CAN Bus Analyzer | Diagnostic Tool | Up to 1Mbps | N/A | $200-500 |

### Ethernet Components

| Component | Type | Speed | PoE | Price Range |
|-----------|------|-------|-----|-------------|
| W5500 | Ethernet Controller | 10/100Base-T | No | $8-15 |
| LAN8720A | Ethernet PHY | 10/100Base-T | No | $5-10 |
| ENC28J60 | Ethernet Controller | 10Base-T | No | $3-6 |
| Microchip LAN9514 | USB to Ethernet | 10/100Base-T | No | $15-25 |

## Assembly Tools and Equipment

### Precision Tools

| Tool | Type | Precision | Application | Price Range |
|------|------|-----------|-------------|-------------|
| Digital Calipers | Length Measurement | 0.01mm | Dimension verification | $15-50 |
| Digital Torque Wrench | Torque Application | 1% | Joint assembly | $50-200 |
| Soldering Station | Soldering | Temperature Control | Electronics assembly | $100-300 |
| Multimeter | Electrical Measurement | 0.5% | Circuit testing | $20-100 |
| Oscilloscope | Signal Analysis | 100MHz | Signal debugging | $300-1000 |

### 3D Printing Specifications (for custom parts)

| Printer | Technology | Build Volume | Layer Resolution | Materials | Price Range |
|---------|------------|--------------|------------------|-----------|-------------|
| Prusa MK3S | FFF/FDM | 250×210×210mm | 0.05-0.35mm | PLA, ABS, PETG, TPU | $750-900 |
| Ender 3 V2 | FFF/FDM | 220×220×250mm | 0.1-0.4mm | PLA, ABS, PETG | $200-300 |
| Formlabs Form 3 | SLA/LCD | 145×145×175mm | 0.025-0.3mm | Resins | $2,000-3,500 |
| Bambu Lab A1 mini | FFF/FDM | 180×180×180mm | 0.08-0.28mm | PLA, ABS, PETG | $300-400 |

## Environmental Specifications

### Operating Conditions

| Component | Operating Temp (°C) | Storage Temp (°C) | Humidity (%RH) | IP Rating |
|-----------|-------------------|------------------|----------------|-----------|
| Dynamixel Servos | -5 to +65 | -20 to +80 | 10-90% non-condensing | IPX4 |
| Jetson Modules | -10 to +80 | -20 to +80 | 5-95% non-condensing | None |
| IMU Sensors | -40 to +85 | -40 to +125 | 0-95% non-condensing | IPX0 |
| RGB-D Cameras | 0 to +40 | -20 to +60 | 20-80% non-condensing | IPX0 |
| LiPo Batteries | -20 to +60 | -20 to +45 | <85% | IPX0 |

## Component Selection Guidelines

### Torque Requirements by Joint Type

| Joint Location | Typical Torque Range (N·m) | Recommended Servo | Application |
|----------------|---------------------------|-------------------|-------------|
| Ankle (pitch) | 10-25 | Dynamixel Pro L54-30 | Balance, walking |
| Ankle (roll) | 5-15 | Dynamixel Pro L54-20 | Balance adjustment |
| Knee | 20-50 | Dynamixel Pro L54-50 | Support, movement |
| Hip (pitch) | 25-60 | Dynamixel Pro M54-60 | Support, movement |
| Hip (roll) | 15-40 | Dynamixel Pro M54-40 | Balance, movement |
| Hip (yaw) | 10-25 | Dynamixel Pro L54-30 | Turning |
| Shoulder (pitch) | 15-40 | Dynamixel Pro M54-40 | Arm movement |
| Shoulder (roll) | 10-30 | Dynamixel Pro L54-30 | Arm rotation |
| Elbow | 8-20 | Dynamixel Pro L54-20 | Forearm movement |
| Wrist (pitch) | 2-8 | Dynamixel XL430-W250 | Fine manipulation |
| Wrist (roll) | 2-6 | Dynamixel XL430-W250 | Tool orientation |

### Computing Requirements by Function

| Function | CPU Cores | RAM (GB) | GPU Capability | Recommended Platform |
|----------|-----------|----------|----------------|---------------------|
| Joint Control | 2-4 | 2-4 | Basic | Jetson Nano |
| Perception | 4-6 | 4-8 | GPU Acceleration | Jetson Xavier NX |
| Planning | 4-8 | 8-16 | GPU Acceleration | Jetson AGX Xavier |
| VLA Models | 6-8 | 16-32 | High-end GPU | Jetson AGX Orin |
| Full System | 8+ | 16+ | Multiple GPUs | Custom PC or Jetson AGX Orin |

This hardware specification guide provides the essential information needed to select appropriate components for humanoid robotics projects. The specifications should be used as a reference when designing and building humanoid robots, with consideration for the specific requirements of your application.