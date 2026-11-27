# Pose Navigation with ROS 2 Actions, Components and tf2

Research Track 2, Assignment 1. University of Genoa.

<div align="center">

https://github.com/user-attachments/assets/4ca848a8-a43a-407c-9754-8701e1ae2e2d

</div>

## Summary

This package moves a differential-drive robot in Gazebo to a target pose `(x, y, θ)`.
The user enters the pose in a terminal UI.
An action server drives the robot with a proportional controller.
The server gets the robot pose from tf2.
The user can cancel the goal at any time.

**Stack:** ROS 2 Humble, C++ (`rclcpp`, `rclcpp_action`, `rclcpp_components`), Python (`rclpy`), tf2, Gazebo (`ros_gz`).

## Architecture

```
┌─────────────┐     /target_pose      ┌──────────────────────┐
│   ui_node   │ ─────────────────────>│  PoseClientComponent │
│  (Python)   │     /cancel_goal      │                      │
└─────────────┘ ─────────────────────>│  Action client       │
                                      └──────────┬───────────┘
                                                 │  move_to_pose
                                                 │  (action)
                                      ┌──────────▼───────────┐
                                      │  PoseServerComponent │
                                      │                      │
                                      │  Action server       │
                                      │  tf2 listener        │◀──── /tf (odom → base_footprint)
                                      │  /cmd_vel publisher  │────▶ Gazebo DiffDrive
                                      └──────────────────────┘
```

| Node | Function |
|---|---|
| `ui_node` (Python) | Reads user commands. Publishes `/target_pose` (`Pose2D`) and `/cancel_goal` (`Bool`). |
| `PoseClientComponent` (C++) | Sends each target pose as a `move_to_pose` goal. Cancels the active goal first. |
| `PoseServerComponent` (C++) | Runs the control loop. Publishes `/cmd_vel` and feedback at 10 Hz. |

The two C++ nodes are composable nodes.
`architecture.launch.py` loads both into one multi-threaded container (`component_container_mt`).
`component_server.launch.py` loads the server alone. No code change is necessary.

### Action interface (`MovePose.action`)

```
# Goal
float64 target_x
float64 target_y
float64 target_theta
---
# Result
bool success
---
# Feedback
float64 current_x
float64 current_y
float64 current_theta
```

## Controller

For each accepted goal, the server starts a new thread. The thread runs the loop below at 10 Hz.

1. **Position phase.** If the distance `d` to the target is more than 0.1 m:
   `v = min(0.5·d, 0.5)` m/s, `ω = 1.0·Δψ` rad/s. `Δψ` is the heading error to the target point.
2. **Orientation phase.** If `d ≤ 0.1` m: `v = 0`, `ω = 1.0·Δθ` rad/s.
   The goal succeeds when `|Δθ| < 0.05` rad (approximately 3°).

The robot pose comes from `lookupTransform("odom", "base_footprint")`.
The server wraps all angle errors to `[-π, π]`. Thus the robot always turns the shorter way.
If the tf2 lookup fails, the server logs a warning and tries again in the next cycle.
At each cycle, the server checks for a cancel request. On cancel, it stops the robot and ends the goal.

## Design decisions

| Decision | Reason |
|---|---|
| Action, not service | Navigation takes time. The caller must get feedback and must be able to cancel. |
| Action, not topics | The action protocol supplies goal status, result and cancel. With topics, this logic must be written by hand. |
| tf2, not an `/odom` subscription | The controller uses only the `odom` frame. A different localization source needs no controller change. |
| Composable nodes | Both nodes can run in one process or in separate processes. The launch file sets this, not the code. |
| Multi-threaded executor and one thread for each goal | The control loop does not block the executor. The server receives cancel requests while the robot moves. |
| Proportional controller | Simple to verify. Sufficient for low-speed motion without obstacles. |

## Build and run

**Requirements:** Ubuntu 22.04, ROS 2 Humble, Gazebo with `ros_gz_sim` and `ros_gz_bridge`.

> **WSL:** In each terminal, set `export LIBGL_ALWAYS_SOFTWARE=1` before you start the simulation.

1. Get the source and build the package:

   ```bash
   mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
   git clone -b assignment https://github.com/IloPinci/Research_Track_2-Unige.git
   cd ~/ros2_ws
   source /opt/ros/humble/setup.bash
   colcon build --packages-select a1_pkg
   ```

2. In each new terminal, source the workspace:

   ```bash
   source ~/ros2_ws/install/setup.bash
   ```

3. Terminal 1. Start the simulation (empty world):

   ```bash
   ros2 launch a1_pkg spawn_robot.launch.py world:=world_empty.sdf
   ```

4. Terminal 2. Start the action server and client:

   ```bash
   ros2 launch a1_pkg architecture.launch.py
   ```

5. Terminal 3. Start the UI:

   ```bash
   ros2 run a1_pkg ui_node.py
   ```

### UI commands

| Input | Result |
|---|---|
| `X Y THETA` (example: `5.0 3.0 1.57`) | Sends a goal. Units: m, m, rad. |
| `c` | Cancels the active goal. |
| `h` | Shows the help. |
| `q` | Stops the UI. |

To send a goal without the UI:

```bash
ros2 action send_goal /move_to_pose a1_pkg/action/MovePose \
  "{target_x: 5.0, target_y: 3.0, target_theta: 1.57}"
```

## Package layout

```
a1_pkg/
├── action/MovePose.action
├── src/
│   ├── pose_server_component.cpp   # Action server, tf2 lookup, control loop
│   └── pose_client_component.cpp   # Action client, /target_pose and /cancel_goal subscribers
├── scripts/ui_node.py              # Terminal UI
├── launch/
│   ├── spawn_robot.launch.py       # Gazebo, robot, bridge, RViz
│   ├── architecture.launch.py      # Server and client in one container
│   └── component_server.launch.py  # Server alone
├── urdf/                           # Robot model and Gazebo plugins (DiffDrive, LiDAR)
├── worlds/                         # Gazebo worlds
└── rviz/                           # RViz configurations
```
