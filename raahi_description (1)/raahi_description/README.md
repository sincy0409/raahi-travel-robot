# RAAHI - ROS 2 simulation package

Targets ROS 2 Jazzy with Gazebo Harmonic on Ubuntu 24.04.
Not yet run in ROS or Gazebo: expect to fix or tune something on first launch.

## Build
    mkdir -p ~/raahi_ws/src && cd ~/raahi_ws/src
    unzip ~/Downloads/raahi_description.zip
    cd ~/raahi_ws
    source /opt/ros/jazzy/setup.bash
    rosdep install --from-paths src --ignore-src -r -y
    colcon build --symlink-install
    source install/setup.bash

## View the model and move the joints (RViz)
    ros2 launch raahi_description display.launch.py
In RViz set Fixed Frame to base_footprint, then Add > RobotModel and set
Description Topic to /robot_description.

## Simulate (Gazebo)
    ros2 launch raahi_description gazebo.launch.py
Drive, from a second terminal (source the workspace first):

    ros2 run teleop_twist_keyboard teleop_twist_keyboard

Move the camera or neck (radians):

    ros2 topic pub --once /camera_pan/cmd_pos std_msgs/msg/Float64 "{data: 0.8}"

The world has a 15 degree ramp ahead, logs to the left and rocks to the right.

## Topics
/cmd_vel /odom /tf /joint_states /imu /gps/fix /sonar/scan /camera/image_raw

## What is simplified
- Rebuilt from the written design; it is not an exact copy of the earlier 3D model.
- Masses (6 kg total) and inertias are estimates. Replace them with measured values.
- The sonar is simulated as a narrow 2D laser scan, not a real ultrasonic sensor.
- Suspension springs and tyre friction are first guesses.
- Wheel effort limit is 1.2 N.m, which is not a motor rating. Do not use this
  simulation to choose motors.
- Collision shapes are boxes and cylinders, so tyre tread has no physical effect.
