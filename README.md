# Crobot - Mobile Robot ROS 2 Package

A comprehensive ROS 2 (Robot Operating System 2) workspace for a differential drive mobile robot named "crobot". This project provides a complete simulation and control stack including robot description, controllers, localization, mapping, and various example implementations in both C++ and Python.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Packages](#packages)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Building the Workspace](#building-the-workspace)
- [Usage](#usage)
- [Architecture](#architecture)
- [Configuration](#configuration)
- [Examples](#examples)
- [Contributors](#contributors)
- [License](#license)

## 🎯 Overview

Crobot is a ROS 2 workspace designed for a differential drive mobile robot with the following capabilities:

- **Robot Simulation**: Full 3D robot model with Gazebo/Ignition integration
- **Motion Control**: Multiple controller implementations (simple, noisy, ROS 2 control)
- **Localization**: EKF-based localization with AMCL support
- **Mapping**: SLAM capabilities using slam_toolbox
- **Safety**: Collision avoidance and safety stop functionality
- **Teleoperation**: Joystick control support
- **Examples**: Comprehensive C++ and Python examples for ROS 2 development

The robot features:
- Differential drive base with two wheels
- IMU sensor
- Laser scanner (LiDAR)
- Caster wheels for stability
- Full URDF description with meshes

## 📁 Project Structure

```
crobot/
├── build/              # Build artifacts (generated)
├── install/            # Installed packages (generated)
├── log/                # Build logs (generated)
└── src/                # Source packages
    ├── crobot_bringup/         # Main launch files
    ├── crobot_controller/      # Motion controllers
    ├── crobot_cpp_examples/    # C++ ROS 2 examples
    ├── crobot_description/    # Robot URDF and meshes
    ├── crobot_localization/   # Localization nodes
    ├── crobot_mapping/        # SLAM and mapping
    ├── crobot_msgs/           # Custom messages/services/actions
    ├── crobot_py_examples/    # Python ROS 2 examples
    └── crobot_utils/          # Utility nodes
```

## 📦 Packages

### 1. `crobot_bringup`
**Purpose**: Main launch package that orchestrates the entire robot system.

**Key Features**:
- Launches complete robot simulation stack
- Supports both SLAM and localization modes
- Integrates all subsystems (Gazebo, controllers, localization, mapping)

**Launch Files**:
- `simulated_robot.launch.py`: Main launch file for complete robot simulation

**Usage**:
```bash
ros2 launch crobot_bringup simulated_robot.launch.py use_slam:=false
```

### 2. `crobot_controller`
**Purpose**: Robot motion control and odometry computation.

**Components**:

#### Controllers:
- **Simple Controller** (C++/Python): Basic differential drive controller with odometry
  - Implements forward and inverse kinematics
  - Publishes odometry and TF transforms
  - Configurable wheel radius and separation

- **Noisy Controller** (C++/Python): Controller with simulated sensor noise
  - Adds Gaussian noise to wheel encoder readings
  - Useful for testing localization algorithms
  - Configurable noise parameters

- **Twist Relay**: Relays velocity commands between topics

#### Features:
- ROS 2 Control integration (`diff_drive_controller`)
- Joint state broadcasting
- Velocity command handling
- Odometry computation and publishing
- TF transform broadcasting

**Launch Files**:
- `controller.launch.py`: Launches controller nodes
- `joystick_teleop.launch.py`: Joystick teleoperation setup

**Configuration Files**:
- `crobot_controllers.yaml`: ROS 2 Control configuration
- `joy_config.yaml`: Joystick configuration
- `joy_teleop.yaml`: Teleoperation settings
- `twist_mux_*.yaml`: Velocity command multiplexing

### 3. `crobot_description`
**Purpose**: Robot physical description and simulation setup.

**Components**:
- **URDF/Xacro Files**: Robot model definition
  - `crobot.xacro`: Main robot description
  - `crobot_gazebo.xacro`: Gazebo simulation parameters
  - `crobot_ros2_control.xacro`: ROS 2 Control hardware interface
  - `materials.xacro`: Visual materials

- **Meshes**: 3D models (STL files) for visualization
  - Base link
  - Wheels (left/right)
  - Casters (front/rear)
  - IMU sensor
  - Laser scanner

- **Worlds**: Gazebo simulation environments
  - `empty.world`: Empty world
  - `small_house.world`: House environment
  - `small_warehouse.world`: Warehouse environment

- **RViz Configurations**: Pre-configured visualization settings

**Robot Specifications**:
- Wheel radius: 0.033 m
- Wheel separation: 0.17 m
- Base dimensions: Custom mesh-based
- Sensors: IMU, Laser scanner

### 4. `crobot_localization`
**Purpose**: Robot pose estimation and localization.

**Components**:

#### Nodes:
- **Kalman Filter**: Custom EKF implementation for angular velocity filtering
  - Fuses IMU and odometry data
  - Filters noisy odometry measurements

- **IMU Republisher**: Republishes IMU data with proper frame transforms

- **Odometry Motion Model**: Monte Carlo localization motion model
  - Implements probabilistic motion model
  - Generates pose samples for particle filters

#### Integration:
- **EKF Localization**: Uses `robot_localization` package
  - Fuses odometry and IMU data
  - Configurable via `ekf.yaml`

- **AMCL**: Adaptive Monte Carlo Localization
  - Map-based localization
  - Configurable via `amcl.yaml`

**Launch Files**:
- `global_localization.launch.py`: Launches AMCL with map server

**Configuration Files**:
- `ekf.yaml`: Extended Kalman Filter parameters
- `amcl.yaml`: AMCL localization parameters

### 5. `crobot_mapping`
**Purpose**: Simultaneous Localization and Mapping (SLAM).

**Components**:

#### Nodes:
- **Mapping with Known Poses**: Custom occupancy grid mapping
  - Implements inverse sensor model
  - Uses log-odds representation
  - Bresenham's line algorithm for ray casting

#### Integration:
- **SLAM Toolbox**: Integration with `slam_toolbox` package
  - Real-time SLAM
  - Map saving capabilities

**Launch Files**:
- `slam.launch.py`: Launches SLAM toolbox and map server

**Configuration Files**:
- `slam_toolbox.yaml`: SLAM configuration

**Maps**:
- Pre-built maps in `maps/` directory:
  - `small_house/`: House environment map
  - `small_warehouse/`: Warehouse environment map

### 6. `crobot_msgs`
**Purpose**: Custom message, service, and action definitions.

**Interfaces**:

#### Actions:
- `Fibonacci.action`: Example action for Fibonacci sequence computation
  - Goal: `int32 order`
  - Result: `int32[] sequence`
  - Feedback: `int32[] partial_sequence`

#### Services:
- `AddTwoInts.srv`: Simple addition service
  - Request: `int64 a, int64 b`
  - Response: `int64 sum`

- `GetTransform.srv`: Transform lookup service
  - Request: `string frame_id, string child_frame_id`
  - Response: `geometry_msgs/TransformStamped transform, bool success`

### 7. `crobot_py_examples`
**Purpose**: Python examples demonstrating ROS 2 concepts.

**Examples**:
- `simple_publisher.py`: Basic topic publishing
- `simple_subscriber.py`: Basic topic subscription
- `simple_service_server.py`: Service server implementation
- `simple_service_client.py`: Service client implementation
- `simple_action_server.py`: Action server implementation
- `simple_action_client.py`: Action client implementation
- `simple_parameter.py`: Parameter handling
- `simple_lifecycle_node.py`: Lifecycle node example
- `simple_qos_publisher.py`: Quality of Service (QoS) settings
- `simple_qos_subscriber.py`: QoS subscription example
- `simple_tf_kinematics.py`: TF (Transform) library usage
- `simple_turtlesim_kinematics.py`: Turtlesim integration example

### 8. `crobot_cpp_examples`
**Purpose**: C++ examples demonstrating ROS 2 concepts.

**Examples**:
- `simple_publisher.cpp`: Basic topic publishing
- `simple_subscriber.cpp`: Basic topic subscription
- `simple_service_server.cpp`: Service server implementation
- `simple_service_client.cpp`: Service client implementation
- `simple_action_server.cpp`: Action server implementation
- `simple_action_client.cpp`: Action client implementation
- `simple_parameter.cpp`: Parameter handling
- `simple_lifecycle_node.cpp`: Lifecycle node example
- `simple_qos_publisher.cpp`: Quality of Service (QoS) settings
- `simple_qos_subscriber.cpp`: QoS subscription example
- `simple_tf_kinematics.cpp`: TF (Transform) library usage
- `simple_turtlesim_kinematics.cpp`: Turtlesim integration example

### 9. `crobot_utils`
**Purpose**: Utility nodes and helper functions.

**Components**:
- **Safety Stop Node**: Collision avoidance system
  - Monitors laser scan data
  - Implements warning and danger zones
  - Automatically reduces speed or stops robot
  - Visualizes safety zones in RViz
  - Integrates with joystick turbo actions

**Features**:
- Configurable warning and danger distances
- State machine (FREE, WARNING, DANGER)
- Automatic speed reduction/restoration
- Visualization markers

## 🔧 Dependencies

### ROS 2 Packages:
- `rclcpp`, `rclpy`: ROS 2 client libraries
- `geometry_msgs`, `std_msgs`, `sensor_msgs`, `nav_msgs`: Standard message types
- `tf2_ros`, `tf2`: Transform library
- `robot_state_publisher`: Robot state publishing
- `xacro`: URDF macro processing
- `controller_manager`, `ros2_controllers`: ROS 2 Control framework
- `ros2_control`: Control hardware abstraction
- `twist_mux`: Velocity command multiplexing
- `joy`, `joy_teleop`: Joystick support
- `robot_localization`: EKF/UKF localization
- `nav2_amcl`: Adaptive Monte Carlo Localization
- `nav2_map_server`: Map server
- `nav2_lifecycle_manager`: Lifecycle management
- `slam_toolbox`: SLAM implementation
- `ros_gz_sim`, `ros_gz_bridge`: Gazebo/Ignition integration
- `gz_ros2_control` / `ign_ros2_control`: Gazebo control bridge
- `rviz2`: Visualization

### System Dependencies:
- ROS 2 (Humble or later)
- Gazebo/Ignition
- CMake
- Python 3
- Eigen3 (for C++ controllers)

## 🚀 Installation

### Prerequisites:
1. Install ROS 2 (Humble or Iron recommended)
2. Install Gazebo/Ignition:
   ```bash
   sudo apt install ros-$ROS_DISTRO-ros-gz-sim ros-$ROS_DISTRO-ros-gz-bridge
   ```
3. Install ROS 2 dependencies:
   ```bash
   sudo apt install \
     ros-$ROS_DISTRO-robot-state-publisher \
     ros-$ROS_DISTRO-joint-state-publisher-gui \
     ros-$ROS_DISTRO-xacro \
     ros-$ROS_DISTRO-controller-manager \
     ros-$ROS_DISTRO-ros2-control \
     ros-$ROS_DISTRO-ros2-controllers \
     ros-$ROS_DISTRO-twist-mux \
     ros-$ROS_DISTRO-joy \
     ros-$ROS_DISTRO-joy-teleop \
     ros-$ROS_DISTRO-robot-localization \
     ros-$ROS_DISTRO-nav2-amcl \
     ros-$ROS_DISTRO-nav2-map-server \
     ros-$ROS_DISTRO-nav2-lifecycle-manager \
     ros-$ROS_DISTRO-slam-toolbox \
     ros-$ROS_DISTRO-rviz2
   ```

## 🏗️ Building the Workspace

1. Navigate to the workspace root:
   ```bash
   cd /path/to/crobot
   ```

2. Source ROS 2 setup:
   ```bash
   source /opt/ros/$ROS_DISTRO/setup.bash
   ```

3. Install dependencies:
   ```bash
   rosdep update
   rosdep install --from-paths src --ignore-src -r -y
   ```

4. Build the workspace:
   ```bash
   colcon build
   ```

5. Source the workspace:
   ```bash
   source install/setup.bash
   ```

## 💻 Usage

### Launch Complete Robot Simulation

**With Localization (using pre-built map)**:
```bash
ros2 launch crobot_bringup simulated_robot.launch.py use_slam:=false
```

**With SLAM (creating new map)**:
```bash
ros2 launch crobot_bringup simulated_robot.launch.py use_slam:=true
```

### Launch Individual Components

**Robot in Gazebo only**:
```bash
ros2 launch crobot_description gazebo.launch.py world_name:=small_house
```

**Controller only**:
```bash
ros2 launch crobot_controller controller.launch.py use_simple_controller:=True use_python:=False
```

**Joystick teleoperation**:
```bash
ros2 launch crobot_controller joystick_teleop.launch.py
```

**Localization**:
```bash
ros2 launch crobot_localization global_localization.launch.py map_name:=small_house
```

**SLAM**:
```bash
ros2 launch crobot_mapping slam.launch.py
```

### Control the Robot

**Using Joystick**:
- Connect a joystick/gamepad
- Launch joystick teleop (included in main launch)
- Use joystick to control robot movement

**Using Command Line**:
```bash
ros2 topic pub /crobot_controller/cmd_vel geometry_msgs/msg/TwistStamped \
  "{header: {stamp: {sec: 0, nanosec: 0}, frame_id: 'base_footprint'}, \
   twist: {linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}}"
```

### View Robot in RViz

RViz is automatically launched with the main simulation. You can also launch it manually:
```bash
rviz2
```

Then add displays for:
- RobotModel
- LaserScan
- Map
- TF
- Odometry
- Markers (for safety zones)

### Run Examples

**Python Examples**:
```bash
# Publisher
ros2 run crobot_py_examples simple_publisher

# Subscriber (in another terminal)
ros2 run crobot_py_examples simple_subscriber
```

**C++ Examples**:
```bash
# Publisher
ros2 run crobot_cpp_examples simple_publisher

# Subscriber (in another terminal)
ros2 run crobot_cpp_examples simple_subscriber
```

## 🏛️ Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    crobot_bringup                            │
│                  (Main Orchestrator)                         │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   Gazebo     │   │  Controller  │   │ Joystick     │
│  Simulation  │   │   System     │   │  Teleop      │
└──────────────┘   └──────────────┘   └──────────────┘
        │                   │                   │
        │                   ▼                   │
        │          ┌─────────────────┐          │
        │          │ Simple/Noisy    │          │
        │          │ Controller      │          │
        │          └─────────────────┘          │
        │                   │                   │
        │                   ▼                   │
        │          ┌─────────────────┐          │
        │          │ Odometry       │          │
        │          │ Publishing     │          │
        │          └─────────────────┘          │
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Localization │   │   Mapping    │   │ Safety Stop  │
│   (EKF/AMCL) │   │   (SLAM)     │   │     Node     │
└──────────────┘   └──────────────┘   └──────────────┘
```

### Data Flow

1. **Sensor Data**:
   - Laser scan: `/scan` → Safety stop, SLAM, Localization
   - IMU: `/imu/out` → EKF, Kalman filter
   - Joint states: `/joint_states` → Controllers, Odometry

2. **Control Commands**:
   - Velocity commands: `/crobot_controller/cmd_vel` → Controllers
   - Joystick: `/joy` → Teleop → `/cmd_vel` → Controllers

3. **Localization**:
   - Odometry: `/crobot_controller/odom` → EKF, AMCL
   - Noisy odometry: `/crobot_controller/odom_noisy` → EKF
   - Filtered odometry: `/crobot_controller/odom_kalman` → EKF
   - IMU: `/imu/out` → EKF, Kalman filter

4. **Mapping**:
   - Laser scan: `/scan` → SLAM Toolbox
   - Odometry: `/crobot_controller/odom` → SLAM Toolbox
   - Map: `/map` ← SLAM Toolbox / Map Server

### TF Tree

```
map
 └── odom
      └── base_footprint
            └── base_link
                  ├── imu_link
                  ├── laser_link
                  ├── left_wheel_link
                  ├── right_wheel_link
                  ├── caster_front_link
                  └── caster_rear_link
```

## ⚙️ Configuration

### Controller Parameters

Edit `crobot_controller/config/crobot_controllers.yaml`:
- Wheel radius: `0.033` m
- Wheel separation: `0.17` m
- Velocity limits: Linear `±0.7` m/s, Angular `±8.5` rad/s
- Acceleration limits: Configurable

### Localization Parameters

**EKF Configuration** (`crobot_localization/config/ekf.yaml`):
- Frequency: `30.0` Hz
- Two-dimensional mode: `true`
- Process noise covariance: Configurable 15x15 matrix
- Sensor fusion: Odometry + IMU

**AMCL Configuration** (`crobot_localization/config/amcl.yaml`):
- Particle filter parameters
- Laser model parameters
- Motion model parameters

### Safety Stop Parameters

Configured in `safety_stop.py`:
- Warning distance: `0.6` m (default)
- Danger distance: `0.2` m (default)
- Scan topic: `/scan` (default)

### SLAM Parameters

Edit `crobot_mapping/config/slam_toolbox.yaml`:
- SLAM algorithm parameters
- Map resolution
- Scan matching parameters

## 📚 Examples

### Running Python Examples

All examples are executable nodes. Run them in separate terminals:

```bash
# Terminal 1: Publisher
ros2 run crobot_py_examples simple_publisher

# Terminal 2: Subscriber
ros2 run crobot_py_examples simple_subscriber

# Terminal 3: Service Server
ros2 run crobot_py_examples simple_service_server

# Terminal 4: Service Client
ros2 run crobot_py_examples simple_service_client
```

### Running C++ Examples

Same pattern as Python examples:

```bash
ros2 run crobot_cpp_examples simple_publisher
ros2 run crobot_cpp_examples simple_subscriber
```

### Custom Message/Service/Action Usage

**Using Custom Service**:
```bash
# Terminal 1: Service Server
ros2 run crobot_py_examples simple_service_server

# Terminal 2: Service Client
ros2 service call /add_two_ints crobot_msgs/srv/AddTwoInts "{a: 5, b: 3}"
```

**Using Custom Action**:
```bash
# Terminal 1: Action Server
ros2 run crobot_py_examples simple_action_server

# Terminal 2: Action Client
ros2 action send_goal /fibonacci crobot_msgs/action/Fibonacci "{order: 10}"
```

## 🧪 Testing

Run tests (if available):
```bash
colcon test
colcon test-result --verbose
```

## 🐛 Troubleshooting

### Common Issues

1. **Gazebo not launching**:
   - Check ROS 2 distribution compatibility
   - Verify `ros_gz_sim` is installed
   - Check world file paths

2. **Controller not responding**:
   - Verify `controller_manager` is running
   - Check controller configuration
   - Ensure joint states are being published

3. **Localization not working**:
   - Verify map file exists
   - Check TF tree is complete
   - Ensure odometry is being published

4. **SLAM not creating map**:
   - Verify laser scan is being published
   - Check SLAM configuration
   - Ensure robot is moving

## 📝 Notes

- The project supports both ROS 2 Humble (Ignition) and Iron (Gazebo)
- Controllers are available in both C++ and Python implementations
- The noisy controller is useful for testing localization robustness
- Safety stop automatically reduces speed when obstacles are detected
- Pre-built maps are available for quick testing

## 👥 Contributors

- **Antonio Brandi** (antonio.brandi@outlook.it) - Maintainer
- **Bakel Bakel** (begededum4bakel@gmail.com) - Developer

## 📄 License

Apache 2.0 License

---

**Note**: This is a comprehensive ROS 2 mobile robot project suitable for education, research, and development. The codebase includes both production-ready components and educational examples.
