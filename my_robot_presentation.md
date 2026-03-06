# 🤖 my_robot — Full Project Presentation
### ROS Noetic + Gazebo | Differential Drive Robot with LiDAR Obstacle Avoidance

---

## 📋 Table of Contents
1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [Installing the Linux Environment](#3-installing-the-linux-environment)
4. [Setting Up the ROS Workspace](#4-setting-up-the-ros-workspace)
5. [Project File Structure](#5-project-file-structure)
6. [File-by-File Deep Dive](#6-file-by-file-deep-dive)
   - [package.xml](#61-packagexml)
   - [CMakeLists.txt](#62-cmakeliststxt)
   - [my_robot.urdf](#63-my_roboturdf)
   - [obstacles.world](#64-obstaclesworld)
   - [simulation.launch](#65-simulationlaunch)
   - [teleop.launch](#66-teleoplaunch)
   - [obstacle_avoidance.py](#67-obstacle_avoidancepy)
7. [How to Launch the Project](#7-how-to-launch-the-project)
8. [ROS Communication Architecture](#8-ros-communication-architecture)
9. [Obstacle Avoidance — Decision Logic Explained](#9-obstacle-avoidance--decision-logic-explained)
10. [Key Concepts Glossary](#10-key-concepts-glossary)

---

## 1. Project Overview

**my_robot** is a simulated differential-drive mobile robot built for ROS (Robot Operating System) and Gazebo. The robot:

- **Drives itself autonomously** through an obstacle-filled arena
- **Detects obstacles** using a simulated 360° LiDAR sensor
- **Avoids collisions** reactively by turning towards the clearest path
- Can also be **controlled manually** via keyboard (teleop mode)

> [!IMPORTANT]
> This project runs on **Ubuntu 20.04 (Linux)** with **ROS Noetic**. It does NOT run natively on macOS or Windows — a Linux environment is required.

---

## 2. Technology Stack

| Tool | Purpose |
|------|---------|
| **Ubuntu 20.04 LTS** | Operating System required for ROS Noetic |
| **ROS Noetic** | Robot Operating System — middleware for robot software |
| **Gazebo 11** | Physics-based 3D robot simulator |
| **Python 3** | Language for the obstacle avoidance node |
| **URDF** | XML format to describe the robot's physical structure |
| **SDF (Simulation Description Format)** | Format for the 3D simulation world |
| **catkin** | ROS build system (based on CMake) |

---

## 3. Installing the Linux Environment

### Option A — Native Ubuntu Installation
Install Ubuntu 20.04 LTS from [ubuntu.com](https://ubuntu.com/download/desktop) on a dedicated machine or dual-boot.

### Option B — Virtual Machine (Recommended for Beginners)
1. Download and install **VirtualBox** from [virtualbox.org](https://www.virtualbox.org)
2. Download the **Ubuntu 20.04** ISO
3. Create a VM with at least: **4 GB RAM**, **40 GB disk**, **3D acceleration enabled**

### Option C — WSL2 on Windows (Advanced)
Windows Subsystem for Linux 2 with an X-server (e.g., VcXsrv) can work but GUI support is complex.

---

### 3.1 Install ROS Noetic

Open a terminal in Ubuntu and run these commands **one by one**:

```bash
# Step 1: Configure your sources list
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

# Step 2: Add the ROS GPG key
sudo apt install curl -y
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

# Step 3: Update package index
sudo apt update

# Step 4: Install ROS Noetic (full desktop version with Gazebo)
sudo apt install ros-noetic-desktop-full -y

# Step 5: Initialize rosdep (dependency manager)
sudo rosdep init
rosdep update

# Step 6: Add ROS to your shell environment (so every terminal knows about ROS)
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Step 7: Install Python tools and catkin
sudo apt install python3-rosinstall python3-rosinstall-generator python3-wstool build-essential -y
sudo apt install python3-catkin-tools -y
```

### 3.2 Install Additional Dependencies

```bash
# Gazebo ROS packages
sudo apt install ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control -y

# Robot state publisher and joint state publisher
sudo apt install ros-noetic-robot-state-publisher ros-noetic-joint-state-publisher -y

# Teleop keyboard controller
sudo apt install ros-noetic-teleop-twist-keyboard -y

# RViz (optional visualization tool)
sudo apt install ros-noetic-rviz -y
```

---

## 4. Setting Up the ROS Workspace

```bash
# Step 1: Create a catkin workspace
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin_make

# Step 2: Source the workspace
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Step 3: Copy the my_robot package into the workspace
cp -r /path/to/my_robot ~/catkin_ws/src/

# Step 4: Install all ROS dependencies automatically
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src -r -y

# Step 5: Build the workspace
catkin_make

# Step 6: Make the Python script executable
chmod +x ~/catkin_ws/src/my_robot/scripts/obstacle_avoidance.py
```

> [!TIP]
> After every terminal restart, run `source ~/catkin_ws/devel/setup.bash` OR add it to `~/.bashrc` once (done above).

---

## 5. Project File Structure

```
my_robot/
├── package.xml                    ← ROS package metadata & dependencies
├── CMakeLists.txt                 ← Build instructions for catkin
│
├── urdf/
│   └── my_robot.urdf              ← Robot body description (shape, joints, sensors)
│
├── worlds/
│   └── obstacles.world            ← Gazebo 3D simulation environment
│
├── launch/
│   ├── simulation.launch          ← Launches Gazebo + robot + avoidance node
│   └── teleop.launch              ← Launches keyboard manual control
│
└── scripts/
    └── obstacle_avoidance.py      ← Python brain: reads LiDAR, publishes velocity
```

---

## 6. File-by-File Deep Dive

---

### 6.1 `package.xml`

**What it is:** The ROS package manifest. Every ROS package needs this file.

**What it declares:**
- Package name: `my_robot`
- Version: `1.0.0`  
- Description: what this package does
- **Dependencies** — other ROS packages this project needs:

| Dependency | Why it's needed |
|-----------|----------------|
| `rospy` | Python interface to ROS |
| `std_msgs` | Standard message types |
| `sensor_msgs` | For `LaserScan` (LiDAR data) |
| `geometry_msgs` | For `Twist` (velocity commands) |
| `gazebo_ros` | ROS-Gazebo bridge plugins |
| `robot_state_publisher` | Publishes TF tree from URDF |
| `joint_state_publisher` | Publishes joint angles |
| `teleop_twist_keyboard` | Keyboard control node |

```xml
<package format="2">
  <name>my_robot</name>
  <version>1.0.0</version>
  <description>A simple differential drive robot with LiDAR-based obstacle avoidance.</description>

  <depend>rospy</depend>
  <depend>sensor_msgs</depend>   <!-- LaserScan messages -->
  <depend>geometry_msgs</depend> <!-- Twist messages -->
  <depend>gazebo_ros</depend>    <!-- Gazebo plugins -->
  ...
</package>
```

---

### 6.2 `CMakeLists.txt`

**What it is:** Build configuration for the catkin build system. Tells catkin:
1. Which ROS packages are required (`find_package`)
2. Which Python scripts to install
3. Which folders (launch, urdf, worlds) to install

```cmake
cmake_minimum_required(VERSION 3.0.2)
project(my_robot)

find_package(catkin REQUIRED COMPONENTS
  rospy sensor_msgs geometry_msgs gazebo_ros
)

# Install the Python node
catkin_install_python(PROGRAMS
  scripts/obstacle_avoidance.py
  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)

# Install launch, urdf, world files
install(DIRECTORY launch/ urdf/ worlds/ ...)
```

> [!NOTE]
> Since this is a pure Python project (no C++), most of CMakeLists.txt is just installing files into the right place.

---

### 6.3 `my_robot.urdf`

**What it is:** The **Unified Robot Description Format** — an XML file describing:
- The **physical structure** of the robot (links = rigid bodies)
- The **connections** between them (joints)
- **Visual appearance** (shapes + colors)
- **Collision geometry** (for physics simulation)
- **Inertial properties** (mass, moments of inertia for realistic physics)
- **Gazebo plugins** (what makes the robot actually move and sense)

#### Robot Links (Physical Parts)

| Link | Shape | Size | Color | Purpose |
|------|-------|------|-------|---------|
| `base_footprint` | Empty | — | — | Ground reference point |
| `base_link` | Box | 30×30×10 cm | Blue | Main chassis/body |
| `left_wheel` | Cylinder | r=5cm, l=4cm | Black | Left drive wheel |
| `right_wheel` | Cylinder | r=5cm, l=4cm | Black | Right drive wheel |
| `caster_wheel` | Sphere | r=2.5cm | Grey | Rear passive balance wheel |
| `lidar_link` | Cylinder | r=4cm, l=3cm | Red | LiDAR sensor mount |

#### Robot Joints (Connections)

| Joint | Type | Parent → Child | Meaning |
|-------|------|----------------|---------|
| `base_footprint_joint` | fixed | `base_footprint` → `base_link` | Anchors chassis 10cm above ground |
| `left_wheel_joint` | **continuous** | `base_link` → `left_wheel` | Can spin freely, at (+5, +17, -5) cm |
| `right_wheel_joint` | **continuous** | `base_link` → `right_wheel` | Can spin freely, at (+5, -17, -5) cm |
| `caster_joint` | fixed | `base_link` → `caster_wheel` | Passive caster at rear (-12cm) |
| `lidar_joint` | fixed | `base_link` → `lidar_link` | LiDAR on top (+6.5cm) |

> [!NOTE]
> **Continuous joints** can rotate endlessly (like wheels). **Fixed joints** don't move — they just lock two parts together.

#### How Inertia is Declared (Example — base_link)

```xml
<inertial>
  <mass value="5.0"/>            <!-- 5 kg body -->
  <inertia ixx="0.0108" ixy="0" ixz="0"
           iyy="0.0108" iyz="0"
           izz="0.0150"/>        <!-- Resistance to rotation -->
</inertial>
```

The 3×3 inertia tensor tells the physics engine how hard it is to rotate the body around each axis (X, Y, Z).

#### Gazebo Plugins in the URDF

**Differential Drive Plugin** — Makes the robot move:
```xml
<plugin name="differential_drive_controller" filename="libgazebo_ros_diff_drive.so">
  <leftJoint>left_wheel_joint</leftJoint>
  <rightJoint>right_wheel_joint</rightJoint>
  <wheelSeparation>0.34</wheelSeparation>  <!-- 34 cm between wheels -->
  <wheelDiameter>0.1</wheelDiameter>       <!-- 10 cm diameter -->
  <commandTopic>cmd_vel</commandTopic>     <!-- Listens to /cmd_vel -->
  <odometryTopic>odom</odometryTopic>      <!-- Publishes position on /odom -->
  <updateRate>20</updateRate>              <!-- 20 updates per second -->
</plugin>
```

**LiDAR Sensor Plugin** — Simulates a 360° laser scanner:
```xml
<sensor type="ray" name="lidar_sensor">
  <update_rate>10</update_rate>   <!-- 10 scans per second -->
  <ray>
    <scan>
      <horizontal>
        <samples>360</samples>      <!-- 360 laser beams, one per degree -->
        <min_angle>-3.14159</min_angle>  <!-- Full 360° sweep -->
        <max_angle>3.14159</max_angle>
      </horizontal>
    </scan>
    <range>
      <min>0.12</min>   <!-- Can't detect closer than 12 cm -->
      <max>10.0</max>   <!-- Can detect up to 10 meters -->
    </range>
    <noise>
      <type>gaussian</type>
      <stddev>0.01</stddev>  <!-- Realistic noise: ±1 cm -->
    </noise>
  </ray>
  <plugin filename="libgazebo_ros_laser.so">
    <topicName>scan</topicName>  <!-- Publishes to /scan -->
  </plugin>
</sensor>
```

---

### 6.4 `obstacles.world`

**What it is:** An SDF (Simulation Description Format) XML file that defines the **3D environment** inside Gazebo.

**Contains:**
- A sun (lighting)
- A ground plane
- 6 static obstacles the robot must navigate around

#### Obstacle Layout

| Obstacle | Shape | Position (x, y) | Color | Notes |
|----------|-------|-----------------|-------|-------|
| `obstacle_1` | Box (0.5×0.5×1.0m) | (2.0, -1.0) | Red | Front-right |
| `obstacle_2` | Cylinder (r=0.3, h=1.0m) | (2.5, 1.5) | Green | Front-left |
| `obstacle_3` | Box (2.0×0.3×1.0m) | (4.0, 0.0) | Blue | Wide wall, rotated 17° |
| `obstacle_4` | Box (0.4×0.4×0.5m) | (1.0, 0.5) | Orange | Close to start |
| `obstacle_5` | Cylinder (r=0.25, h=0.8m) | (3.0, -2.0) | Purple | Right side |
| `obstacle_6` | Box (0.8×0.8×1.0m) | (5.5, 1.0) | Teal | Far ahead, rotated 34° |

All obstacles are **static** (`<static>true</static>`) — they don't move when the robot bumps them.

```xml
<!-- Example: Obstacle 1 -->
<model name="obstacle_1">
  <static>true</static>
  <pose>2.0 -1.0 0.5 0 0 0</pose>     <!-- x=2, y=-1, z=0.5 (half height off ground) -->
  <link name="link">
    <collision name="collision">
      <geometry><box><size>0.5 0.5 1.0</size></box></geometry>
    </collision>
    <visual name="visual">
      <geometry><box><size>0.5 0.5 1.0</size></box></geometry>
      <material>
        <ambient>0.8 0.2 0.2 1</ambient>   <!-- Red color (R=0.8, G=0.2, B=0.2) -->
      </material>
    </visual>
  </link>
</model>
```

---

### 6.5 `simulation.launch`

**What it is:** The **master launch file** — running this single command starts the entire system.

**What it launches (in order):**

```
roslaunch my_robot simulation.launch
                    │
                    ├─► Gazebo Simulator  (loads obstacles.world)
                    ├─► spawn_model       (places my_robot.urdf inside Gazebo)
                    ├─► robot_state_publisher (broadcasts TF coordinate frames)
                    └─► obstacle_avoidance.py (the Python AI brain)
```

#### Key Parameters Set in This File

```xml
<!-- These can be changed directly here to tune behavior -->
<param name="safe_distance" value="0.5"/>   <!-- Stop if obstacle within 0.5m -->
<param name="forward_speed" value="0.3"/>   <!-- Drive at 0.3 m/s -->
<param name="turn_speed"    value="0.5"/>   <!-- Turn at 0.5 rad/s -->
```

#### Gazebo Arguments

```xml
<include file="$(find gazebo_ros)/launch/empty_world.launch">
  <arg name="world_name" value="$(arg world)"/>  <!-- Our obstacles world -->
  <arg name="paused"     value="false"/>          <!-- Start immediately -->
  <arg name="use_sim_time" value="true"/>          <!-- Use simulation clock -->
  <arg name="gui"        value="true"/>            <!-- Show the 3D Gazebo window -->
</include>
```

---

### 6.6 `teleop.launch`

**What it is:** A **manual control** launch file. Instead of letting the AI drive, you use your keyboard.

```xml
<launch>
  <node name="teleop_twist_keyboard"
        pkg="teleop_twist_keyboard"
        type="teleop_twist_keyboard.py"
        output="screen"/>
</launch>
```

#### Keyboard Controls

| Key | Action |
|-----|--------|
| `i` | Move forward |
| `,` | Move backward |
| `j` | Turn left |
| `l` | Turn right |
| `k` | Stop |
| `q` / `z` | Increase / decrease max speed |

> [!WARNING]
> If both `simulation.launch` (which starts obstacle_avoidance) and `teleop.launch` are running at the same time, they will **fight over /cmd_vel**. Kill the avoidance node first:
> ```bash
> rosnode kill /obstacle_avoidance
> ```

---

### 6.7 `obstacle_avoidance.py`

**What it is:** The **brain** of the robot — a Python ROS node that reads sensor data and decides how to move.

#### Class Structure

```python
class ObstacleAvoidance:
    def __init__(self):        # Set up node, publisher, subscriber, parameters
    def scan_callback(msg):    # Called every time new LiDAR data arrives
    def avoid_obstacles():     # Decision logic — what speed/direction to command
    def run():                 # Main loop at 10 Hz
```

#### How It Connects to ROS

```
/scan  (LaserScan)  ──►  scan_callback()  ──►  regions{}  ──►  avoid_obstacles()  ──►  /cmd_vel (Twist)
   ↑                                                                                         ↓
LiDAR Sensor Plugin                                                              Diff Drive Plugin
(Gazebo URDF)                                                                    (Gazebo URDF)
```

#### Parameters (Tunable)

```python
self.safe_distance = rospy.get_param('~safe_distance', 0.5)  # meters
self.forward_speed = rospy.get_param('~forward_speed', 0.3)  # m/s
self.turn_speed    = rospy.get_param('~turn_speed',    0.5)  # rad/s
```

These are set in `simulation.launch` via `<param>` tags, meaning you can tune them **without changing the Python code**.

#### LiDAR Scan Processing — `scan_callback()`

The LiDAR publishes **360 range readings** (one per degree). The callback divides them into 3 regions:

```
        FRONT (135°→225°)
              ↑
    LEFT      │      RIGHT
   (225°→315°)│(45°→135°)
              │
          [ROBOT]
```

```python
quarter = num_ranges // 4   # = 90 for a 360-sample scan

# Front: indices 135 to 225 (90° arc straight ahead)
front_ranges = msg.ranges[quarter + quarter//2 : 3*quarter - quarter//2]

# Left: indices 225 to 315
left_ranges  = msg.ranges[3*quarter - quarter//2 : 3*quarter + quarter//2]

# Right: indices 45 to 135
right_ranges = msg.ranges[quarter//2 : quarter + quarter//2]

# Take the MINIMUM distance in each region (closest obstacle)
self.regions['front'] = min(front_ranges)
self.regions['left']  = min(left_ranges)
self.regions['right'] = min(right_ranges)
```

The `clamp()` helper replaces `inf` and `NaN` values (no obstacle measured) with `range_max` (10 m) so they don't cause errors.

---

## 9. Obstacle Avoidance — Decision Logic Explained

The `avoid_obstacles()` method runs 10 times per second and uses simple **if-elif-else** reactive logic:

```
┌─────────────────────────────────────────────────────────────┐
│                   OBSTACLE AVOIDANCE LOGIC                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Is front > 0.5 m ?                                          │
│       YES ──► FORWARD  (linear.x = 0.3 m/s)                 │
│       NO  ──► Is left > right ?                              │
│                    YES ──► TURN LEFT  (angular.z = +0.5)     │
│                    NO  ──► TURN RIGHT (angular.z = -0.5)     │
│                    (All same) ──► SPIN LEFT (fallback)       │
└──────────────────────────────────────────────────────────────┘
```

```python
cmd = Twist()   # All zeros by default = stop

if front > self.safe_distance:
    # CASE 1: Clear ahead → drive forward
    cmd.linear.x = self.forward_speed    # +0.3 m/s
    cmd.angular.z = 0.0

elif left > right:
    # CASE 2: Obstacle ahead, more space on left → turn left
    cmd.linear.x = 0.0
    cmd.angular.z = +self.turn_speed     # +0.5 rad/s (counter-clockwise)

elif right >= left:
    # CASE 3: More space on right (or equal) → turn right
    cmd.linear.x = 0.0
    cmd.angular.z = -self.turn_speed     # -0.5 rad/s (clockwise)

else:
    # CASE 4: Surrounded → spin in place
    cmd.angular.z = +self.turn_speed

self.cmd_vel_pub.publish(cmd)            # Send command to robot
```

#### The `Twist` Message Structure

```
geometry_msgs/Twist:
  linear:
    x: 0.3    ← forward/backward speed (m/s). Positive = forward.
    y: 0.0    ← sideways (not used for differential drive)
    z: 0.0    ← vertical (not applicable)
  angular:
    x: 0.0
    y: 0.0
    z: 0.5    ← rotation speed (rad/s). Positive = left turn.
```

---

## 8. ROS Communication Architecture

```mermaid
graph LR
    A[Gazebo Simulator] -- /scan LaserScan --> B[obstacle_avoidance Node]
    B -- /cmd_vel Twist --> A
    A -- /odom Odometry --> C[robot_state_publisher]
    C -- /tf TF Tree --> D[RViz / Visualization]
    E[teleop_twist_keyboard] -- /cmd_vel Twist --> A
```

| Topic | Message Type | Publisher | Subscriber | Data |
|-------|-------------|-----------|------------|------|
| `/scan` | `sensor_msgs/LaserScan` | LiDAR plugin (Gazebo) | `obstacle_avoidance` | 360 distance readings |
| `/cmd_vel` | `geometry_msgs/Twist` | `obstacle_avoidance` or teleop | Diff drive plugin (Gazebo) | Linear+angular velocity |
| `/odom` | `nav_msgs/Odometry` | Diff drive plugin | robot_state_publisher | Robot position estimate |
| `/tf` | `tf2_msgs/TFMessage` | robot_state_publisher | RViz | Coordinate frame tree |

---

## 7. How to Launch the Project

### Full Simulation (Autonomous Mode)

```bash
# Terminal 1: Launch everything
roslaunch my_robot simulation.launch
```

This opens:
- **Gazebo** with 6 colorful obstacles
- The blue robot spawned at origin
- Obstacle avoidance running automatically

### Manual Control (Teleop Mode)

```bash
# Terminal 1: Start Gazebo + robot (but kill the AI first)
roslaunch my_robot simulation.launch

# Terminal 2: Kill the AI node
rosnode kill /obstacle_avoidance

# Terminal 3: Start keyboard control
roslaunch my_robot teleop.launch
```

### Useful Monitoring Commands

```bash
# See all active ROS nodes
rosnode list

# See all active ROS topics
rostopic list

# Watch live /scan data
rostopic echo /scan

# Watch live velocity commands
rostopic echo /cmd_vel

# See message flow rates
rostopic hz /scan        # Should be ~10 Hz
rostopic hz /cmd_vel     # Should be ~10 Hz

# Visualize in RViz
rviz
```

---

## 10. Key Concepts Glossary

| Term | Definition |
|------|-----------|
| **ROS** | Robot Operating System — a framework of tools, libraries, and conventions for building robot software |
| **Node** | A single executable program in ROS. Each node does one specific job |
| **Topic** | A named channel for publishing/subscribing data between nodes |
| **Publisher** | A node that sends data on a topic |
| **Subscriber** | A node that receives data from a topic |
| **Message** | The data format sent on a topic (e.g., `LaserScan`, `Twist`) |
| **Launch file** | XML file that starts multiple nodes and sets parameters at once |
| **URDF** | XML format describing a robot's physical body (links, joints, sensors) |
| **Gazebo** | A 3D physics simulator used to test robots virtually |
| **LiDAR** | Light Detection And Ranging — a sensor that measures distances using laser beams |
| **LaserScan** | ROS message containing an array of distance readings from a LiDAR |
| **Twist** | ROS message for velocity: linear speed + angular rotation rate |
| **Differential Drive** | Robot locomotion using two independently-controlled wheels |
| **TF** | Transform library — tracks positions/orientations of all robot parts |
| **catkin** | The build system for ROS packages (based on CMake) |
| **roslaunch** | Command to run a `.launch` file |
| **rosnode** | Command-line tool to inspect/kill ROS nodes |
| **rostopic** | Command-line tool to inspect ROS topics and their data |
| **rosdep** | Tool that automatically installs ROS dependencies |
| **Odometry** | Estimating a robot's position by tracking wheel rotations |
| **SDF** | Simulation Description Format — Gazebo's world file format |
| **Reactive Control** | Behavior based directly on sensor input without planning ahead |
