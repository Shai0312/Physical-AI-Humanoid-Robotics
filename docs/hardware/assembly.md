---
title: Assembly & Wiring
---

# Assembly & Wiring

This chapter provides detailed instructions for assembling a humanoid robot from components, including wiring diagrams, assembly procedures, and safety considerations.

## Pre-Assembly Planning

### Workspace Setup
Create a suitable workspace for humanoid assembly:

- **Clean, flat surface**: Minimum 6x4 feet of workspace
- **Anti-static protection**: ESD-safe mat and wrist strap
- **Proper lighting**: Good illumination for detailed work
- **Tool organization**: Organized tool storage within reach
- **Component storage**: Static-safe containers for small parts

### Required Tools
Essential tools for humanoid assembly:

```bash
# Mechanical tools
- Precision screwdrivers (Phillips and flathead)
- Hex keys (Allen wrenches) - metric set
- Torx drivers (if needed for specific components)
- Wire strippers and crimpers
- Soldering iron (temperature controlled)
- Digital multimeter
- Calipers for measurements

# Software tools
- USB-to-serial adapters
- Computer with ROS 2 Humble installed
- Component-specific configuration software
```

## Structural Assembly

### Torso Assembly
Begin with the central structure:

```python
class TorsoAssembly:
    def __init__(self):
        self.components = {
            'main_frame': None,
            'battery_mount': None,
            'computing_mount': None,
            'main_controller': None
        }

    def assemble_torso(self):
        """Step-by-step torso assembly procedure"""
        print("Step 1: Install main frame components")
        self.install_main_frame()

        print("Step 2: Mount battery pack")
        self.mount_battery()

        print("Step 3: Install computing platform")
        self.mount_computing_platform()

        print("Step 4: Install main controller")
        self.mount_main_controller()

        print("Step 5: Verify structural integrity")
        self.verify_structural_integrity()

    def install_main_frame(self):
        """Install the main structural frame"""
        # 1. Verify all frame pieces match the assembly diagram
        # 2. Apply thread locker to bolts if specified
        # 3. Torque bolts to manufacturer specifications
        # 4. Check alignment before final tightening
        pass
```

### Limb Assembly
Assembling arms and legs with proper joint integration:

```python
class LimbAssembly:
    def __init__(self, limb_type):  # 'arm' or 'leg'
        self.limb_type = limb_type
        self.joints = []
        self.actuators = []

    def assemble_limb(self):
        """Assemble limb with all joints and actuators"""
        # Install actuators in each joint
        for joint_idx, joint_config in enumerate(self.get_joint_configurations()):
            self.install_actuator(joint_idx, joint_config)
            self.connect_joint_wiring(joint_idx)
            self.test_joint_range(joint_idx)

        # Verify limb structural integrity
        self.verify_limb_assembly()

    def install_actuator(self, joint_idx, config):
        """Install actuator in specified joint"""
        # 1. Verify actuator matches joint specifications
        # 2. Install mounting hardware with proper torque
        # 3. Verify actuator alignment with joint axis
        # 4. Secure all cables to prevent interference
        pass
```

## Wiring and Electrical Connections

### Power Distribution System
Implementing a safe and efficient power system:

```python
class PowerDistribution:
    def __init__(self):
        self.main_battery = None
        self.power_rails = {}
        self.fuses = {}
        self.power_monitor = None

    def wire_power_system(self):
        """Wire the complete power distribution system"""
        # Install main battery with proper securing
        self.install_battery()

        # Wire main power distribution
        self.create_main_power_rail()

        # Install individual power rails for subsystems
        self.create_subsystem_power_rails()

        # Install fuses and protection devices
        self.install_protection_devices()

        # Connect power monitoring
        self.connect_power_monitoring()

    def create_main_power_rail(self):
        """Create main power distribution rail"""
        # Use appropriately sized wire (typically 12-14 AWG for main rail)
        # Install bus bars for distribution points
        # Add main fuse (typically 30-50A for humanoid)
        # Install main power switch
        # Add power indicator LEDs
        pass

    def install_protection_devices(self):
        """Install fuses and circuit protection"""
        # Main battery protection: 30A slow-blow fuse
        # Computing system: 10A fast-blow fuse
        # Actuator systems: 5A per joint (or grouped by limb)
        # Sensor systems: 2A for all sensors
        pass
```

