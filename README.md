# RGMC 2027 (IEEE ICRA 2027) ROS 2 Robotics Workspace

## Environment
- **OS**: Ubuntu 24.04.5 LTS (`x86_64`)
- **GPU**: NVIDIA GeForce RTX 5080 (16 GB)
- **Python venv**: `.venv` (Python 3.12 with `numpy`, `scipy`, `opencv-python`, `open3d`, `pyyaml`, `pytest`)

## Quick Start

Activate the Python virtual environment:
```bash
source ~/rgmc_2027_ws/.venv/bin/activate
```

Source system ROS 2 Jazzy (if running natively):
```bash
source /opt/ros/jazzy/setup.bash
```

Run tests:
```bash
pytest
```
