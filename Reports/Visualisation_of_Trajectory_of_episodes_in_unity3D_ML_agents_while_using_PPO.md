# 11-11-2025

Mohammed Abdullah

AI Engineer 1

---

### Tasks

Find How to Visualise the integrated Trajectory logging in unity3D mL agents, while using PPO.

---
Generated (*.npz) file per agent per episodes and while visualizing, combined all agents per episodes and displayed in a timeline in html page.
The following report also contains few of the relevant info, which I felt to include for context of my approach.

---

I am using Unity Hide and seek git repo [[1](https://github.com/mohammed1916/unity-hide-and-seek/tree/4b77c60d2cb1ec33b704bee3afa0e43987ce7ac1)] for the following implementation, with commit version of ML agents: [[2](https://github.com/Unity-Technologies/ml-agents/tree/231c00ecb69770b250ba894f69a39dca55071422)] 

### Visualization of Trajectories

Bounds:
Play area covers a square from -10 to +10 units around the center along both X and Z, as defined in ```Assets > Scripts > C GameController.cs > GameController```[[Game Controller](https://github.com/mohammed1916/unity-hide-and-seek/blob/dev/Assets/Scripts/GameController.cs)] 

Thus the range of PosX, PosY, PosZ, will be within:
| Axis  | Range                        | Description                                 |
| ----- | ---------------------------- | ------------------------------------------- |
| **X** | `[cx - 10, cx + 10]`         | Left/right extent                           |
| **Z** | `[cz - 10, cz + 10]`         | Forward/back extent                         |
| **Y** | ~`0 to 2` (from cube height) | Wall visualization height, not arena height |

Each wall cube drawn by Gizmos.DrawCube() will be at:
| Wall  | Center (local offset from `transform.position`) | Size (W,H,D)    |
| ----- | ----------------------------------------------- | --------------- |
| Left  | `(-10, 1, 0)`                                   | `(0.25, 2, 20)` |
| Right | `(+10, 1, 0)`                                   | `(0.25, 2, 20)` |
| Back  | `(0, 1, -10)`                                   | `(20, 2, 0.25)` |
| Front | `(0, 1, +10)`                                   | `(20, 2, 0.25)` |

In ```ml-agents > mlagents > trainers > agent_processor.py > AgentProcessor```[[AgentProcessor](https://github.com/mohammed1916/ml-agents/blob/release_23/ml-agents/mlagents/trainers/agent_processor.py)]  
If the observation can be reshaped into chunks of 8 features per teammate, we log these as team-member feature vectors, such as:
```
[PosX, PosY, PosZ, Rot, VelX, VelY, VelZ, WasCaptured]
```

The following image shows the generated npz tragectories in "episode_{episode_idx}_agent_*tm*.npz" format for per episode trajectory in the sidebar:

---

episode_0_agent_agent_0-0_tm0.npz <br>
episode_0_agent_agent_0-1_tm0.npz <br>
episode_0_agent_agent_0-2_tm0.npz <br>
episode_0_agent_agent_0-3_tm0.npz <br>
episode_0_agent_agent_0-4_tm0.npz <br>
episode_0_agent_agent_0-5_tm0.npz <br>
episode_0.npz <br>
episode_1_agent_agent_0-1_tm0.npz <br>
episode_1_agent_agent_0-4 tm0.npz <br>
episode_l .npz <br>
episode_2_agent_agent_0-2_tm0.npz <br>
episode_2_agent_agent_0-5_tm0.npz <br>
episode_2.npz <br>
episode_3_agent_agent_0-0_tm0.npz <br>
episode_3_agent_agent_0-1_tm0.npz <br>
episode_3_agent_agent_0-2_tm0.npz <br>
episode_3_agent_agent_0-3_tm0.npz <br>
episode_3_agent_agent_0-4_tm0.npz <br>
episode_3_agent_agent_0-5_tm0.npz <br>
episode_3.npz <br>
episode_4_agent_agent_0-1_tm0.npz <br>
episode_4_agent_agent_0-4 tm0.npz <br>
episode_4.npz <br>
episode_5_agent_agent_0-2_tm0.npz <br>
episode_5_agent_agent_0-5_tm0.npz <br>
episode_5.npz <br>

---

<img width="1874" height="1401" alt="image" src="https://github.com/user-attachments/assets/e1810e21-cb8b-4cbe-a17d-f33fe5e4565f" />

---

The trajectories for agents having non zero values are as follows:

![trajectory](https://github.com/user-attachments/assets/fcf55351-4505-4fda-ad35-c81bd58fd701)

Cmd:
```
python vis/plot_multi_agent_episode_npz_plotly.py -d trajectory_logs -e 0 --show
Out:
Saved 3D animation: trajectory_logs\episode_0_plot.html
```


## Aux Terminal Cmds:

For training:

```
mlagents-learn config/ppo_trainer.yaml --run-id=run26
```

For inference run the following:

```
mlagents-learn config/ppo_trainer.yaml --run-id=test_run --inference
```

For Visualisation
```
python vis/load_unity_trajectories_npz.py -i trajectory_logs
```


The outputs are shown over here with html generated files using the command mentioned below: https://github.com/mohammed1916/unity-hide-and-seek/commit/4b77c60d2cb1ec33b704bee3afa0e43987ce7ac1

```
python vis/plot_episode_npz_plotly.py -i trajectory_logs/episode_3.npz -o vis_output1/episode_3.html --show
```

# References
The following are the references used in this report:

[1] https://github.com/mohammed1916/unity-hide-and-seek/tree/4b77c60d2cb1ec33b704bee3afa0e43987ce7ac1 dev branch <br>
[2] [[Game Controller](https://github.com/mohammed1916/unity-hide-and-seek/blob/dev/Assets/Scripts/GameController.cs)] <br>
[3] https://github.com/Unity-Technologies/ml-agents/tree/231c00ecb69770b250ba894f69a39dca55071422 m_dev branch

---

End of Report for 11-11-2025