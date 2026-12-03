# ROS 2 Turtlesim Custom Controller

A custom ROS 2 Jazzy Python node (rclpy) developed on Ubuntu 24.04 LTS to autonomously control a simulated mobile robot in turtlesim.

## Key Features
- *Autonomous Trajectory Control:* Publishes geometry_msgs/msg/Twist velocity commands (linear.x and angular.z) at 2 Hz to /turtle1/cmd_vel.
- *Clean ROS 2 Node Architecture:* Built using standard object-oriented rclpy.node.Node publisher patterns.

## Tech Stack
- *Middleware:* ROS 2 Jazzy Jalisco
- *Language:* Python 3 (rclpy, geometry_msgs)
- *OS:* Ubuntu 24.04 LTS

## How to Run
```bash
# Terminal 1: Launch simulator
ros2 run turtlesim turtlesim_node

# Terminal 2: Run custom controller node
ros2 run my_robot_controller draw_circle
