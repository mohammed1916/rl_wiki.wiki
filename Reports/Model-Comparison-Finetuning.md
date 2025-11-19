# 12-11-2025

Mohammed Abdullah

AI Engineer 1

---

### Tasks

Aim: Improve the model further or benchmark against alternatives

(a) Compare different check points for performance 

(b) Fine tune the model using new training parameter (eg: increase buffer size, adjust learning rate etc. ) 

Deliverable: summarising comparison results and recommend hyper parameter adjustments

---


---

I am using Unity Hide and seek git repo [[1](https://github.com/mohammed1916/unity-hide-and-seek/tree/4b77c60d2cb1ec33b704bee3afa0e43987ce7ac1)] for the following implementation, with commit version of ML agents: [[2](https://github.com/Unity-Technologies/ml-agents/tree/231c00ecb69770b250ba894f69a39dca55071422)] 

### Model Training/Finetuning

#### Steps to Reproduce: 

Installation Reference guide:

```pip install mlflow```

Previously I had been using single PPO trainer for the agents in teams, which effectively is per agent, but since all agents are assigned the same behavior, they all share the same policy. This is also called a global/shared policy—all hiders and seekers (if assigned the same behavior) learn together:

```
behaviors:
  # Define a reusable PPO base config and then map it to the behavior names
  default_ppo: &default_ppo
    trainer_type: ppo
    # max_steps: 5000000
    max_steps: 5000
    time_horizon: 2048
    # summary_freq: 10000
    summary_freq: 1
    keep_checkpoints: 5
    threaded: true
    hyperparameters:
      batch_size: 2048
      buffer_size: 20480
      learning_rate: 0.0003
      beta: 5.0e-3
      epsilon: 0.2
      lambd: 0.95
      num_epoch: 10
    network_settings:
      normalize: false
      hidden_units: 128
      num_layers: 2
    reward_signals:
      extrinsic:
        gamma: 0.99
        strength: 1.0
  HideAndSeekBehavior: *default_ppo
  HideAndSeekAgent: *default_ppo

```

 Thus, to have zero sum scenario, several updated were made which is documented in the word files present in the code page.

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

```
python vis/plot_episode_npz_plotly.py -i trajectory_logs/episode_3.npz -o vis_output1/episode_3.html --show
```

```
python vis/plot_multi_agent_episode_npz_plotly.py -d trajectory_logs -e 0 --show
Out:
Saved 3D animation: trajectory_logs\episode_0_plot.html
```

# References
The following are the references used in this report:

[1] https://github.com/mohammed1916/unity-hide-and-seek/tree/4b77c60d2cb1ec33b704bee3afa0e43987ce7ac1 dev branch <br>
[2] [[Game Controller](https://github.com/mohammed1916/unity-hide-and-seek/blob/dev/Assets/Scripts/GameController.cs)] <br>
[3] https://github.com/Unity-Technologies/ml-agents/tree/231c00ecb69770b250ba894f69a39dca55071422 m_dev branch

---

End of Report for 12-11-2025