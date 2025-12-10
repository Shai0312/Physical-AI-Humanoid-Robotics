---
title: Code Reference
---

# Code Reference

This appendix provides a comprehensive reference for the code examples and APIs used throughout the book, organized by functionality and system component.

## ROS 2 Interface Reference

### Basic ROS 2 Node Structure
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState, Image, Imu
from geometry_msgs.msg import Twist
from std_msgs.msg import String

class HumanoidRobotNode(Node):
    def __init__(self):
        super().__init__('humanoid_robot_node')

        # Publishers
        self.joint_pub = self.create_publisher(JointState, 'joint_states', 10)
        self.cmd_vel_pub = self.create_publisher(Twist, 'cmd_vel', 10)

        # Subscribers
        self.imu_sub = self.create_subscription(Imu, 'imu/data', self.imu_callback, 10)
        self.image_sub = self.create_subscription(Image, 'camera/image_raw', self.image_callback, 10)

        # Timers
        self.control_timer = self.create_timer(0.01, self.control_loop)  # 100Hz

    def imu_callback(self, msg):
        """Handle IMU data"""
        self.robot_state['orientation'] = [msg.orientation.x, msg.orientation.y, msg.orientation.z, msg.orientation.w]
        self.robot_state['angular_velocity'] = [msg.angular_velocity.x, msg.angular_velocity.y, msg.angular_velocity.z]
        self.robot_state['linear_acceleration'] = [msg.linear_acceleration.x, msg.linear_acceleration.y, msg.linear_acceleration.z]

    def control_loop(self):
        """Main control loop"""
        # Implement control logic here
        pass

def main(args=None):
    rclpy.init(args=args)
    node = HumanoidRobotNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Service and Action Interfaces
```python
from rclpy.action import ActionClient
from rclpy.callback_groups import MutuallyExclusiveCallbackGroup
from control_msgs.action import FollowJointTrajectory
from trajectory_msgs.msg import JointTrajectory, JointTrajectoryPoint

class TrajectoryController(Node):
    def __init__(self):
        super().__init__('trajectory_controller')

        # Action client for trajectory execution
        self.trajectory_client = ActionClient(
            self,
            FollowJointTrajectory,
            'joint_trajectory_controller/follow_joint_trajectory'
        )

    def send_trajectory(self, joint_names, trajectory_points):
        """Send joint trajectory to controller"""
        goal_msg = FollowJointTrajectory.Goal()
        goal_msg.trajectory = JointTrajectory()
        goal_msg.trajectory.joint_names = joint_names

        for point in trajectory_points:
            joint_point = JointTrajectoryPoint()
            joint_point.positions = point['positions']
            joint_point.velocities = point.get('velocities', [0.0] * len(point['positions']))
            joint_point.accelerations = point.get('accelerations', [0.0] * len(point['positions']))
            joint_point.time_from_start.sec = point['time']
            goal_msg.trajectory.points.append(joint_point)

        # Wait for server and send goal
        self.trajectory_client.wait_for_server()
        future = self.trajectory_client.send_goal_async(goal_msg)
        return future
```

## Control System APIs

### PID Controller Implementation
```python
class PIDController:
    def __init__(self, kp=1.0, ki=0.0, kd=0.0, output_limits=(None, None)):
        self.kp = kp
        self.ki = ki
        self.kd = kd
        self.output_limits = output_limits

        self._last_error = 0.0
        self._integral = 0.0
        self._last_time = None

    def compute(self, setpoint, measurement, dt=None):
        """Compute PID output"""
        current_time = time.time()

        if dt is None:
            if self._last_time is None:
                dt = 0.01  # Default to 10ms if first call
            else:
                dt = current_time - self._last_time

        error = setpoint - measurement

        # Proportional term
        p_term = self.kp * error

        # Integral term
        self._integral += error * dt
        i_term = self.ki * self._integral

        # Derivative term
        if dt > 0:
            derivative = (error - self._last_error) / dt
        else:
            derivative = 0.0
        d_term = self.kd * derivative

        # Compute output
        output = p_term + i_term + d_term

        # Apply output limits
        if self.output_limits[0] is not None:
            output = max(output, self.output_limits[0])
        if self.output_limits[1] is not None:
            output = min(output, self.output_limits[1])

        # Store values for next iteration
        self._last_error = error
        self._last_time = current_time

        return output
```

