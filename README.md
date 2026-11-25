# S.C.O.U.T. - Reinforcement-Learning Drone Search for Disaster Zones

**Team project, 43008 Reinforcement Learning (UTS).**

A drone searches a disaster area for survivors on a limited battery. It follows a lawnmower sweep, and a reinforcement-learning agent (PPO, SAC or TD3 from Stable-Baselines3) steers off the sweep toward survivors, decides when to investigate, ignores decoys and avoids flood hazards. Sensor readings in the simulator are sampled from distributions built from four real UAV datasets (PDD, WiSARD, HIT-UAV, FloodNet).

> **Project files are hosted on Google Drive for now** because the trained models, logs and datasets are large. Full code and results will be added to this repository.

## Project files

| What | Link |
|---|---|
| Whole project folder | [Google Drive](https://drive.google.com/drive/folders/1LdGaXdnyu9IbT8Ih_1mI8k6-PC-41_uK) |
| Simulator + GUI notebook (run in Colab) | [Open in Colab](https://colab.research.google.com/drive/1NpoFv2ERI9Iuqxu_oaaiaym-yzKxRn-p) |
| Environment code (`scout_env.py`) | [View](https://drive.google.com/file/d/15C4KVEh2f53k3Uq-q_vxpkfobR5q6bQe/view) |
| Mission Control web app | [Folder](https://drive.google.com/drive/folders/15_cXU88_GULlllG77LGTMt9zWMTqHmti) |
| Evaluation results | [Folder](https://drive.google.com/drive/folders/1oG30Vez5rk0FL_ohAgOPDJRFvBz0WLqA) |

The Drive folder also holds the training notebook (PPO / SAC / TD3), the results-analysis notebook, baselines, unit tests and the trained models.

## Results

30 held-out scenarios, averaged over 3 training seeds:

| Policy | Survivors found | Missions where all 5 were found |
|---|---|---|
| SAC | 96% | 83% |
| PPO | 94% | 73% |
| TD3 | 87% | 50% |
| Simple threshold rule (no learning) | 70% | 17% |
| Hand-written expert rule | 95% | 73% |

## About the environment

Each scenario has 5 survivors, 4 decoys and 5 flood hazards, in day or night conditions. Decoys (for example vehicles) look like people on the thermal camera but not to the visual detector. The agent sees 18 observation values and outputs 3 actions: two steering corrections added to the sweep direction, and how much to investigate. Sweep rows are spaced wider than the confirm radius, so the agent must leave the sweep to confirm some survivors.

Version 2 added decoys and the thermal bearing: in version 1 a one-line threshold rule matched the trained agents, so the environment was changed until learning actually mattered.

## Run it

Open the simulator notebook in Colab and choose Runtime, then Run all. It checks the environment, runs 22 unit tests, plays a live mission and opens Mission Control. Nothing is trained, so it takes a few minutes.

## Contributions
All team members contributed equally across the environment design, training, evaluation and the Mission Control interface.

## Tech
Python, Stable-Baselines3 (PPO, SAC, TD3), Gymnasium-style custom environment, NumPy, Colab.