### Communication Wiring
Setting up communication networks:

```python
class CommunicationWiring:
    def __init__(self):
        self.can_network = None
        self.ethernet_network = None
        self.i2c_network = None

    def wire_communication_systems(self):
        """Wire all communication networks"""
        # CAN bus network
        self.wire_can_network()

        # Ethernet network
        self.wire_ethernet_network()

        # I2C network for sensors
        self.wire_i2c_network()

        # Verify all networks function properly
        self.test_networks()

    def wire_can_network(self):
        """Wire CAN bus network for real-time control"""
        # Use twisted pair cables for CAN_H and CAN_L
        # Install 120Ω termination resistors at network ends
        # Keep stub lengths short (< 30cm)
        # Route away from high-current cables to minimize interference
        pass

    def wire_ethernet_network(self):
        """Wire Ethernet network for high-bandwidth data"""
        # Use CAT6 or better cable
        # Implement proper grounding
        # Keep away from sources of EMI
        # Plan for future expansion
        pass
```

## Safety Systems Installation

### Emergency Stop System
Critical safety feature for humanoid operation:

```python
class SafetySystem:
    def __init__(self):
        self.emergency_stop = None
        self.safety_monitor = None
        self.interlocks = []

    def install_safety_systems(self):
        """Install all safety systems"""
        # Install emergency stop buttons in accessible locations
        self.install_emergency_stops()

        # Install safety monitoring system
        self.install_safety_monitor()

        # Set up safety interlocks
        self.setup_interlocks()

        # Test safety system functionality
        self.test_safety_systems()

    def install_emergency_stops(self):
        """Install emergency stop buttons"""
        # Install master E-stop button on robot
        # Install remote E-stop capability
        # Wire to cut power to all actuators immediately
        # Use mushroom-style buttons with key release
        # Ensure E-stop overrides all other commands
        pass
```

## Component Integration

### Computing Platform Installation
Installing and connecting the main computing system:

```python
class ComputingInstallation:
    def __init__(self):
        self.computing_platform = None
        self.mounting_system = None
        self.thermal_management = None

    def install_computing_platform(self):
        """Install and connect main computing platform"""
        # Mount computing platform with vibration isolation
        self.mount_computing_platform()

        # Install thermal management system
        self.setup_cooling()

        # Connect all required interfaces
        self.connect_interfaces()

        # Verify computing platform functionality
        self.test_computing_platform()

    def mount_computing_platform(self):
        """Mount computing platform safely"""
        # Use vibration-dampening mounting materials
        # Ensure adequate ventilation space
        # Secure with appropriate fasteners
        # Plan for easy access for maintenance
        pass

    def connect_interfaces(self):
        """Connect all computing interfaces"""
        # Power connection with proper gauge wire
        # CAN bus connection for actuator control
        # Ethernet for high-bandwidth sensors
        # USB for debugging and configuration
        # Serial for IMU and other sensors
        pass
```

### Sensor Integration
Installing and wiring various sensors:

```python
class SensorIntegration:
    def __init__(self):
        self.imu = None
        self.cameras = []
        self.force_sensors = []
        self.encoders = []

    def install_sensors(self):
        """Install and connect all sensors"""
        # Install IMU in robot's center of mass
        self.install_imu()

        # Install vision sensors
        self.install_cameras()

        # Install force/torque sensors
        self.install_force_sensors()

        # Connect joint encoders
        self.connect_encoders()

        # Verify all sensor functionality
        self.test_sensors()

    def install_imu(self):
        """Install IMU in optimal location"""
        # Mount in robot's approximate center of mass
        # Ensure rigid mounting to minimize vibration
        # Orient according to robot coordinate frame
        # Protect from electromagnetic interference
        pass
```

## Wiring Best Practices

### Cable Management
Proper cable management for reliability:

```python
class CableManagement:
    def __init__(self):
        self.harnesses = []
        self.clamps = []
        self.protection = []

    def implement_cable_management(self):
        """Implement proper cable management"""
        # Use cable harnesses for organized routing
        self.install_harnesses()

        # Install strain relief at connection points
        self.install_strain_relief()

        # Protect cables from mechanical damage
        self.install_protection()

        # Allow for joint movement without cable stress
        self.design_for_movement()

    def install_harnesses(self):
        """Install cable harnesses"""
        # Group related cables together
        # Use appropriate size harnesses
        # Leave adequate space for heat dissipation
        # Plan routes to minimize interference
        pass
```

