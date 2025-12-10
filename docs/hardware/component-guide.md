---
title: Component Selection Guide
---

# Component Selection Guide

This chapter provides comprehensive guidance on selecting components for humanoid robotics projects, covering actuators, sensors, computing platforms, and structural elements.

## Actuator Selection

### Servo Motors vs. Brushless Motors
Choosing the right actuator technology for humanoid joints:

#### Servo Motors
**Advantages:**
- Integrated control electronics
- Precise position control
- Easy integration with ROS
- Built-in feedback systems

**Disadvantages:**
- Limited torque-to-weight ratio
- Potential for overheating under continuous load
- Higher cost for high-performance units

```python
# Example servo control interface
class ServoController:
    def __init__(self, servo_id, port='/dev/ttyUSB0'):
        self.servo_id = servo_id
        self.port = port
        self.dxl = Dynamixel(port)

    def set_position(self, position):
        """Set servo to desired position"""
        self.dxl.set_position(self.servo_id, position)

    def set_torque_limit(self, limit):
        """Set torque limit for safety"""
        self.dxl.set_torque_limit(self.servo_id, limit)
```

#### Brushless Motors with Gearboxes
**Advantages:**
- Higher torque-to-weight ratio
- Better thermal performance
- More efficient for high-torque applications
- Better for dynamic movements

**Disadvantages:**
- Requires more complex control electronics
- Need external position sensors
- More complex integration

### Popular Actuator Options

#### Dynamixel Servos
- **AX/MX Series**: Good for lightweight applications
- **XL Series**: Lower cost, suitable for less demanding tasks
- **XH/XW Series**: High-performance options with advanced features
- **PRO Series**: Industrial-grade with high torque capacity

#### Custom Actuator Systems
For high-performance applications, consider custom actuator designs:

```python
class CustomActuator:
    def __init__(self, motor_type, gearbox_ratio, encoder_resolution):
        self.motor = self.initialize_motor(motor_type)
        self.gearbox_ratio = gearbox_ratio
        self.encoder = Encoder(encoder_resolution)
        self.driver = MotorDriver()

    def control_loop(self, target_position, target_velocity):
        """Implement position and velocity control"""
        current_pos = self.encoder.get_position()
        current_vel = self.encoder.get_velocity()

        # Compute control commands
        pos_error = target_position - current_pos
        vel_error = target_velocity - current_vel

        control_effort = (self.kp * pos_error +
                         self.kd * vel_error)

        self.driver.set_current(control_effort)
```

## Computing Platform Selection

### On-Board Computing Requirements
Humanoid robots require powerful computing platforms for real-time control and AI processing:

#### NVIDIA Jetson Series
- **Jetson Orin Nano**: Recommended as primary platform
  - 1024-core NVIDIA Ampere GPU
  - 8GB LPDDR5 memory
  - 40-pin GPIO header for sensor integration
  - Power-efficient for embedded applications

- **Jetson Orin NX**: Higher performance option
  - 2048-core NVIDIA Ampere GPU
  - Up to 16GB LPDDR5 memory
  - Better for complex VLA models

#### Alternative Platforms
- **Intel NUC**: Good for development and simulation
- **Custom PC**: For maximum performance in research settings
- **Cloud Integration**: For offloading heavy computation

### Computing Architecture
```python
class ComputingArchitecture:
    def __init__(self):
        self.low_level_controller = RealTimeController()
        self.high_level_planner = HighLevelPlanner()
        self.perception_system = PerceptionSystem()
        self.ai_processor = AIProcessor()

    def setup_pipeline(self):
        """Set up computing pipeline for humanoid control"""
        # Low-level control (1-10kHz)
        self.low_level_controller.set_frequency(1000)

        # High-level planning (10-100Hz)
        self.high_level_planner.set_frequency(100)

        # Perception processing (30-60Hz)
        self.perception_system.set_frequency(60)

        # AI processing (1-10Hz)
        self.ai_processor.set_frequency(10)
```

## Sensor Selection

### Inertial Measurement Units (IMUs)
Critical for balance and orientation sensing:

#### Key Specifications
- **Gyro bias stability**: <10 °/s for quality units
- **Accelerometer noise**: <100 μg for precision applications
- **Update rate**: 100-1000 Hz
- **Communication**: I2C, SPI, or UART

```python
class IMUInterface:
    def __init__(self, sensor_type='bno055'):
        self.sensor = self.initialize_sensor(sensor_type)
        self.calibration_data = None

    def get_orientation(self):
        """Get robot's orientation"""
        raw_data = self.sensor.read()
        orientation = self.process_orientation(raw_data)
        return self.apply_calibration(orientation)

    def calibrate(self):
        """Calibrate IMU for accurate measurements"""
        # Collect calibration data
        # Apply calibration offsets
        pass
```

### Vision Sensors
For perception and navigation:

#### RGB-D Cameras
- **Intel RealSense D400 series**: Excellent depth accuracy
- **Azure Kinect**: Good for indoor applications
- **StereoLabs ZED**: Better outdoor performance

#### LiDAR Sensors
- **Velodyne Puck**: 360° coverage, good for navigation
- **Hokuyo UTM-30LX**: 2D LiDAR, cost-effective
- **Livox Mid-360**: Solid-state, good for dynamic environments

### Force/Torque Sensors
For grasp control and contact detection:

