---
title: Locomotion on Real Hardware
---

# Locomotion on Real Hardware

This chapter addresses the challenges and techniques for implementing locomotion controllers on real humanoid robots, bridging the gap between simulation and reality.

## Reality Gap Challenges

### Model Inaccuracies
Real-world humanoid robots exhibit behaviors not captured in simulation:

- **Actuator dynamics**: Motor response delays, friction, and backlash
- **Sensor noise**: Position, velocity, and IMU measurement errors
- **Structural flexibility**: Joint and link deflections under load
- **Unmodeled dynamics**: Cable routing, gear backlash, and compliance

### Environmental Factors
- **Surface variations**: Friction, compliance, and irregularities
- **External disturbances**: Unexpected forces and impacts
- **Temperature effects**: Performance changes due to heating
- **Wear and tear**: Degradation over time affecting dynamics

## Hardware-Specific Considerations

### Actuator Limitations
Real actuators have constraints not present in simulation:

```python
class HardwareActuatorLimits:
    def __init__(self):
        self.max_torque = {}  # Joint-specific torque limits
        self.max_velocity = {}  # Joint-specific velocity limits
        self.gear_ratios = {}  # Gear ratio for each joint
        self.motor_constants = {}  # Motor-specific parameters

    def enforce_limits(self, desired_torque, desired_velocity):
        """Apply hardware-specific limits to control commands"""
        limited_torque = np.clip(desired_torque,
                                -self.max_torque,
                                self.max_torque)
        limited_velocity = np.clip(desired_velocity,
                                  -self.max_velocity,
                                  self.max_velocity)
        return limited_torque, limited_velocity
```

### Sensor Integration
Real sensors require careful integration and filtering:

```python
class SensorFusion:
    def __init__(self):
        self.imu_filter = ComplementaryFilter()
        self.encoder_filter = KalmanFilter()
        self.foot_sensors = ForceTorqueSensors()

    def get_robot_state(self):
        """Fuse multiple sensor inputs for accurate state estimation"""
        # IMU data for orientation
        imu_orientation = self.imu_filter.get_orientation()

        # Encoder data for joint positions
        joint_positions = self.encoder_filter.get_positions()

        # Force sensors for contact detection
        contact_status = self.foot_sensors.get_contact_status()

        return {
            'orientation': imu_orientation,
            'joint_positions': joint_positions,
            'contact_status': contact_status
        }
```

## Control Implementation

### Low-Level Joint Control
Implementing robust low-level controllers:

```python
class JointPDController:
    def __init__(self, joint_names, kp, kd):
        self.joint_names = joint_names
        self.kp = kp  # Position gains
        self.kd = kd  # Velocity gains
        self.desired_positions = np.zeros(len(joint_names))
        self.desired_velocities = np.zeros(len(joint_names))

    def compute_torques(self, current_positions, current_velocities):
        """Compute joint torques using PD control"""
        position_error = self.desired_positions - current_positions
        velocity_error = self.desired_velocities - current_velocities

        torques = (self.kp * position_error +
                  self.kd * velocity_error)

        return torques
```

### Balance Control on Real Hardware
Adapting balance controllers for real-world conditions:

```python
class HardwareBalanceController:
    def __init__(self):
        self.zmp_controller = ZMPController()
        self.com_estimator = CenterOfMassEstimator()
        self.foot_placement = FootPlacementController()

    def compute_balance_control(self, robot_state):
        """Compute balance control adapted for hardware constraints"""
        # Estimate COM position using forward kinematics
        estimated_com = self.com_estimator.estimate(robot_state)

        # Compute desired ZMP based on COM state
        desired_zmp = self.zmp_controller.compute_desired_zmp(estimated_com)

        # Adjust foot placement based on balance needs
        foot_adjustment = self.foot_placement.compute_adjustment(desired_zmp)

        return desired_zmp, foot_adjustment
```

## Safety Systems

### Emergency Stop Mechanisms
Critical safety systems for real hardware:

```python
class SafetySystem:
    def __init__(self):
        self.emergency_stop = False
        self.fall_detector = FallDetectionSystem()
        self.torque_limiter = TorqueLimitingSystem()
        self.position_guard = PositionGuardSystem()

    def check_safety(self, robot_state):
        """Check all safety conditions"""
        # Check for fall conditions
        if self.fall_detector.detect_fall(robot_state):
            self.trigger_emergency_stop()
            return False

        # Check for excessive torques
        if self.torque_limiter.check_limits(robot_state):
            self.trigger_emergency_stop()
            return False

        # Check for dangerous positions
        if self.position_guard.check_dangerous(robot_state):
            self.trigger_emergency_stop()
            return False

        return True

    def trigger_emergency_stop(self):
        """Execute emergency stop procedure"""
        self.emergency_stop = True
        # Send zero torques to all joints
        # Log the event
        # Prepare for safe shutdown
```