### Joint Control Interface
```python
class JointController:
    def __init__(self, joint_names, ros_node):
        self.joint_names = joint_names
        self.node = ros_node
        self.current_positions = {name: 0.0 for name in joint_names}
        self.current_velocities = {name: 0.0 for name in joint_names}
        self.current_efforts = {name: 0.0 for name in joint_names}

        # PID controllers for each joint
        self.pid_controllers = {
            name: PIDController(kp=10.0, ki=0.1, kd=0.5)
            for name in joint_names
        }

        # Publishers and subscribers
        self.joint_state_pub = ros_node.create_publisher(JointState, 'joint_states', 10)
        self.joint_state_sub = ros_node.create_subscription(
            JointState, 'joint_states', self.joint_state_callback, 10
        )

    def joint_state_callback(self, msg):
        """Update joint state from ROS message"""
        for i, name in enumerate(msg.name):
            if name in self.current_positions:
                self.current_positions[name] = msg.position[i]
                if i < len(msg.velocity):
                    self.current_velocities[name] = msg.velocity[i]
                if i < len(msg.effort):
                    self.current_efforts[name] = msg.effort[i]

    def set_joint_positions(self, positions_dict):
        """Set desired joint positions"""
        for joint_name, position in positions_dict.items():
            if joint_name in self.joint_names:
                current_pos = self.current_positions[joint_name]
                control_output = self.pid_controllers[joint_name].compute(position, current_pos)

                # Publish control command (implementation depends on hardware interface)
                self.publish_joint_command(joint_name, control_output)

    def get_joint_positions(self):
        """Get current joint positions"""
        return self.current_positions.copy()

    def get_joint_velocities(self):
        """Get current joint velocities"""
        return self.current_velocities.copy()
```

## Perception System APIs

### Camera Interface
```python
import cv2
import numpy as np
from sensor_msgs.msg import Image
from cv_bridge import CvBridge

class CameraInterface:
    def __init__(self, ros_node, camera_topic='/camera/image_raw'):
        self.node = ros_node
        self.bridge = CvBridge()
        self.latest_image = None

        # Subscriber for camera images
        self.image_sub = ros_node.create_subscription(
            Image, camera_topic, self.image_callback, 10
        )

    def image_callback(self, msg):
        """Convert ROS image message to OpenCV format"""
        try:
            cv_image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
            self.latest_image = cv_image
        except Exception as e:
            self.node.get_logger().error(f'Error converting image: {e}')

    def get_latest_image(self):
        """Get the latest camera image"""
        if self.latest_image is not None:
            return self.latest_image.copy()
        return None

    def detect_objects(self, image, model_type='yolo'):
        """Detect objects in image"""
        if model_type == 'yolo':
            return self._detect_yolo(image)
        elif model_type == 'custom':
            return self._detect_custom(image)
        else:
            raise ValueError(f"Unknown model type: {model_type}")

    def _detect_yolo(self, image):
        """YOLO object detection implementation"""
        # Placeholder for YOLO detection
        # In practice, use a pre-trained YOLO model
        pass
```

### Point Cloud Processing
```python
import open3d as o3d
import numpy as np

class PointCloudProcessor:
    def __init__(self):
        self.voxel_size = 0.01  # 1cm voxel size
        self.radius_normal = 0.02  # 2cm radius for normal estimation
        self.max_nn = 30  # Maximum neighbors for normal estimation

    def process_point_cloud(self, points):
        """Process raw point cloud data"""
        # Create Open3D point cloud
        pcd = o3d.geometry.PointCloud()
        pcd.points = o3d.utility.Vector3dVector(points)

        # Downsample point cloud
        pcd_downsampled = pcd.voxel_down_sample(voxel_size=self.voxel_size)

        # Estimate normals
        pcd_downsampled.estimate_normals(
            search_param=o3d.geometry.KDTreeSearchParamHybrid(
                radius=self.radius_normal, max_nn=self.max_nn
            )
        )

        # Compute FPFH features
        pcd_fpfh = self._compute_fpfh_features(pcd_downsampled)

        return {
            'point_cloud': pcd_downsampled,
            'normals': np.asarray(pcd_downsampled.normals),
            'features': pcd_fpfh
        }

    def _compute_fpfh_features(self, pcd):
        """Compute Fast Point Feature Histograms"""
        return o3d.registration.compute_fpfh_feature(
            pcd,
            o3d.geometry.KDTreeSearchParamHybrid(radius=self.radius_normal * 2.5, max_nn=100)
        )
```

## Locomotion Control APIs

