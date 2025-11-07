# 07-11-2025

Mohammed Abdullah

AI Engineer 1

---

### Tasks

Find How to calculate apply each evaluation metrics in unity3D mL agents , while using PPO .

---
Overview:
A Custom model was created to be trained with PPO configuration and the Evaluation metrics for PPO as mentioned in report were logged in ML agent library with Unity 3d, and visualised in Tensorboard as shown in the following Report. 

---

### How to calculate and apply evaluation metrics (practical)

Below are common evaluation metrics used with PPO and concrete steps to compute and record them when using Unity ML-Agents.

- **Average Episodic Reward**: sum of rewards received during an episode, averaged across episodes. Compute per-agent episode reward in `OnEpisodeBegin`/`OnEpisodeEnd`, then send to the StatsRecorder.
- **Episode Length**: number of environment steps (or simulation steps) in an episode. Increment a counter each step and report at episode end.
- **Win / Success Rate**: boolean success per episode (0/1). Track successes across many episodes and divide by total episodes.
- **Sample Efficiency**: how quickly performance improves vs training steps — plot average reward vs global training step using trainer logs.
- **Policy Stability (KL)**: monitor the KL divergence between policy updates (the trainer prints this metric); use it to detect overly-large updates.
- **Entropy**: captures exploration level; trainer logs entropy — lower entropy usually indicates a converged policy.
- **Value Loss / Value Estimate Error**: monitor value function loss reported by the trainer to diagnose critic learning.

Practical implementation steps