### Recovery Procedures
Automatic recovery from minor disturbances:

```python
class RecoveryController:
    def __init__(self):
        self.balance_recovery = BalanceRecoverySystem()
        self.step_recovery = StepRecoverySystem()

    def attempt_recovery(self, robot_state):
        """Attempt to recover from minor disturbances"""
        # Check if recovery is possible
        if self.balance_recovery.is_recoverable(robot_state):
            recovery_action = self.balance_recovery.compute_recovery_action(robot_state)
            return recovery_action

        # If balance recovery not possible, try stepping
        elif self.step_recovery.is_steppable(robot_state):
            step_action = self.step_recovery.compute_step_action(robot_state)
            return step_action

        # If neither possible, trigger emergency stop
        else:
            return None
```

## Calibration and Tuning

### System Identification
Calibrating model parameters for real hardware:

```python
class SystemIdentifier:
    def __init__(self, robot_model):
        self.model = robot_model
        self.excitation_signals = []
        self.response_data = []

    def identify_dynamics(self):
        """Identify key dynamic parameters"""
        # Apply excitation signals
        for signal in self.excitation_signals:
            response = self.apply_signal_and_measure(signal)
            self.response_data.append(response)

        # Estimate parameters using system identification
        estimated_params = self.estimate_parameters(
            self.excitation_signals, self.response_data
        )

        return estimated_params
```

### Controller Tuning
Adapting controllers for hardware performance:

```python
class ControllerTuner:
    def __init__(self):
        self.performance_metrics = PerformanceMetrics()
        self.tuning_algorithm = BayesianOptimization()

    def tune_controller(self, controller, initial_params):
        """Tune controller parameters for hardware performance"""
        def objective_function(params):
            # Apply parameters to controller
            controller.set_parameters(params)

            # Test controller on hardware
            performance = self.test_controller_performance(controller)

            # Return negative performance (for minimization)
            return -performance

        # Optimize parameters
        best_params = self.tuning_algorithm.optimize(
            objective_function, initial_params
        )

        return best_params
```

## Hardware Testing Procedures

### Gradual Complexity Increase
Safely testing locomotion on hardware:

1. **Standing balance**: Test balance in single support
2. **Static poses**: Verify joint control in various configurations
3. **Simple stepping**: Basic foot lifting and placement
4. **Slow walking**: Basic walking at reduced speed
5. **Normal walking**: Full-speed walking patterns
6. **Advanced gaits**: Running, turning, stair climbing

### Data Collection and Analysis
Systematic data collection during testing:

```python
class TestDataCollector:
    def __init__(self):
        self.data_buffer = []
        self.performance_logger = PerformanceLogger()
        self.failure_analyzer = FailureAnalyzer()

    def collect_test_data(self, robot_state, control_commands, timestamps):
        """Collect comprehensive test data"""
        test_data = {
            'timestamp': timestamps,
            'joint_positions': robot_state['joint_positions'],
            'joint_velocities': robot_state['joint_velocities'],
            'joint_torques': robot_state['joint_torques'],
            'base_pose': robot_state['base_pose'],
            'base_velocity': robot_state['base_velocity'],
            'control_commands': control_commands,
            'sensor_data': robot_state['sensors']
        }

        self.data_buffer.append(test_data)
        self.performance_logger.log(test_data)

        return test_data
```

## Troubleshooting Common Issues

### Instability
- Check sensor calibration (IMU, encoders)
- Verify actuator compliance and backlash
- Adjust control gains for hardware response
- Implement anti-windup mechanisms

### Poor Performance
- Validate model parameters against hardware
- Check for mechanical issues (loose joints, worn components)
- Verify power supply adequacy
- Consider actuator thermal effects

### Safety Violations
- Review safety threshold settings
- Check sensor noise and filtering
- Verify emergency stop response times
- Examine mechanical safety systems

## Best Practices

1. **Incremental Testing**: Gradually increase complexity and speed
2. **Comprehensive Safety**: Multiple independent safety systems
3. **Data Logging**: Extensive logging for analysis and debugging
4. **Regular Calibration**: Maintain accurate system parameters
5. **Human Supervision**: Maintain human oversight during testing

## Next Steps

In the following chapter, we'll explore manipulation and grasping techniques that complement the locomotion systems developed here, focusing on how to integrate manipulation with locomotion for complete humanoid robot capabilities.