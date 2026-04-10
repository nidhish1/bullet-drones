# bullet drones

Reinforcement learning for quadcopter control using [gym-pybullet-drones](https://utiasdsl.github.io/gym-pybullet-drones/) and Stable-Baselines3. Works on **macOS** (Apple Silicon and Intel).

![Simulation UI](assets/sim-ui.png)

## Setup

```bash
chmod +x setup.sh run.sh
./setup.sh
```

This clones the gym-pybullet-drones library, creates a venv, and installs dependencies (PyBullet, Gymnasium, Stable-Baselines3).

## Train

Single-drone hover (PPO):

```bash
./run.sh
```

Multi-agent (2 drones):

```bash
./run.sh --multiagent true
```

## Visualize

After training, play the learned policy:

```bash
./play.sh
```

## Tasks

- **Hover**: Single drone learns to hover at z=1.0
- **Multi-agent**: Two drones hover at different altitudes (z=1.2 and z=0.7)

## RL Configuration

All RL components live in `rl_config.py` so you can swap them without touching the scripts:

| Component | Config key | Change to... |
|-----------|------------|--------------|
| Algorithm | `ALGORITHM_CLASS` | `"PPO"`, `"SAC"`, `"TD3"`, etc. |
| Policy | `POLICY` | `"MlpPolicy"`, `"CnnPolicy"` |
| Environment | `ENV_ID` | `"hover"`, `"multi_hover"` |
| Observation | `OBS_TYPE` | `ObservationType.KIN`, `ObservationType.RGB` |
| Action | `ACT_TYPE` | `ActionType.ONE_D_RPM`, `ActionType.RPM`, etc. |
| Hyperparams | `ALGORITHM_KWARGS` | learning_rate, n_steps, gamma... |
