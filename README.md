# RL-Self-Balancing-Robot

A reinforcement learning-based self-balancing robot simulation built using MuJoCo, Python, and PyTorch. This project explores robot dynamics, environment design, and PPO-based control to train a two-wheeled robot to maintain balance autonomously. Developed for hands-on learning and experimentation in Physical AI and Robotics.

## Project Status
- **01-test-model-in-mujoco** — Completed (PID baseline and MuJoCo motion checks).
- **02-balance-bot-with-ppo** — Completed (PPO training, 2-phase curriculum learning, CSV exports, and ONNX export).
- **03-command-conditioning** — Pending (next stage).

## Media
![TensorBoard Curriculum Metrics](04_media/tb_curriculum_seed42_20261231_final.png)
![Actor ONNX Graph in Netron](04_media/actor_onnx_netron_seed42_20261231.png)

## Folder Structure
- `01-test-model-in-mujoco/` — Initial model verification and PID tests.
- `02-balance-bot-with-ppo/` — Gymnasium wrapper (`balance_bot_env.py`) and PPO training notebooks.
- `03-command-conditioning/` — Planned command-conditioned control experiments.
- `04_media/` — Plots, ONNX graph screenshots, and showcase media.
- `Models/` — MuJoCo XML and URDF robot models (`bala2-fire-simplified.xml`).
- `rl/` — PPO trainer and export utilities.

## Credits
- Code parts adapted from [ShawnHymel/reinforcement-learning-for-robotics](https://github.com/ShawnHymel/reinforcement-learning-for-robotics/)
- Reference YouTube playlist: [Reinforcement Learning for Robotics](https://youtube.com/playlist?list=PLYExBrZNJeQg&si=Su2mChBUGfyhy1ob)
