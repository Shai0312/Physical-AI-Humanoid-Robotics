---
title: Calibration Procedures
---

# Calibration Procedures

This chapter covers the essential calibration procedures required to ensure accurate operation of a humanoid robot's sensors, actuators, and control systems.

## Pre-Calibration Preparation

### Safety Precautions
Before beginning calibration, ensure all safety measures are in place:

- [ ] Emergency stop systems are functional
- [ ] Robot is in safe configuration (joints within limits)
- [ ] Work area is clear of obstacles
- [ ] Safety barriers are in place
- [ ] All team members are briefed on procedures

### Initial System Checks
Verify basic functionality before calibration:

```python
class PreCalibrationCheck:
    def __init__(self, robot_interface):
        self.robot = robot_interface

    def run_system_checks(self):
        """Run initial system verification"""
        checks = [
            ("Power systems", self.check_power_systems),
            ("Communication networks", self.check_communication),
            ("Joint functionality", self.check_joints),
            ("Sensor functionality", self.check_sensors),
            ("Emergency systems", self.check_emergency_systems)
        ]

        all_passed = True
        for check_name, check_function in checks:
            print(f"Running: {check_name}")
            result = check_function()
            if result:
                print(f"  PASSED: {check_name}")
            else:
                print(f"  FAILED: {check_name}")
                all_passed = False

        return all_passed

    def check_power_systems(self):
        """Verify power system functionality"""
        # Check battery voltage levels
        # Verify power distribution
        # Test current limits
        pass
```

## Joint Calibration

### Actuator Zero Position Calibration
Establishing accurate zero positions for all joints:

```python
class JointCalibration:
    def __init__(self, robot_interface):
        self.robot = robot_interface
        self.calibration_data = {}

    def calibrate_joints(self):
        """Calibrate all robot joints"""
        for joint_name in self.robot.get_joint_names():
            print(f"Calibrating joint: {joint_name}")
            self.calibrate_single_joint(joint_name)

        # Save calibration data
        self.save_calibration_data()

    def calibrate_single_joint(self, joint_name):
        """Calibrate a single joint"""
        # Move joint to mechanical zero if available
        # Or establish a repeatable reference position
        # Record encoder offset
        # Verify range of motion
        # Test torque control

        # Example for a joint with hard stops:
        self.move_to_hard_stop(joint_name, direction='negative')
        self.set_zero_position(joint_name, offset=0.0)  # Adjust as needed
        self.verify_range_of_motion(joint_name)

    def move_to_hard_stop(self, joint_name, direction='positive', speed=0.1):
        """Move joint to mechanical hard stop"""
        if direction == 'positive':
            target_pos = self.robot.get_joint_limits(joint_name)[1]  # Max
        else:
            target_pos = self.robot.get_joint_limits(joint_name)[0]  # Min

        # Move slowly toward hard stop
        self.robot.set_joint_velocity(joint_name, speed if direction == 'positive' else -speed)

        # Monitor for increased current (indicating contact)
        initial_current = self.robot.get_joint_current(joint_name)
        while True:
            current = self.robot.get_joint_current(joint_name)
            if current > initial_current * 2:  # Threshold for contact
                # Back off slowly
                self.robot.set_joint_velocity(joint_name, -speed/2)
                time.sleep(0.1)
                self.robot.set_joint_velocity(joint_name, 0)
                break
            time.sleep(0.01)

    def set_zero_position(self, joint_name, offset=0.0):
        """Set the zero position for a joint"""
        current_encoder = self.robot.get_joint_position(joint_name)
        self.calibration_data[joint_name] = {
            'encoder_offset': current_encoder - offset,
            'mechanical_zero': current_encoder
        }

    def verify_range_of_motion(self, joint_name):
        """Verify the joint moves through expected range"""
        # Move to minimum position
        min_pos = self.robot.get_joint_limits(joint_name)[0]
        self.robot.set_joint_position(joint_name, min_pos)
        time.sleep(1)

        # Move to maximum position
        max_pos = self.robot.get_joint_limits(joint_name)[1]
        self.robot.set_joint_position(joint_name, max_pos)
        time.sleep(1)

        # Return to safe position
        mid_pos = (min_pos + max_pos) / 2
        self.robot.set_joint_position(joint_name, mid_pos)
```

