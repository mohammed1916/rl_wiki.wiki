# 07-11-2025

Mohammed Abdullah

AI Engineer 1

---

### Tasks

Find How to calculate apply each evaluation metrics in unity3D mL agents , while using PPO .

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
mlagents-learn trainer_config.yaml --run-id=ppo_test --env=Build/YourEnv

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


# Evaluation Metrics in ML agents + Unity3D

As mentioned in [[1]](https://github.com/mohammed1916/ml-agents/blob/2335e6fd5fb29f738548dba6ceea555f092a1412/docs/Training-ML-Agents.md), to have a configuration for Ml agents we must have the following definitions: 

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

# References

[1] https://github.com/mohammed1916/ml-agents/blob/2335e6fd5fb29f738548dba6ceea555f092a1412/docs/Training-ML-Agents.md
---

End of Report for 07-11-2025