### Grounding and Shielding
Essential for electromagnetic compatibility:

```python
class GroundingSystem:
    def __init__(self):
        self.ground_plane = None
        self.shield_connections = []

    def implement_grounding(self):
        """Implement proper grounding system"""
        # Create single-point ground reference
        self.create_ground_reference()

        # Connect all equipment grounds
        self.connect_equipment_grounds()

        # Implement cable shielding
        self.connect_shields()

        # Verify ground integrity
        self.test_grounding()

    def create_ground_reference(self):
        """Create single-point ground reference"""
        # Establish main ground point near power entry
        # Connect all subsystem grounds to this point
        # Avoid ground loops
        # Use appropriate gauge wire for ground conductors
        pass
```

## Assembly Verification

### Pre-Power-On Checklist
Critical safety checks before applying power:

```python
class PrePowerChecklist:
    def __init__(self):
        self.checklist_items = [
            "Verify all connections are secure",
            "Check for short circuits with multimeter",
            "Confirm proper polarity on all connections",
            "Verify cable routing doesn't interfere with joints",
            "Check that emergency stops are functional",
            "Confirm all components are rated for applied voltages"
        ]

    def run_checklist(self):
        """Run pre-power-on checklist"""
        print("=== PRE-POWER-ON CHECKLIST ===")
        all_passed = True

        for item in self.checklist_items:
            print(f"Checking: {item}")
            result = self.verify_item(item)
            if not result:
                print(f"  FAILED: {item}")
                all_passed = False
            else:
                print(f"  PASSED: {item}")

        if all_passed:
            print("\nAll checks passed. Power-on may proceed with caution.")
        else:
            print("\nCritical failures detected. Do not power on until issues are resolved.")

        return all_passed

    def verify_item(self, item):
        """Verify specific checklist item"""
        # Implementation depends on specific check
        pass
```

### Initial Power-On Procedure
Safe procedure for first power application:

```python
class InitialPowerOn:
    def __init__(self):
        self.power_supply = PowerSupply()

    def safe_power_on(self):
        """Perform safe initial power-on"""
        print("Starting safe power-on procedure...")

        # 1. Apply power at reduced voltage initially
        self.power_supply.set_voltage(0)
        self.power_supply.set_current_limit(1.0)  # Start with low current limit

        # 2. Gradually increase voltage while monitoring current
        for voltage_step in [3.3, 5.0, 12.0, self.nominal_voltage]:
            self.power_supply.set_voltage(voltage_step)
            time.sleep(0.5)  # Allow for stabilization
            current_draw = self.power_supply.get_current()
            print(f"Voltage: {voltage_step}V, Current: {current_draw}A")

            if current_draw > expected_current_range:
                print("ERROR: Excessive current draw detected!")
                self.power_supply.power_off()
                return False

        print("Power-on successful. All systems nominal.")
        return True
```

## Troubleshooting Common Assembly Issues

### Electrical Issues
Common electrical problems and solutions:

1. **Excessive Current Draw**
   - Check for short circuits
   - Verify component ratings
   - Inspect for damaged wiring

2. **Communication Failures**
   - Verify cable connections
   - Check termination resistors
   - Test individual components

3. **Intermittent Connections**
   - Inspect for loose connections
   - Check for damaged pins
   - Verify proper crimping

### Mechanical Issues
Common mechanical problems:

1. **Binding Joints**
   - Check for proper alignment
   - Verify bearing installation
   - Inspect for interference

2. **Excessive Play**
   - Check fastener torque
   - Verify bearing condition
   - Inspect for worn components

## Documentation and Maintenance

### Assembly Documentation
Maintain detailed assembly records:

```python
class AssemblyDocumentation:
    def __init__(self):
        self.assembly_log = AssemblyLog()
        self.component_tracking = ComponentTracker()

    def document_assembly(self):
        """Document the assembly process"""
        # Record component serial numbers
        self.record_components()

        # Document any deviations from standard procedure
        self.record_deviations()

        # Create maintenance schedule
        self.create_maintenance_schedule()

        # Generate troubleshooting guide for this specific robot
        self.generate_troubleshooting_guide()
```

## Next Steps

After successful assembly and initial testing, proceed to the calibration procedures covered in the next section to ensure all systems operate correctly and safely.