---
title: Installation Guides
---

# Installation Guides

This appendix provides detailed installation guides for the software and hardware components required for the humanoid robotics projects covered in this book.

## System Requirements

### Hardware Requirements
- **CPU**: Multi-core processor (Intel i7-10700K or AMD Ryzen 7 5800X or equivalent)
- **RAM**: 32GB minimum, 64GB recommended
- **GPU**: NVIDIA RTX 4080/4090 or equivalent (CUDA-compatible with 16GB+ VRAM)
- **Storage**: 1TB+ SSD storage for models and datasets
- **Network**: Gigabit Ethernet for communication with hardware

### Operating System
- **Primary**: Ubuntu 22.04 LTS (recommended for compatibility)
- **Alternative**: Ubuntu 20.04 LTS (with potential compatibility issues)
- **Virtualization**: VM with GPU passthrough possible but not recommended for performance-critical applications

## ROS 2 Humble Installation

### Prerequisites
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install software-properties-common curl gnupg lsb-release
```

### ROS 2 Repository Setup
```bash
# Add ROS 2 GPG key
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# Add ROS 2 repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# Update package list
sudo apt update
```

### ROS 2 Installation
```bash
# Install ROS 2 Humble Desktop
sudo apt install ros-humble-desktop

# Install additional ROS 2 packages
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
```

### Environment Setup
```bash
# Source ROS 2 environment
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Initialize rosdep
sudo rosdep init
rosdep update
```

## Simulation Environment Installation

### Gazebo Harmonic Setup
```bash
# Install Gazebo Harmonic
sudo apt install gazebo11 libgazebo11-dev

# Install ROS 2 Gazebo packages
sudo apt install ros-humble-gazebo-ros ros-humble-gazebo-plugins ros-humble-gazebo-ros-pkgs

# Verify installation
gz sim --version
```

### Isaac Sim 2024.2 Installation

#### Prerequisites
- NVIDIA RTX 4080/4090 or equivalent GPU
- NVIDIA driver version 535 or newer
- CUDA 12.0 or newer

#### Installation Steps
```bash
# Download Isaac Sim from NVIDIA Developer website
# Follow NVIDIA's installation guide for Ubuntu 22.04

# Verify CUDA installation
nvidia-smi
nvcc --version

# Install Isaac Sim dependencies
sudo apt install python3-pip python3-dev python3-venv
```

## Python Environment Setup

### Virtual Environment Creation
```bash
# Create virtual environment
python3 -m venv humanoid_robotics_env

# Activate virtual environment
source humanoid_robotics_env/bin/activate

# Upgrade pip
pip install --upgrade pip
```

### Core Dependencies
```bash
# Install PyTorch with CUDA support
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Install robotics libraries
pip install numpy scipy matplotlib pandas jupyter

# Install ROS 2 Python interfaces
pip install ros-numpy transforms3d

# Install computer vision libraries
pip install opencv-python open3d

# Install machine learning libraries
pip install scikit-learn tensorboard

# Install robotics-specific libraries
pip install pybullet transforms3d
```

### Vision-Language-Action Model Dependencies
```bash
# Install OpenVLA dependencies
pip install openvla
pip install transformers datasets accelerate

# Install additional AI libraries
pip install torch-geometric
pip install stable-baselines3[extra]
pip install gymnasium[box2d]
```

## Development Tools Installation

### Version Control
```bash
# Install Git
sudo apt install git

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Code Editors and IDEs
```bash
# Install VS Code
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code

# Install ROS 2 VS Code extension
code --install-extension ms-iot.vscode-ros
```

### Build Tools
```bash
# Install CMake
sudo apt install cmake

# Install build essentials
sudo apt install build-essential

# Install additional build tools
sudo apt install autoconf automake libtool pkg-config
```

## Hardware Interface Libraries

### Dynamixel SDK
```bash
# Install Dynamixel SDK for servo control
git clone https://github.com/ROBOTIS-GIT/DynamixelSDK.git
cd DynamixelSDK
cd python
python setup.py install

# Install Python wrapper
pip install dynamixel-sdk
```

### CAN Bus Interface
```bash
# Install CAN utilities
sudo apt install can-utils

# Install Python CAN interface
pip install python-can
```

## Testing and Validation Tools

### Unit Testing Framework
```bash
# Install pytest for testing
pip install pytest pytest-cov

# Install additional testing tools
pip install hypothesis  # Property-based testing
```

### Performance Monitoring
```bash
# Install system monitoring tools
sudo apt install htop iotop nethogs

# Install Python profiling tools
pip install psutil memory-profiler line-profiler
```

## Network Configuration

### Static IP Setup (for hardware communication)
```bash
# Edit netplan configuration
sudo nano /etc/netplan/01-network-manager-all.yaml

# Add static IP configuration:
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:  # Replace with your interface name
      dhcp4: no
      addresses:
        - 192.168.1.10/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

### Apply Network Configuration
```bash
# Apply netplan configuration
sudo netplan apply

# Verify configuration
ip addr show
```

## Troubleshooting Common Installation Issues

### CUDA Installation Issues
```bash
# Check CUDA installation
nvidia-smi
nvcc --version

# If CUDA not found, install NVIDIA drivers and CUDA toolkit
sudo apt install nvidia-driver-535 nvidia-utils-535
sudo apt install nvidia-cuda-toolkit
```

### ROS 2 Import Errors
```bash
# Source ROS 2 environment in current terminal
source /opt/ros/humble/setup.bash

# Add to bashrc for permanent sourcing
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

### Permission Issues with Hardware
```bash
# Add user to dialout group for serial communication
sudo usermod -a -G dialout $USER

# Add user to video group for camera access
sudo usermod -a -G video $USER

# Log out and log back in for changes to take effect
```

### Python Package Conflicts
```bash
# Create isolated virtual environment
python3 -m venv humanoid_env
source humanoid_env/bin/activate

# Install packages in isolated environment
pip install -r requirements.txt
```

## Verification of Installation

### Basic System Check
```bash
# Check ROS 2 installation
ros2 --version

# Check Python environment
python3 -c "import torch; print(f'PyTorch: {torch.__version__}')"
python3 -c "import cv2; print(f'OpenCV: {cv2.__version__}')"

# Check GPU availability
python3 -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"
```

### Hardware Interface Test
```bash
# Test serial communication
python3 -c "import serial; print('Serial communication available')"

# Test camera access
python3 -c "import cv2; cap = cv2.VideoCapture(0); print(f'Camera available: {cap.isOpened()}'); cap.release()"
```

### Run Basic ROS 2 Test
```bash
# Source ROS 2 environment
source /opt/ros/humble/setup.bash

# Run simple publisher/subscriber test
ros2 run demo_nodes_cpp talker &
ros2 run demo_nodes_py listener
```

## Next Steps

After completing this installation guide, you should have a fully configured development environment for humanoid robotics development. The next step is to verify your installation by running the example projects provided in the repository and then proceeding with the calibration and testing procedures outlined in the hardware chapters.