### Inverse Kinematics Solver
```python
import numpy as np
from scipy.spatial.transform import Rotation as R

class InverseKinematics:
    def __init__(self, robot_model):
        self.model = robot_model
        self.joint_limits = robot_model.get_joint_limits()

    def solve_ik(self, target_position, target_orientation, current_joints):
        """Solve inverse kinematics for target pose"""
        # Convert orientation to rotation matrix
        target_rotation = R.from_quat(target_orientation).as_matrix()

        # Use numerical methods to solve IK
        # This is a simplified example - in practice, use more sophisticated solvers
        solution = self._numerical_ik_solver(
            target_position, target_rotation, current_joints
        )

        # Check joint limits
        if self._check_joint_limits(solution):
            return solution
        else:
            # Return closest valid solution
            return self._enforce_joint_limits(solution)

    def _numerical_ik_solver(self, target_pos, target_rot, current_joints):
        """Numerical inverse kinematics solver"""
        # Implementation would use methods like:
        # - Jacobian transpose
        # - Jacobian pseudoinverse
        # - Cyclic Coordinate Descent (CCD)
        # - FABRIK (Forward And Backward Reaching Inverse Kinematics)
        pass

    def _check_joint_limits(self, joints):
        """Check if joint angles are within limits"""
        for i, angle in enumerate(joints):
            limits = self.joint_limits[i]
            if not (limits[0] <= angle <= limits[1]):
                return False
        return True
```

### Walking Pattern Generator
```python
class WalkingPatternGenerator:
    def __init__(self, step_height=0.1, step_length=0.3, step_duration=1.0):
        self.step_height = step_height
        self.step_length = step_length
        self.step_duration = step_duration

    def generate_walk_trajectory(self, num_steps, walking_direction='forward'):
        """Generate walking trajectory for specified number of steps"""
        trajectory = []

        for step in range(num_steps):
            # Generate trajectory for single step
            step_trajectory = self._generate_single_step(
                step, walking_direction
            )
            trajectory.extend(step_trajectory)

        return trajectory

    def _generate_single_step(self, step_num, direction):
        """Generate trajectory for a single step"""
        # Implement 5th order polynomial trajectory for smooth motion
        # This creates smooth foot trajectories with zero velocity at start/end
        times = np.linspace(0, self.step_duration, 100)
        step_trajectory = []

        for t in times:
            # Calculate foot position using 5th order polynomial
            foot_pos = self._fifth_order_polynomial_trajectory(t, direction, step_num)
            step_trajectory.append(foot_pos)

        return step_trajectory

    def _fifth_order_polynomial_trajectory(self, t, direction, step_num):
        """Generate 5th order polynomial trajectory"""
        # 5th order polynomial: q(t) = a0 + a1*t + a2*t^2 + a3*t^3 + a4*t^4 + a5*t^5
        # With boundary conditions: q(0)=q0, q(T)=qT, q'(0)=0, q'(T)=0, q''(0)=0, q''(T)=0

        T = self.step_duration
        t_norm = t / T

        # Coefficients for 5th order polynomial
        a0 = 0
        a1 = 0
        a2 = 0
        a3 = 10
        a4 = -15
        a5 = 6

        # Calculate position along trajectory
        s = a0 + a1*t_norm + a2*t_norm**2 + a3*t_norm**3 + a4*t_norm**4 + a5*t_norm**5

        # Calculate actual position based on step parameters
        if direction == 'forward':
            x = step_num * self.step_length + s * self.step_length
            y = 0.1 if s < 0.5 else -0.1  # Alternate feet
            z = self.step_height * np.sin(np.pi * s) if s < 0.5 else 0
        else:
            x = step_num * self.step_length
            y = 0.1 if step_num % 2 == 0 else -0.1
            z = 0

        return np.array([x, y, z])
```

## Manipulation APIs