### Torque Calibration
Calibrating torque control for accurate force application:

```python
class TorqueCalibration:
    def __init__(self, robot_interface):
        self.robot = robot_interface
        self.torque_characteristics = {}

    def calibrate_torque_control(self):
        """Calibrate torque control for each joint"""
        for joint_name in self.robot.get_joint_names():
            print(f"Calibrating torque for: {joint_name}")
            self.calibrate_joint_torque(joint_name)

    def calibrate_joint_torque(self, joint_name):
        """Calibrate torque control for a single joint"""
        # Characterize torque-current relationship
        torque_current_data = []

        for target_torque in np.linspace(0, self.robot.get_max_torque(joint_name), 10):
            # Apply target torque
            self.robot.set_joint_torque(joint_name, target_torque)
            time.sleep(0.5)  # Allow to stabilize

            # Measure actual torque and current
            actual_torque = self.robot.get_joint_torque_feedback(joint_name)
            current = self.robot.get_joint_current(joint_name)

            torque_current_data.append((target_torque, actual_torque, current))

        # Fit torque-current curve
        self.torque_characteristics[joint_name] = self.fit_torque_curve(torque_current_data)

    def fit_torque_curve(self, data):
        """Fit a curve to torque-current relationship"""
        target_torques, actual_torques, currents = zip(*data)

        # Fit linear relationship: torque = k * current + b
        coefficients = np.polyfit(currents, actual_torques, 1)
        return {
            'slope': coefficients[0],
            'intercept': coefficients[1],
            'r_squared': self.calculate_r_squared(currents, actual_torques, coefficients)
        }
```

## Sensor Calibration

### IMU Calibration
Calibrating inertial measurement units for accurate orientation:

```python
class IMUCalibration:
    def __init__(self, imu_interface):
        self.imu = imu_interface
        self.calibration_params = {}

    def calibrate_imu(self):
        """Calibrate IMU for accurate measurements"""
        print("Starting IMU calibration...")
        print("Place robot in level position and do not move during calibration.")

        # Accelerometer calibration - determine bias and scale
        self.calibrate_accelerometer()

        # Gyroscope calibration - determine bias
        self.calibrate_gyroscope()

        # Magnetometer calibration (if present) - hard and soft iron correction
        self.calibrate_magnetometer()

        # Save calibration parameters
        self.save_calibration()

    def calibrate_accelerometer(self):
        """Calibrate accelerometer bias and scale"""
        # Collect data with robot in known orientation (typically level)
        samples = []
        for _ in range(1000):  # Collect 1000 samples
            accel_data = self.imu.get_accelerometer_data()
            samples.append(accel_data)
            time.sleep(0.01)

        # Calculate bias (should be close to [0, 0, 9.81] in level position)
        avg_accel = np.mean(samples, axis=0)

        # Calculate bias correction
        expected_gravity = np.array([0.0, 0.0, 9.81])  # Robot frame
        bias = avg_accel - expected_gravity

        self.calibration_params['accel_bias'] = bias
        self.calibration_params['accel_scale'] = np.ones(3)  # Initial scale

    def calibrate_gyroscope(self):
        """Calibrate gyroscope bias"""
        # Robot must remain stationary during this calibration
        samples = []
        for _ in range(1000):
            gyro_data = self.imu.get_gyroscope_data()
            samples.append(gyro_data)
            time.sleep(0.01)

        # Gyro bias is the average reading when stationary
        bias = np.mean(samples, axis=0)
        self.calibration_params['gyro_bias'] = bias

    def calibrate_magnetometer(self):
        """Calibrate magnetometer (hard and soft iron correction)"""
        print("Rotate robot slowly through all orientations for magnetometer calibration")
        print("This will take approximately 2 minutes.")

        # Collect data while robot is rotated through all orientations
        samples = []
        start_time = time.time()

        while time.time() - start_time < 120:  # 2 minutes
            mag_data = self.imu.get_magnetometer_data()
            samples.append(mag_data)
            time.sleep(0.1)

        # Calculate hard iron (bias) correction
        avg_mag = np.mean(samples, axis=0)
        self.calibration_params['mag_hard_iron'] = avg_mag

        # Calculate soft iron correction (advanced algorithm needed)
        # This is a simplified approach - full implementation would use
        # ellipsoid fitting to determine transformation matrix
        self.calibration_params['mag_soft_iron'] = np.eye(3)
```