1. Record per-episode values in the Agent (C#): accumulate reward and counters; on episode end, push values to `StatsRecorder` so the Python trainer will capture them.

Example C# snippet (Unity Agent):

```csharp
using Unity.MLAgents;
using Unity.MLAgents.Sensors;

public class PPOAgent : Agent
{
  float episodeReward = 0f;
  int episodeSteps = 0;

  public override void OnActionReceived(float[] vectorAction)
  {
    // apply actions, compute reward
    // AddReward(...) called elsewhere
    episodeSteps++;
  }

  public override void AddReward(float reward)
  {
    base.AddReward(reward);
    episodeReward += reward;
  }

  public override void OnEpisodeBegin()
  {
    episodeReward = 0f;
    episodeSteps = 0;
  }

  public override void Heuristic(float[] actionsOut)
  {
  }

  public override void OnEpisodeEnd()
  {
    var stats = Academy.Instance.StatsRecorder;
    if (stats != null)
    {
      stats.Add("Episode/Reward", episodeReward);
      stats.Add("Episode/Length", episodeSteps);
      // if you have a boolean success condition:
      // stats.Add("Episode/Success", success ? 1.0f : 0.0f);
    }
  }
}
```

I choosed [2] https://github.com/mohammed1916/unity-hide-and-seek.git for implementing PPO. The ```dev``` branch has my contributions.



Notes on `StatsRecorder`:
- `Academy.Instance.StatsRecorder.Add(string key, float value)` records scalars that the Python trainer (mlagents-learn) will aggregate and log to TensorBoard under the `key` namespace.
- Choose consistent metric keys, e.g. `Episode/Reward`, `Episode/Length`, `Episode/Success`.

2. Configure the trainer to surface metrics to TensorBoard

- In your `trainer_config.yaml` (the behaviors config), set `summary_freq` to control how often trainer summaries are written (in environment steps). Example: `summary_freq: 1000`.
- The trainer will aggregate recorded stats across environments and write them to the results folder that `mlagents-learn` creates. Run `tensorboard --logdir results` to inspect.

3. Use aggregated Python logs for sample-efficiency and KL/entropy/value tracking

- The PPO trainer already reports `Policy/Loss`, `ValueLoss`, `Entropy`, `Policy/KL` and other diagnostics. Combine these with custom `Episode/*` metrics to create dashboards (reward vs steps, success rate over sliding window, etc.).

4. Practical tips

- **Sliding-window metrics**: compute moving averages (e.g., 100-episode average) of episodic reward or success rate in Python/TensorBoard for smoother plots.
- **Multiple agents / Team metrics**: if many agents run in parallel, record per-agent metrics with distinct keys or aggregate at environment-level (e.g., `Team/Reward`).
- **Case & path sensitivity**: ensure keys and asset paths match exactly (case sensitive) and that assets exist in the wiki/repo when rendering docs.

Example workflow to run and view metrics:

```powershell
# Start training (from project folder containing trainer_config)
mlagents-learn config/ppo_trainer.yaml --run-id=run6 --train --no-graphics

# In another shell, start tensorboard pointed to results
tensorboard --logdir results
```
Also:
```
python vis/sidechannel_receiver.py --out-dir sc_output --tb-logdir results/sc_summaries
```


Where to put custom evaluation scripts

- If you want richer post-processing (win-rate over episodes, percentile statistics), periodically export the tensorboard scalars or parse the `progress.csv`/event files in the `results/<run-id>` folder and run custom analysis scripts (Python + pandas, matplotlib/plotly).

Automated evaluation and checkpoints

- Use `checkpoint_interval` in the trainer config to save model checkpoints. You can run evaluation episodes (inference-only) against saved checkpoints to produce deterministic evaluation metrics (no exploration noise).
- Consider adding a separate evaluation build that runs deterministic rollouts and writes a small JSON/CSV file with evaluation metrics for CI or automated reporting.



https://github.com/user-attachments/assets/23b1d7ab-a707-4297-bf26-e6bc47aa3a65



---

```powershell
# Start training (from project folder containing trainer_config)
mlagents-learn config/ppo_trainer.yaml --run-id=run2 --train --no-graphicsmlagents-learn config/ppo_trainer.yaml --run-id=run2 --train --no-graphics
C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\torch_utils\torch.py:4: UserWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html. The pkg_resources package is slated for removal as early as 2025-11-30. Refrain from using this package or pin to Setuptools<81.
  import pkg_resources
C:\Users\BBBS-AI-01\.conda\envs\py10\lib\site-packages\torch\__init__.py:1236: UserWarning: torch.set_default_tensor_type() is deprecated as of PyTorch 2.1, please use torch.set_default_dtype() and torch.set_default_device() as alternatives. (Triggered internally at C:\actions-runner\_work\pytorch\pytorch\pytorch\torch\csrc\tensor\python_tensor.cpp:436.)    
  _C._set_default_tensor_type(t)

            ┐  ╖
        ╓╖╬│╡  ││╬╖╖
    ╓╖╬│││││┘  ╬│││││╬╖
 ╖╬│││││╬╜        ╙╬│││││╖╖                               ╗╗╗
 ╬╬╬╬╖││╦╖        ╖╬││╗╣╣╣╬      ╟╣╣╬    ╟╣╣╣             ╜╜╜  ╟╣╣
 ╬╬╬╬╬╬╬╬╖│╬╖╖╓╬╪│╓╣╣╣╣╣╣╣╬      ╟╣╣╬    ╟╣╣╣ ╒╣╣╖╗╣╣╣╗   ╣╣╣ ╣╣╣╣╣╣ ╟╣╣╖   ╣╣╣
 ╬╬╬╬┐  ╙╬╬╬╬│╓╣╣╣╝╜  ╫╣╣╣╬      ╟╣╣╬    ╟╣╣╣ ╟╣╣╣╙ ╙╣╣╣  ╣╣╣ ╙╟╣╣╜╙  ╫╣╣  ╟╣╣
 ╬╬╬╬┐     ╙╬╬╣╣      ╫╣╣╣╬      ╟╣╣╬    ╟╣╣╣ ╟╣╣╬   ╣╣╣  ╣╣╣  ╟╣╣     ╣╣╣┌╣╣╜
 ╬╬╬╜       ╬╬╣╣      ╙╝╣╣╬      ╙╣╣╣╗╖╓╗╣╣╣╜ ╟╣╣╬   ╣╣╣  ╣╣╣  ╟╣╣╦╓    ╣╣╣╣╣
 ╙   ╓╦╖    ╬╬╣╣   ╓╗╗╖            ╙╝╣╣╣╣╝╜   ╘╝╝╜   ╝╝╝  ╝╝╝   ╙╣╣╣    ╟╣╣╣
   ╩╬╬╬╬╬╬╦╦╬╬╣╣╗╣╣╣╣╣╣╣╝                                             ╫╣╣╣╣
      ╙╬╬╬╬╬╬╬╣╣╣╣╣╣╝╜
          ╙╬╬╬╣╣╣╜
             ╙

 Version information:
  ml-agents: 0.30.0,
  ml-agents-envs: 0.30.0,
  Communicator API: 1.5.0,
  PyTorch: 2.6.0+cu124
[WARNING] The --train option has been deprecated. Train mode is now the default. Use --inference to run in inference mode.
C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\torch_utils\torch.py:4: UserWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html. The pkg_resources package is slated for removal as early as 2025-11-30. Refrain from using this package or pin to Setuptools<81.
  import pkg_resources
C:\Users\BBBS-AI-01\.conda\envs\py10\lib\site-packages\torch\__init__.py:1236: UserWarning: torch.set_default_tensor_type() is deprecated as of PyTorch 2.1, please use torch.set_default_dtype() and torch.set_default_device() as alternatives. (Triggered internally at C:\actions-runner\_work\pytorch\pytorch\pytorch\torch\csrc\tensor\python_tensor.cpp:436.)
  _C._set_default_tensor_type(t)
[INFO] Listening on port 5004. Start training by pressing the Play button in the Unity Editor.
[INFO] Connected to Unity environment with package version 2.3.0-exp.2 and communication version 1.5.0
[INFO] Connected new brain: HideAndSeekAgent?team=0
[INFO] Connected new brain: HideAndSeekAgent?team=1
[INFO] Hyperparameters for behavior name HideAndSeekAgent: 
        trainer_type:   ppo
        hyperparameters:
          batch_size:   2048
          buffer_size:  20480
          learning_rate:        0.0003
          beta: 0.005
          epsilon:      0.2
          lambd:        0.95
          num_epoch:    3
          shared_critic:        False
          learning_rate_schedule:       linear
          beta_schedule:        linear
          epsilon_schedule:     linear
        network_settings:
          normalize:    False
          hidden_units: 128
          num_layers:   2
          vis_encode_type:      simple
          memory:       None
          goal_conditioning_type:       hyper
          deterministic:        False
        reward_signals:
          extrinsic:
            gamma:      0.99
            strength:   1.0
            network_settings:
              normalize:        False
              hidden_units:     128
              num_layers:       2
              vis_encode_type:  simple
              memory:   None
              goal_conditioning_type:   hyper
              deterministic:    False
        init_path:      None
        keep_checkpoints:       5
        checkpoint_interval:    500000
        max_steps:      5000000
        time_horizon:   2048
        summary_freq:   10000
        threaded:       True
        self_play:      None
        behavioral_cloning:     None
[WARNING] Your environment contains multiple teams, but PPOTrainer does not support adversarial games. Enable self-play to                     train adversarial games.
[WARNING] An agent recieved a Group Reward, but you are not using a multi-agent trainer. Please use the POCA trainer for best results.
[INFO] HideAndSeekAgent. Step: 10000. Time Elapsed: 39.319 s. Mean Reward: -0.078. Std of Reward: 0.736. Training.
[INFO] HideAndSeekAgent. Step: 20000. Time Elapsed: 56.886 s. Mean Reward: -0.068. Std of Reward: 0.668. Training.
[INFO] HideAndSeekAgent. Step: 30000. Time Elapsed: 67.964 s. Mean Reward: -0.051. Std of Reward: 0.636. Training.
[INFO] HideAndSeekAgent. Step: 40000. Time Elapsed: 75.190 s. Mean Reward: -0.088. Std of Reward: 0.631. Training.
[INFO] HideAndSeekAgent. Step: 50000. Time Elapsed: 83.165 s. Mean Reward: -0.082. Std of Reward: 0.651. Training.
[INFO] HideAndSeekAgent. Step: 60000. Time Elapsed: 90.336 s. Mean Reward: -0.090. Std of Reward: 0.699. Training.
[INFO] HideAndSeekAgent. Step: 70000. Time Elapsed: 100.344 s. Mean Reward: -0.039. Std of Reward: 0.723. Training.
[INFO] HideAndSeekAgent. Step: 80000. Time Elapsed: 107.667 s. Mean Reward: -0.042. Std of Reward: 0.715. Training.
[INFO] HideAndSeekAgent. Step: 90000. Time Elapsed: 115.972 s. Mean Reward: -0.139. Std of Reward: 0.676. Training.
[INFO] HideAndSeekAgent. Step: 100000. Time Elapsed: 123.087 s. Mean Reward: -0.069. Std of Reward: 0.682. Training.
[INFO] HideAndSeekAgent. Step: 110000. Time Elapsed: 133.372 s. Mean Reward: -0.067. Std of Reward: 0.677. Training.
[INFO] HideAndSeekAgent. Step: 120000. Time Elapsed: 143.201 s. Mean Reward: -0.090. Std of Reward: 0.672. Training.
[INFO] HideAndSeekAgent. Step: 130000. Time Elapsed: 153.590 s. Mean Reward: -0.095. Std of Reward: 0.770. Training.
[INFO] HideAndSeekAgent. Step: 140000. Time Elapsed: 158.942 s. Mean Reward: -0.017. Std of Reward: 0.766. Training.
[INFO] HideAndSeekAgent. Step: 150000. Time Elapsed: 166.375 s. Mean Reward: -0.024. Std of Reward: 0.784. Training.
[INFO] HideAndSeekAgent. Step: 160000. Time Elapsed: 176.641 s. Mean Reward: -0.132. Std of Reward: 0.780. Training.
[INFO] HideAndSeekAgent. Step: 170000. Time Elapsed: 183.998 s. Mean Reward: 0.028. Std of Reward: 0.770. Training.
[INFO] HideAndSeekAgent. Step: 180000. Time Elapsed: 192.477 s. Mean Reward: -0.102. Std of Reward: 0.714. Training.
[INFO] HideAndSeekAgent. Step: 190000. Time Elapsed: 199.598 s. Mean Reward: -0.106. Std of Reward: 0.793. Training.
[INFO] HideAndSeekAgent. Step: 200000. Time Elapsed: 209.395 s. Mean Reward: 0.131. Std of Reward: 0.777. Training.
[INFO] HideAndSeekAgent. Step: 210000. Time Elapsed: 216.578 s. Mean Reward: -0.061. Std of Reward: 0.816. Training.
[INFO] HideAndSeekAgent. Step: 220000. Time Elapsed: 226.428 s. Mean Reward: -0.094. Std of Reward: 0.746. Training.
[INFO] HideAndSeekAgent. Step: 230000. Time Elapsed: 232.929 s. Mean Reward: 0.018. Std of Reward: 0.866. Training.
[INFO] HideAndSeekAgent. Step: 240000. Time Elapsed: 242.992 s. Mean Reward: -0.132. Std of Reward: 0.821. Training.
[INFO] HideAndSeekAgent. Step: 250000. Time Elapsed: 250.159 s. Mean Reward: 0.147. Std of Reward: 0.794. Training.
[INFO] HideAndSeekAgent. Step: 260000. Time Elapsed: 259.945 s. Mean Reward: -0.131. Std of Reward: 0.818. Training.
[INFO] HideAndSeekAgent. Step: 270000. Time Elapsed: 265.215 s. Mean Reward: -0.062. Std of Reward: 0.838. Training.
[INFO] HideAndSeekAgent. Step: 280000. Time Elapsed: 272.538 s. Mean Reward: -0.075. Std of Reward: 0.882. Training.
[INFO] HideAndSeekAgent. Step: 290000. Time Elapsed: 282.521 s. Mean Reward: -0.066. Std of Reward: 0.913. Training.
[INFO] HideAndSeekAgent. Step: 300000. Time Elapsed: 299.392 s. Mean Reward: 0.193. Std of Reward: 0.882. Training.
[INFO] HideAndSeekAgent. Step: 310000. Time Elapsed: 358.297 s. Mean Reward: -0.027. Std of Reward: 0.823. Training.
[INFO] HideAndSeekAgent. Step: 320000. Time Elapsed: 421.567 s. Mean Reward: -0.030. Std of Reward: 0.907. Training.
[INFO] HideAndSeekAgent. Step: 330000. Time Elapsed: 510.764 s. Mean Reward: -0.036. Std of Reward: 0.840. Training.
```

# Evaluation Metrics in ML agents + Unity3D

Inspired from [[1]](https://github.com/mohammed1916/ml-agents/blob/2335e6fd5fb29f738548dba6ceea555f092a1412/docs/Training-ML-Agents.md), the following config for PPO i used: 

```
behaviors:
  BehaviorPPO:
    trainer_type: ppo

    hyperparameters:
      # Hyperparameters common to PPO and SAC
      batch_size: 1024
      buffer_size: 10240
      learning_rate: 3.0e-4
      learning_rate_schedule: linear

      # PPO-specific hyperparameters
      # Replaces the "PPO-specific hyperparameters" section above
      beta: 5.0e-3
      beta_schedule: constant
      epsilon: 0.2
      epsilon_schedule: linear
      lambd: 0.95
      num_epoch: 3
      shared_critic: False

    # Configuration of the neural network (common to PPO/SAC)
    network_settings:
      vis_encode_type: simple
      normalize: false
      hidden_units: 128
      num_layers: 2
      # memory
      memory:
        sequence_length: 64
        memory_size: 256

    # Trainer configurations common to all trainers
    max_steps: 5.0e5
    time_horizon: 64
    summary_freq: 10000
    keep_checkpoints: 5
    checkpoint_interval: 50000
    threaded: false
    init_path: null

    # behavior cloning
    behavioral_cloning:
      demo_path: Project/Assets/ML-Agents/Examples/Pyramids/Demos/ExpertPyramid.demo
      strength: 0.5
      steps: 150000
      batch_size: 512
      num_epoch: 3
      samples_per_update: 0

    reward_signals:
      # environment reward (default)
      extrinsic:
        strength: 1.0
        gamma: 0.99

      # curiosity module
      curiosity:
        strength: 0.02
        gamma: 0.99
        encoding_size: 256
        learning_rate: 3.0e-4

      # GAIL
      gail:
        strength: 0.01
        gamma: 0.99
        encoding_size: 128
        demo_path: Project/Assets/ML-Agents/Examples/Pyramids/Demos/ExpertPyramid.demo
        learning_rate: 3.0e-4
        use_actions: false
        use_vail: false

    # self-play
    self_play:
      window: 10
      play_against_latest_model_ratio: 0.5
      save_steps: 50000
      swap_steps: 2000
      team_change: 100000
```


# Output
## Tensorboard


https://github.com/user-attachments/assets/ffb0c315-3eca-497a-9726-7e2a204ba046



# References

[1] https://github.com/mohammed1916/ml-agents/blob/2335e6fd5fb29f738548dba6ceea555f092a1412/docs/Training-ML-Agents.md
[2] https://github.com/mohammed1916/unity-hide-and-seek.git
---

End of Report for 07-11-2025