### Grasp Planning Interface
```python
class GraspPlanner:
    def __init__(self):
        self.approach_distance = 0.05  # 5cm approach distance
        self.grasp_width_range = (0.02, 0.10)  # 2-10cm grasp width

    def plan_grasp(self, object_info):
        """Plan grasp for given object"""
        # Analyze object shape and size
        object_shape = self._analyze_object_shape(object_info)

        # Generate potential grasp poses
        grasp_candidates = self._generate_grasp_candidates(object_shape)

        # Evaluate grasp quality
        best_grasp = self._evaluate_grasps(grasp_candidates, object_info)

        return best_grasp

    def _generate_grasp_candidates(self, object_shape):
        """Generate potential grasp poses based on object shape"""
        candidates = []

        if object_shape['type'] == 'cylinder':
            # Generate cylindrical grasp candidates
            candidates.extend(self._generate_cylindrical_grasps(object_shape))
        elif object_shape['type'] == 'box':
            # Generate box grasp candidates
            candidates.extend(self._generate_box_grasps(object_shape))
        elif object_shape['type'] == 'sphere':
            # Generate spherical grasp candidates
            candidates.extend(self._generate_sphere_grasps(object_shape))

        return candidates

    def _evaluate_grasps(self, candidates, object_info):
        """Evaluate grasp candidates and return best one"""
        best_grasp = None
        best_score = -float('inf')

        for grasp in candidates:
            score = self._calculate_grasp_quality(grasp, object_info)
            if score > best_score:
                best_score = score
                best_grasp = grasp

        return best_grasp

    def _calculate_grasp_quality(self, grasp, object_info):
        """Calculate quantitative grasp quality score"""
        # Factors affecting grasp quality:
        # - Force closure
        # - Contact stability
        # - Wrench resistance
        # - Object properties
        force_closure = self._check_force_closure(grasp)
        stability = self._evaluate_contact_stability(grasp, object_info)
        wrench_resistance = self._evaluate_wrench_resistance(grasp)

        # Weighted combination of factors
        quality = (0.4 * force_closure +
                  0.3 * stability +
                  0.3 * wrench_resistance)

        return quality
```

### Force Control Interface
```python
class ForceController:
    def __init__(self, force_threshold=10.0, compliance=0.001):
        self.force_threshold = force_threshold
        self.compliance = compliance
        self.current_force = 0.0
        self.contact_detected = False

    def control_with_force_feedback(self, target_force, current_force, current_position):
        """Control position based on force feedback"""
        force_error = target_force - current_force

        # Adjust position based on force error (compliance control)
        position_adjustment = self.compliance * force_error

        new_position = current_position + position_adjustment

        # Check for contact
        self.contact_detected = abs(current_force) > self.force_threshold
        self.current_force = current_force

        return new_position, self.contact_detected

    def impedance_control(self, desired_pos, desired_force, current_pos, current_force):
        """Implement impedance control"""
        # Calculate position and force errors
        pos_error = desired_pos - current_pos
        force_error = desired_force - current_force

        # Impedance control law: F = M*a + B*v + K*x
        # Where M=mass, B=damping, K=stiffness
        mass = 1.0
        damping = 10.0
        stiffness = 1000.0

        # Calculate control force
        control_force = (mass * 0 +  # Acceleration term (assuming zero desired acceleration)
                        damping * (-10) +  # Damping term (simplified)
                        stiffness * pos_error +
                        force_error)

        return control_force
```

## Vision-Language-Action Integration

### OpenVLA Interface
```python
import torch
from openvla import OpenVLA

class VLAInterface:
    def __init__(self, model_path="openvla/openvla-9b"):
        self.model = OpenVLA.from_pretrained(model_path)
        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
        self.model.to(self.device)
        self.model.eval()

    def predict_action(self, image, instruction):
        """Predict action from image and natural language instruction"""
        # Preprocess image
        image_tensor = self._preprocess_image(image)

        # Encode instruction
        instruction_tokens = self._encode_instruction(instruction)

        # Generate action prediction
        with torch.no_grad():
            action = self.model.predict_action(
                image_tensor,
                instruction_tokens
            )

        return action

    def _preprocess_image(self, image):
        """Preprocess image for VLA model"""
        # Convert image to tensor and normalize
        if isinstance(image, np.ndarray):
            image = torch.from_numpy(image).float() / 255.0
        elif not isinstance(image, torch.Tensor):
            raise ValueError("Image must be numpy array or torch tensor")

        # Ensure correct dimensions (batch_size, channels, height, width)
        if len(image.shape) == 3:
            image = image.unsqueeze(0)  # Add batch dimension

        # Move to device
        image = image.to(self.device)

        return image

    def _encode_instruction(self, instruction):
        """Encode natural language instruction"""
        # Use model's tokenizer to encode instruction
        return self.model.encode_instruction(instruction)
```

## Safety and Monitoring APIs