### Vision System Calibration
Calibrating cameras for accurate perception:

```python
class VisionCalibration:
    def __init__(self, camera_interface):
        self.camera = camera_interface

    def calibrate_camera(self):
        """Calibrate camera intrinsic and extrinsic parameters"""
        # Intrinsic calibration - internal camera parameters
        intrinsic_params = self.calibrate_intrinsic_parameters()

        # Extrinsic calibration - camera position relative to robot
        extrinsic_params = self.calibrate_extrinsic_parameters()

        # Save calibration data
        calibration_data = {
            'intrinsic': intrinsic_params,
            'extrinsic': extrinsic_params
        }

        self.save_calibration_data(calibration_data)

    def calibrate_intrinsic_parameters(self):
        """Calibrate camera's internal parameters"""
        # Use calibration pattern (chessboard) at various positions
        criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)
        objp = np.zeros((9*6,3), np.float32)
        objp[:,:2] = np.mgrid[0:9,0:6].T.reshape(-1,2) * 0.025  # 2.5cm squares

        objpoints = []  # 3d points in real world space
        imgpoints = []  # 2d points in image plane

        # Capture multiple images of calibration pattern
        for img_path in self.capture_calibration_images():
            img = cv2.imread(img_path)
            gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

            # Find chessboard corners
            ret, corners = cv2.findChessboardCorners(gray, (9,6), None)

            if ret:
                objpoints.append(objp)
                corners2 = cv2.cornerSubPix(gray, corners, (11,11), (-1,-1), criteria)
                imgpoints.append(corners2)

        # Calibrate camera
        ret, mtx, dist, rvecs, tvecs = cv2.calibrateCamera(
            objpoints, imgpoints, gray.shape[::-1], None, None
        )

        return {
            'camera_matrix': mtx,
            'distortion_coefficients': dist,
            'image_size': gray.shape[::-1]
        }

    def calibrate_extrinsic_parameters(self):
        """Calibrate camera position relative to robot"""
        # Determine camera pose relative to robot base frame
        # This requires known calibration objects in robot coordinate frame
        pass
```

## Force/Torque Sensor Calibration

### Multi-Axis Force Sensor Calibration
Calibrating force/torque sensors for accurate measurements:

```python
class ForceTorqueCalibration:
    def __init__(self, ft_sensor_interface):
        self.sensor = ft_sensor_interface
        self.calibration_matrix = None

    def calibrate_force_torque_sensor(self):
        """Calibrate 6-axis force/torque sensor"""
        # Step 1: Zero calibration (no load)
        self.zero_calibration()

        # Step 2: Apply known forces and torques
        known_loads = self.apply_known_loads()

        # Step 3: Calculate calibration matrix
        self.calibration_matrix = self.calculate_calibration_matrix(known_loads)

        # Step 4: Verify calibration accuracy
        self.verify_calibration()

    def zero_calibration(self):
        """Perform zero calibration with no load applied"""
        # Collect multiple samples with no load
        samples = []
        for _ in range(100):
            raw_reading = self.sensor.get_raw_reading()
            samples.append(raw_reading)
            time.sleep(0.01)

        # Calculate zero offset
        self.zero_offset = np.mean(samples, axis=0)

    def apply_known_loads(self):
        """Apply known loads to calculate calibration matrix"""
        known_loads = []

        # Apply known masses in different orientations
        test_masses = [0.1, 0.5, 1.0, 2.0]  # kg
        orientations = [
            (0, 0, 0),      # No rotation
            (90, 0, 0),     # 90° roll
            (0, 90, 0),     # 90° pitch
            (0, 0, 90),     # 90° yaw
        ]

        for mass in test_masses:
            for orient in orientations:
                # Apply load and record sensor reading
                applied_force = self.calculate_expected_force(mass, orient)
                raw_reading = self.get_stable_reading()

                known_loads.append({
                    'applied_force': applied_force,
                    'raw_reading': raw_reading - self.zero_offset
                })

        return known_loads

    def calculate_calibration_matrix(self, known_loads):
        """Calculate calibration matrix from known loads"""
        # Convert to matrix form and solve for calibration matrix
        # F = C * R, where F is force vector, R is raw reading vector, C is calibration matrix
        applied_forces = np.array([load['applied_force'] for load in known_loads])
        raw_readings = np.array([load['raw_reading'] for load in known_loads])

        # Solve for calibration matrix using least squares
        calibration_matrix, residuals, rank, s = np.linalg.lstsq(
            raw_readings, applied_forces, rcond=None
        )

        return calibration_matrix
```

## Kinematic Calibration

### Forward Kinematics Verification
Verifying the robot's kinematic model:

```python
class KinematicCalibration:
    def __init__(self, robot_model):
        self.robot_model = robot_model
        self.measurement_tool = MeasurementTool()  # e.g., motion capture, laser tracker

    def calibrate_kinematics(self):
        """Calibrate kinematic parameters"""
        # Collect data pairs of joint angles and end-effector positions
        joint_angle_data = []
        end_effector_positions = []

        # Move robot to various known configurations
        test_configurations = self.generate_test_configurations()

        for config in test_configurations:
            # Set robot to configuration
            self.robot_model.set_joint_angles(config)
            time.sleep(1)  # Allow to settle

            # Measure actual end-effector position
            measured_pos = self.measure_end_effector_position()

            joint_angle_data.append(config)
            end_effector_positions.append(measured_pos)

        # Optimize kinematic parameters to minimize error
        optimized_params = self.optimize_kinematic_parameters(
            joint_angle_data, end_effector_positions
        )

        # Update robot model with optimized parameters
        self.robot_model.update_parameters(optimized_params)

    def generate_test_configurations(self):
        """Generate set of test joint configurations"""
        # Generate configurations that provide good excitation for parameter identification
        configurations = []

        # Add configurations with different joint combinations
        for i in range(50):  # Generate 50 test configurations
            config = []
            for joint_idx in range(self.robot_model.num_joints):
                joint_limits = self.robot_model.get_joint_limits(joint_idx)
                # Random position within limits
                pos = np.random.uniform(joint_limits[0], joint_limits[1])
                config.append(pos)
            configurations.append(np.array(config))

        return configurations
```

## Control System Tuning

### PID Controller Tuning
Tuning PID controllers for optimal performance:

