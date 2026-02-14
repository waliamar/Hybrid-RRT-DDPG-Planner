# Hybrid Motion Planning with RRT* and DDPG

A robotic navigation project that combines **global path planning (RRT\*)** with **local reinforcement learning (DDPG)** to enable a TurtleBot to navigate complex environments with static obstacles.

![Project Status](https://img.shields.io/badge/status-complete-green.svg)
![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![PyBullet](https://img.shields.io/badge/simulation-pybullet-orange.svg)

## 📌 Overview

This project implements a hybrid motion planning system for autonomous mobile robots. It leverages the strengths of two distinct approaches:

- **RRT\* (Rapidly-exploring Random Tree Star):** Generates an optimal global path from start to goal.
- **DDPG (Deep Deterministic Policy Gradient):** A continuous control Reinforcement Learning algorithm that acts as a local planner to follow the global path while avoiding unforeseen obstacles.

The simulation is built in **PyBullet**, featuring a TurtleBot robot navigating a custom environment with walls and blocks.

## 🚀 Features

- **Hybrid Architecture:** Seamless integration of global path planning and local reactive control.
- **Continuous Control:** Uses Actor-Critic networks to output continuous wheel velocity commands.
- **Obstacle Avoidance:** Trained to detect and navigate around static obstacles using LiDAR-like ray casting.
- **Simulation Environment:** Custom PyBullet setup with a TurtleBot and various obstacle configurations.

## 🛠️ Installation

1. **Clone the repository:**

    ```bash
    git clone https://github.com/YOUR_USERNAME/RRT_RL.git
    cd RRT_RL
    ```

2. **Install dependencies:**
    It is recommended to use a virtual environment.

    ```bash
    pip install numpy torch pybullet
    ```

## 💻 Usage

To run the simulation and start the training/evaluation loop:

```bash
python Setup.py
```

### Key Files

- `Setup.py`: Main entry point. Sets up the PyBullet environment, loads the robot and obstacles, and runs the training/simulation loop.
- `Model.py`: Defines the DDPG architecture, including:
  - `ActorNetwork`: Maps states to actions (wheel velocities).
  - `CriticNetwork`: Evaluates state-action pairs.
  - `ReplayBuffer`: Stores experiences for training.
  - `Reward`: Custom reward function for the RL agent.

## 🧠 Methodology

### Reinforcement Learning (DDPG)

The local planner is trained using DDPG, an off-policy algorithm for continuous action spaces.

- **State Space (5-dim):** `[x, y, yaw, distance_to_obstacle, distance_to_goal]`
- **Action Space (2-dim):** `[left_wheel_velocity, right_wheel_velocity]`
- **Reward Function:** Penalizes collisions and distance to goal; rewards reaching waypoints.

### Simulation

The project uses PyBullet for physics simulation. Ray casting simulates a 360-degree LiDAR sensor to detect obstacles, which feeds into the RL agent's state.

## 📊 Results

The agent successfully learns to navigate between waypoints while avoiding obstacles. Training metrics such as Actor/Critic loss and cumulative reward per episode demonstrate convergence over time.

*(See `FinalReport.pdf` for detailed graphs and performance analysis.)*

## 👥 Authors

- **Project Team** Yusuf Jarada, Amar Wali, Adeesh Desai

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
