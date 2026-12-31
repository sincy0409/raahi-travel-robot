# RAAHI Travel Robot

RAAHI Travel Robot is a ROS 2-based robotic companion project for travel and trekking. The repository includes a URDF robot description, Gazebo simulation assets, launch configuration, a browser-based 3D viewer, and supporting project materials.

## Features

- Differential wheel base with simulated suspension and terrain navigation
- Pan-and-tilt camera assembly
- IMU, GPS, sonar, and simulated camera sensors
- ROS 2 control topics for velocity and joint commands
- RViz visualization and Gazebo simulation support
- Interactive browser-based 3D model viewer

## Repository Contents

- `raahi_description (1)/raahi_description/` - ROS 2 package for the RAAHI robot
- `raahi.urdf` - standalone robot URDF model
- `RAAHI 3D viewer.html` - browser-based interactive 3D viewer
- `RAAHI 3D viewer.md` - notes for the 3D viewer
- `raahi_description (1)/raahi_description/worlds/` - Gazebo terrain world
- `raahi_description (1)/raahi_description/meshes/` - STL robot mesh files
- `Screen Recording 2026-12-29 151627.mp4` - project demonstration recording
- `RAAHI_Travel_Trekking_Companion_Presentation (1).pptx` - project presentation
- `raahi pdf.pdf` - project PDF

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic
- `colcon`
- `rosdep`

## Build the ROS 2 Package

```bash
mkdir -p ~/raahi_ws/src
cd ~/raahi_ws/src
cp -r "/path/to/raahi-travel-robot/raahi_description (1)/raahi_description" .
cd ~/raahi_ws

source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

## Run in RViz

```bash
source /opt/ros/jazzy/setup.bash
source ~/raahi_ws/install/setup.bash
ros2 launch raahi_description display.launch.py
```

In RViz, set the fixed frame to `base_footprint`, add a `RobotModel`, and use `/robot_description` as the description topic.

## Run in Gazebo

```bash
source /opt/ros/jazzy/setup.bash
source ~/raahi_ws/install/setup.bash
ros2 launch raahi_description gazebo.launch.py
```

For keyboard control in a second terminal:

```bash
source /opt/ros/jazzy/setup.bash
source ~/raahi_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

## Browser 3D Viewer

Open `RAAHI 3D viewer.html` in a modern browser to inspect the interactive 3D model and controls.

## Simulation Topics

- `/cmd_vel`
- `/odom`
- `/tf`
- `/joint_states`
- `/imu`
- `/gps/fix`
- `/sonar/scan`
- `/camera/image_raw`

## Notes

The Gazebo model is a simplified representation. Its masses, inertias, suspension values, tyre friction, wheel torque limit, and collision shapes are estimates and may require tuning before the robot is used outside simulation.