```python
class PIDTuning:
    def __init__(self, robot_interface):
        self.robot = robot_interface
        self.tuning_data = {}

    def tune_pid_controllers(self):
        """Tune PID controllers for all joints"""
        for joint_name in self.robot.get_joint_names():
            print(f"Tuning PID for joint: {joint_name}")
            kp, ki, kd = self.tune_single_joint_pid(joint_name)
            self.tuning_data[joint_name] = {'kp': kp, 'ki': ki, 'kd': kd}

    def tune_single_joint_pid(self, joint_name):
        """Tune PID for a single joint using Ziegler-Nichols method"""
        # Step 1: Set Ki and Kd to 0
        self.robot.set_pid_gains(joint_name, kp=1.0, ki=0.0, kd=0.0)

        # Step 2: Increase Kp until system oscillates
        kp = 1.0
        oscillation_found = False

        while not oscillation_found and kp < 100.0:
            # Apply step input
            initial_pos = self.robot.get_joint_position(joint_name)
            self.robot.set_joint_position(joint_name, initial_pos + 0.1)

            # Monitor for oscillations
            time.sleep(2.0)
            if self.detect_oscillations(joint_name):
                oscillation_found = True
            else:
                kp *= 1.5

        # Critical gain where oscillations begin
        ku = kp
        pu = self.measure_oscillation_period(joint_name)

        # Apply Ziegler-Nichols tuning rules
        kp_tuned = 0.6 * ku
        ki_tuned = 2.0 * kp_tuned / pu
        kd_tuned = kp_tuned * pu / 8.0

        # Apply tuned parameters
        self.robot.set_pid_gains(joint_name, kp_tuned, ki_tuned, kd_tuned)

        return kp_tuned, ki_tuned, kd_tuned

    def detect_oscillations(self, joint_name):
        """Detect if joint is oscillating"""
        # Monitor joint position over time to detect oscillations
        pass

    def measure_oscillation_period(self, joint_name):
        """Measure oscillation period"""
        # Measure time between oscillation peaks
        pass
```

## Calibration Verification

### Performance Validation
Verifying that calibration meets performance requirements:

```python
class CalibrationVerification:
    def __init__(self, calibrated_robot):
        self.robot = calibrated_robot

    def verify_calibration(self):
        """Verify calibration accuracy"""
        verification_results = {}

        # Verify joint position accuracy
        verification_results['joint_accuracy'] = self.verify_joint_accuracy()

        # Verify IMU accuracy
        verification_results['imu_accuracy'] = self.verify_imu_accuracy()

        # Verify force sensor accuracy
        verification_results['force_accuracy'] = self.verify_force_accuracy()

        # Verify kinematic model accuracy
        verification_results['kinematic_accuracy'] = self.verify_kinematic_accuracy()

        return verification_results

    def verify_joint_accuracy(self):
        """Verify joint position accuracy"""
        errors = []
        for joint_name in self.robot.get_joint_names():
            for target_pos in np.linspace(-1.5, 1.5, 10):  # Test positions
                self.robot.set_joint_position(joint_name, target_pos)
                time.sleep(0.5)
                actual_pos = self.robot.get_joint_position(joint_name)
                error = abs(target_pos - actual_pos)
                errors.append(error)

        mean_error = np.mean(errors)
        max_error = np.max(errors)

        return {
            'mean_error': mean_error,
            'max_error': max_error,
            'acceptable': mean_error < 0.01  # 0.01 rad tolerance
        }
```

## Documentation and Maintenance

### Calibration Records
Maintaining proper calibration documentation:

```python
class CalibrationDocumentation:
    def __init__(self):
        self.calibration_log = []

    def document_calibration(self, calibration_type, parameters, timestamp):
        """Document calibration procedure"""
        calibration_record = {
            'type': calibration_type,
            'parameters': parameters,
            'timestamp': timestamp,
            'operator': self.get_current_operator(),
            'environment': self.get_environment_conditions(),
            'notes': []
        }

        self.calibration_log.append(calibration_record)
        self.save_calibration_log()

    def get_environment_conditions(self):
        """Record environmental conditions during calibration"""
        return {
            'temperature': self.get_temperature(),
            'humidity': self.get_humidity(),
            'pressure': self.get_pressure()
        }
```

## Next Steps

After successful calibration, the humanoid robot should be ready for initial testing and validation. The next chapter will cover complete system integration and testing procedures to ensure all calibrated subsystems work together effectively.