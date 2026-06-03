# Fast-VLM-HMI-Integration-Package
Overview

This package provides a complete Vision-Language Model (VLM) based Human-Machine Interface (HMI) framework for ROS 2 robotic platforms. The system integrates YOLO object detection, LiDAR-based spatial grounding, semantic reasoning via Ollama/LLaVA, and an FSM-based target search workflow.
Fast VLM HMI Integration Package

## Required Packages

Copy the following packages into the robot's ROS 2 workspace (src/):

fast_vlm_gui_hmi
GUI interface
FSM controller
Target search workflow
Action server/client integration
fast_vlm_hmi_interfaces
Custom ROS 2 Actions
Custom ROS 2 Services
Shared message definitions
fast_vlm_reasoning
Ollama integration
VLM reasoning pipeline
Scene understanding module
sensor_test
YOLO detection
LiDAR fusion
Spatial grounding module
Prerequisites

---

## Ensure the robot has:

ROS 2 Jazzy
Ollama installed
LLaVA model available
YOLO model (yolov8s-worldv2.pt) configured correctly
Topic Configuration
YOLO-LiDAR Fusion Node

---

## Update the topic configuration in:
```bash
sensor_test/config/yolo_lidar_fusion_sim.yaml
```

Example:

image_topic: "/sensor/image/camera_front/rgb/compressed"
cloud_topic: "/sensor/pointcloud/lidar_top"

Replace with the actual robot topics as required.

GUI Camera Topic Remapping

The GUI subscribes to:

/sensor/image/camera_front/rgb/compressed

To use a different camera topic without modifying source code:

ros2 run fast_vlm_gui_hmi gui_sim_node \
--ros-args \
--remap /sensor/image/camera_front/rgb/compressed:=/your_robot_camera_topic/compressed
Build Instructions
colcon build --packages-select \
fast_vlm_hmi_interfaces \
fast_vlm_gui_hmi \
fast_vlm_reasoning \
sensor_test
Notes

## The framework follows a decoupled architecture:

YOLO + LiDAR handle spatial perception.
VLM handles semantic understanding.
FSM manages search state transitions.
GUI provides real-time visualization and operator interaction.

This separation allows high-frequency perception to operate independently from slower VLM reasoning processes.
