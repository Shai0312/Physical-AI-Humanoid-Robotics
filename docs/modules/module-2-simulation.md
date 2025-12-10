---
title: Gazebo Harmonic Setup
---

# Gazebo Harmonic Setup

Gazebo Harmonic is a powerful open-source robotics simulator that provides realistic physics simulation, high-quality graphics, and convenient programmatic interfaces. This chapter covers the setup and configuration of Gazebo Harmonic for humanoid robotics applications.

## Installing Gazebo Harmonic

### Prerequisites
Before installing Gazebo Harmonic, ensure you have ROS 2 Humble properly installed:

```bash
# Update package lists
sudo apt update

# Install Gazebo Harmonic
sudo apt install gazebo11 libgazebo11-dev

# Install ROS 2 Gazebo packages
sudo apt install ros-humble-gazebo-ros ros-humble-gazebo-plugins ros-humble-gazebo-ros-pkgs
```

### Verification
Test the installation by launching the Gazebo GUI:

```bash
gz sim -v 4
```

## Gazebo Harmonic Architecture

### Core Components
- **Gazebo Server (gzserver)**: Handles physics simulation and sensor processing
- **Gazebo Client (gzclient)**: Provides the graphical user interface
- **Gazebo Transport**: Inter-process communication system
- **Gazebo GUI**: Visualization and interaction interface

### Physics Engine
Gazebo Harmonic uses the Ignition Physics library, supporting multiple backends:
- **DART**: Good for articulated bodies and contact handling
- **ODE**: Fast and stable for basic simulations
- **Bullet**: Good balance of features and performance

## Setting Up Humanoid Robot Models

### URDF Integration
Gazebo works seamlessly with URDF (Unified Robot Description Format):

```xml
<!-- Example URDF snippet for humanoid -->
<robot name="humanoid_robot">
  <!-- Include Gazebo-specific plugins -->
  <gazebo>
    <plugin name="joint_state_publisher" filename="libgazebo_ros_joint_state_publisher.so">
      <update_rate>30</update_rate>
    </plugin>
  </gazebo>
</robot>
```

### Joint Control
Configure joint controllers for realistic humanoid movement:

```xml
<!-- Controller configuration -->
<gazebo>
  <plugin name="position_controllers" filename="libgazebo_ros_control.so">
    <robotNamespace>/humanoid</robotNamespace>
  </plugin>
</gazebo>
```

## Environment Configuration

### World Files
Create custom environments using SDF (Simulation Description Format):

```xml
<sdf version="1.7">
  <world name="humanoid_world">
    <!-- Physics engine configuration -->
    <physics type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
      <real_time_update_rate>1000</real_time_update_rate>
    </physics>

    <!-- Include your humanoid robot -->
    <include>
      <uri>model://humanoid_robot</uri>
      <pose>0 0 1.0 0 0 0</pose>
    </include>
  </world>
</sdf>
```

### Sensor Configuration
Configure sensors for humanoid perception:

```xml
<!-- IMU sensor for balance -->
<sensor name="imu_sensor" type="imu">
  <always_on>true</always_on>
  <update_rate>100</update_rate>
  <topic>__default_topic__</topic>
  <visualize>true</visualize>
</sensor>
```

## Launching Simulations

### Basic Launch
```bash
# Launch Gazebo with a custom world
gz sim -r -v 4 /path/to/world.sdf
```

### With ROS 2 Integration
```bash
# Launch with ROS 2 bridge
ros2 launch gazebo_ros empty_world.launch.py world:=/path/to/your/world.sdf
```

## Troubleshooting Common Issues

### Performance Issues
- Reduce physics update rate for complex models
- Simplify collision meshes
- Use lower-resolution textures
- Close unnecessary GUI components

### Physics Instability
- Adjust solver parameters (step size, iterations)
- Verify joint limits and dynamics parameters
- Check for model penetration at startup
- Validate mass and inertia properties

## Best Practices

1. **Model Optimization**: Simplify collision meshes while maintaining accuracy
2. **Physics Tuning**: Match simulation parameters to real-world behavior
3. **Resource Management**: Monitor CPU/GPU usage during simulation
4. **Validation**: Regularly compare simulation to physical robot behavior
5. **Documentation**: Maintain clear descriptions of simulation parameters

## Next Steps

In the next section, we'll explore Isaac Sim 2024.2, which offers advanced graphics and physics capabilities for more complex humanoid robotics applications.