### Safety Monitor
```python
class SafetyMonitor:
    def __init__(self):
        self.emergency_stop = False
        self.safety_limits = {
            'joint_position': {},
            'joint_velocity': {},
            'joint_torque': {},
            'robot_pose': {},
            'external_force': 100.0  # N
        }
        self.violation_history = []

    def check_safety(self, robot_state):
        """Check if robot state is within safety limits"""
        violations = []

        # Check joint position limits
        for joint_name, position in robot_state['joint_positions'].items():
            limits = self.safety_limits['joint_position'].get(joint_name)
            if limits and not (limits[0] <= position <= limits[1]):
                violations.append(f"Joint {joint_name} position violation: {position}")

        # Check joint velocity limits
        for joint_name, velocity in robot_state['joint_velocities'].items():
            limits = self.safety_limits['joint_velocity'].get(joint_name)
            if limits and abs(velocity) > limits[1]:
                violations.append(f"Joint {joint_name} velocity violation: {velocity}")

        # Check external force limits
        if 'external_force' in robot_state:
            if robot_state['external_force'] > self.safety_limits['external_force']:
                violations.append(f"External force violation: {robot_state['external_force']}N")

        # Log violations
        if violations:
            self.violation_history.extend(violations)

            # Trigger emergency stop if critical violations
            if self._is_critical_violation(violations):
                self.emergency_stop = True

        return len(violations) == 0, violations

    def _is_critical_violation(self, violations):
        """Determine if violations are critical enough for emergency stop"""
        critical_keywords = ['collision', 'overload', 'temperature', 'force']
        for violation in violations:
            if any(keyword in violation.lower() for keyword in critical_keywords):
                return True
        return False
```

## Utility Functions

### Coordinate Transformations
```python
import numpy as np
from scipy.spatial.transform import Rotation as R

def transform_point(point, translation, rotation):
    """Transform point using translation and rotation"""
    # Convert rotation to matrix if it's a quaternion
    if len(rotation) == 4:  # Quaternion
        rotation_matrix = R.from_quat(rotation).as_matrix()
    elif rotation.shape == (3, 3):  # Rotation matrix
        rotation_matrix = rotation
    else:
        raise ValueError("Rotation must be quaternion (4,) or rotation matrix (3,3)")

    # Apply transformation: p' = R*p + t
    transformed_point = rotation_matrix @ point + translation
    return transformed_point

def compute_jacobian(robot_model, joint_angles, link_name):
    """Compute geometric Jacobian for specified link"""
    # This would interface with a kinematics library
    # In practice, use libraries like KDL, Pinocchio, or PyKDL
    pass

def quaternion_to_euler(quat):
    """Convert quaternion to Euler angles (XYZ)"""
    return R.from_quat(quat).as_euler('xyz')

def euler_to_quaternion(euler):
    """Convert Euler angles (XYZ) to quaternion"""
    return R.from_euler('xyz', euler).as_quat()
```

### Data Logging and Visualization
```python
import matplotlib.pyplot as plt
import pandas as pd
import json

class DataLogger:
    def __init__(self, log_dir='logs'):
        self.log_dir = log_dir
        self.data_buffer = {}
        self.timestamps = []

    def log_data(self, data_dict, timestamp=None):
        """Log data dictionary with optional timestamp"""
        if timestamp is None:
            timestamp = time.time()

        self.timestamps.append(timestamp)

        for key, value in data_dict.items():
            if key not in self.data_buffer:
                self.data_buffer[key] = []
            self.data_buffer[key].append(value)

    def save_log(self, filename):
        """Save logged data to file"""
        log_data = {
            'timestamps': self.timestamps,
            'data': self.data_buffer
        }

        filepath = f"{self.log_dir}/{filename}.json"
        with open(filepath, 'w') as f:
            json.dump(log_data, f)

    def plot_data(self, keys, start_time=None, end_time=None):
        """Plot logged data for specified keys"""
        fig, axes = plt.subplots(len(keys), 1, figsize=(12, 4*len(keys)))
        if len(keys) == 1:
            axes = [axes]

        for i, key in enumerate(keys):
            if key in self.data_buffer:
                timestamps = np.array(self.timestamps)
                values = np.array(self.data_buffer[key])

                # Apply time filtering
                if start_time is not None:
                    mask = timestamps >= start_time
                    timestamps = timestamps[mask]
                    values = values[mask] if values.ndim == 1 else values[mask, :]

                if end_time is not None:
                    mask = timestamps <= end_time
                    timestamps = timestamps[mask]
                    values = values[mask] if values.ndim == 1 else values[mask, :]

                # Plot data
                if values.ndim == 1:
                    axes[i].plot(timestamps, values)
                else:
                    for j in range(values.shape[1]):
                        axes[i].plot(timestamps, values[:, j], label=f'Dim {j}')
                    axes[i].legend()

                axes[i].set_title(key)
                axes[i].set_xlabel('Time (s)')
                axes[i].grid(True)

        plt.tight_layout()
        plt.show()
```

This code reference provides comprehensive API documentation for the various systems and components covered in the humanoid robotics book. Each section includes practical implementations that can be adapted for specific applications.