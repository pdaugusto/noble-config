# Noble Config

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314C?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)

A Pygame dashboard that applies simulation performance settings **directly to the ROS 2 robot source files** — URDF, launch files and Nav2 params — with automatic backup and one-click restore. Plus a built-in process manager for the whole simulation stack.

> Built for **NARA**, the first autonomous wheelchair developed in Brazil ([GIPAR/IFBA](https://github.com/GIPAR)). Extracted from [GIPAR/noblenara](https://github.com/GIPAR/noblenara).

## What it does

When you click a card, the dashboard **edits the real package files on disk** (no virtual copies):

| File edited | What it changes |
|---|---|
| `urdf/narawheelchair.gazebo` | LiDAR samples / rate / range · ZED 2i resolution · user camera rate · sensor quality level (removes sensors on LEVE) · DiffDrive / JointState plugin rates (10/20/30 Hz) |
| `launch/worldmuseum.launch.py` + `worldmuseum_finder.launch.py` | default world (`museum_light` / `museum_default` / `museum_finder`) |
| `config/nav2_params.yaml` | AMCL particles · MPPI `batch_size` |

### Safety model

- Before the first edit it saves the pristine originals to `.backup_configurador/`
- Every apply starts **from the pristine backup** — idempotent, edits never accumulate on top of edits
- **RESTAURAR PADRÃO** button restores the originals in one click

### Process manager

- Start/stop the Gazebo world alone (`SIM` button)
- Spawn **multiple wheelchairs** — each with its own codename, topic prefix (`/noblenara/<prefixo>/...`), spawn offset, map and SLAM/Nav2 flags
- Start/stop Nav2 and RViz per robot; list and validate maps; log cleanup on exit

> **Requires `colcon build --symlink-install`** — with symlinks, the file the dashboard edits is the file the simulator loads, so changes apply immediately with no rebuild.

## Install

Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic, Python 3, pygame and psutil:

```bash
sudo apt install ros-jazzy-desktop python3-pygame python3-psutil
# or: pip install pygame psutil
```

## Run

```bash
python3 noble_config.py
# or from the smartwheelchair package:
ros2 launch smartwheelchair noble_config.launch.py
```

## Related

- [GIPAR/noblenara](https://github.com/GIPAR/noblenara) — NARA, Brazil's first autonomous wheelchair (origin of this tool)
- [pdaugusto/ros2-smooth-teleop](https://github.com/pdaugusto/ros2-smooth-teleop) — GUI teleoperator with acceleration ramp, from the same project

## License

[GPL-3.0](LICENSE) — same license as the upstream GIPAR/noblenara project.