```python
class ForceTorqueSensor:
    def __init__(self, sensor_type='atida'):
        self.sensor = self.initialize_sensor(sensor_type)
        self.calibration_matrix = self.load_calibration_matrix()

    def get_wrench(self):
        """Get 6-axis force/torque measurements"""
        raw_readings = self.sensor.read_raw()
        wrench = self.calibration_matrix @ raw_readings
        return wrench
```

## Structural Components

### Frame Materials
Selecting appropriate materials for the robot frame:

#### Carbon Fiber
- **Advantages**: High strength-to-weight ratio, stiffness
- **Applications**: Limbs, torso structure
- **Considerations**: Higher cost, requires special tooling

#### Aluminum
- **Advantages**: Good strength, machinable, cost-effective
- **Applications**: Joint mounts, structural components
- **Considerations**: Heavier than carbon fiber

#### 3D Printed Components
- **Advantages**: Custom shapes, rapid prototyping
- **Applications**: Sensor mounts, covers, brackets
- **Considerations**: Limited strength, material properties vary

### Joint Design Considerations
```python
class JointDesign:
    def __init__(self, joint_type, actuator, gearbox_ratio):
        self.joint_type = joint_type  # revolute, prismatic, spherical
        self.actuator = actuator
        self.gearbox_ratio = gearbox_ratio
        self.torque_capacity = self.calculate_torque_capacity()

    def calculate_torque_capacity(self):
        """Calculate maximum torque capacity of joint"""
        motor_torque = self.actuator.max_torque
        gearbox_efficiency = 0.9  # Typical efficiency
        safety_factor = 0.8  # For dynamic loads

        return motor_torque * self.gearbox_ratio * gearbox_efficiency * safety_factor
```

## Power System Design

### Battery Selection
Critical for mobile humanoid operation:

#### Lithium Polymer (LiPo) Batteries
- **Voltage**: 11.1V (3S) or 14.8V (4S) common
- **Capacity**: 5000-10000 mAh typical
- **Discharge rate**: 20C-30C for high-power applications
- **Safety**: Requires protection circuits

#### Power Distribution
```python
class PowerSystem:
    def __init__(self):
        self.battery = Battery(11.1, 10000)  # 11.1V, 10000mAh
        self.voltage_regulators = self.setup_regulators()
        self.power_monitor = PowerMonitor()

    def setup_regulators(self):
        """Set up voltage regulation for different components"""
        regulators = {
            'main_computing': VoltageRegulator(11.1, 19.0, 10.0),  # 10A supply
            'actuators': VoltageRegulator(11.1, 12.0, 20.0),       # 20A supply
            'sensors': VoltageRegulator(11.1, 5.0, 5.0),          # 5A supply
        }
        return regulators

    def estimate_runtime(self, power_draw):
        """Estimate battery runtime based on power consumption"""
        available_capacity = self.battery.capacity * 0.8  # 80% usable
        runtime_hours = (available_capacity / 1000) / power_draw  # Convert mAh to Ah
        return runtime_hours
```

## Communication Systems

### Internal Communication
Connecting various subsystems:

#### CAN Bus
- **Advantages**: Robust, real-time capable, good for distributed systems
- **Applications**: Motor control, sensor networks
- **Data rate**: Up to 1 Mbps

#### Ethernet
- **Advantages**: High bandwidth, standard protocols
- **Applications**: Vision systems, high-bandwidth sensors
- **Data rate**: 100 Mbps to 1 Gbps

```python
class CommunicationSystem:
    def __init__(self):
        self.can_bus = CANBus()
        self.ethernet = EthernetInterface()
        self.wifi = WiFiInterface()

    def setup_network(self):
        """Set up communication network for humanoid"""
        # Configure CAN for real-time control
        self.can_bus.configure(1000000)  # 1 Mbps

        # Configure Ethernet for high-bandwidth data
        self.ethernet.configure('192.168.1.10', '255.255.255.0')

        # Configure WiFi for remote monitoring
        self.wifi.configure('humanoid_net', 'password')
```

## Component Integration Checklist

### Pre-Purchase Considerations
- [ ] Torque requirements analysis
- [ ] Power budget calculation
- [ ] Weight distribution planning
- [ ] Communication protocol compatibility
- [ ] Environmental requirements (temperature, humidity)
- [ ] Maintenance and replacement availability
- [ ] Integration complexity assessment

### Post-Purchase Verification
- [ ] Component specifications match requirements
- [ ] Form factor compatibility
- [ ] Software driver availability
- [ ] Documentation quality
- [ ] Community support level

## Cost Optimization Strategies

### Budget Allocation
Typical humanoid robot budget distribution:
- **Actuators**: 40-50% of total budget
- **Computing**: 15-20%
- **Sensors**: 10-15%
- **Structural components**: 10-15%
- **Electronics**: 10-15%
- **Development tools**: 5-10%

### Cost Reduction Techniques
- Use off-the-shelf components where possible
- Consider refurbished or academic discount options
- Buy in bulk for multiple robots
- Implement modular designs for easier maintenance
- Choose components with good upgrade paths

## Vendor Selection Criteria

### Key Factors
1. **Technical Support**: Quality and availability of support
2. **Documentation**: Completeness of technical documentation
3. **Community**: Active user community and resources
4. **Reliability**: Track record and quality reputation
5. **Delivery**: Consistent delivery schedules
6. **Pricing**: Competitive and stable pricing

## Next Steps

In the next section, we'll cover the assembly and wiring procedures for connecting all these components into a functional humanoid robot system.