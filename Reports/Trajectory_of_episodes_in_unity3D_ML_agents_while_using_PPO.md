# 10-11-2025

Mohammed Abdullah

AI Engineer 1

---

### Tasks

Find How to calculate integrate Trajectory logging and Visualisation in unity3D mL agents, while using PPO.

---

I am using Unity Hide and seek git repo [[1](https://github.com/mohammed1916/unity-hide-and-seek.git)] for the following implementation

### How to calculate and apply evaluation metrics (practical)


Instantialte ```Academy.Instance.StatsRecorder``` for stats recorder.

This object has ```StatAggregationMethod``` (variable not be confused with its name as function, "Method" communicates that the enum lists the possible aggregation methods/strategies (how to combine values), e.g. Average, MostRecent, Sum, Histogram.) has the following methods: 
1. Average
2. MostRecent
3. Sum
4. Histogram

In the repo, the following parametrers/metrics were logged with "Average" as default:

1. Per-step samples (trajectory):
    - AgentTrajectory.positions — time-ordered list of world positions (SerializableVector3 {x,y,z}) for each tracked agent. Positions are appended when agents call TrajectoryLogger.RecordAgentStep (AgentActions.FixedUpdate calls it each physics step).
    - Sampling controlled by TrajectoryLogger.sampleEveryNSteps and the logger’s internal _sampleCounter (downsampling applied before storing).
2. Episode-level values:
    - EpisodeTrajectory.steps — total FixedUpdate steps counted for the episode.
    - AgentTrajectory.cumulativeReward — set at episode end from agent.HideAndSeekAgent.GetCumulativeReward().
    - EpisodeTrajectory.averageEpisodicReward — average across agents computed at episode end.
    - EpisodeTrajectory.episodeIndex — incremented per episode.
3. StatsRecorder scalars (written when logToStatsRecorder == true):
   - Trajectories/AverageEpisodicReward
   - Trajectories/TeamReward
   - Trajectories/Agent/{safeName}/CumulativeReward

The above mentioned values were logged, but they had a static value. I believe it was a problem with protobuf(serialisation/deserialisation).
---

However I managed to log Observations in editable versoin of ML agents: https://github.com/Unity-Technologies/ml-agents/blob/develop/ml-agents/mlagents/trainers/agent_processor.py for trajectories were stored using the SummaryWriter with an editable install of MLagents, in https://github.com/mohammed1916/ml-agents/tree/m_dev

<img width="2490" height="1531" alt="image" src="https://github.com/user-attachments/assets/50d8571c-0fa7-46d0-a15d-62828e91754a" />


For inference run the following:

```
mlagents-learn config/ppo_trainer.yaml --run-id=test_run --inference
```


Errors unrelated to code which might occur due to resource constraints:

```
Traceback (most recent call last):
  File "C:\Users\BBBS-AI-01\.conda\envs\py10\lib\runpy.py", line 196, in _run_module_as_main
    return _run_code(code, main_globals, None,
  File "C:\Users\BBBS-AI-01\.conda\envs\py10\lib\runpy.py", line 86, in _run_code
    exec(code, run_globals)
  File "C:\Users\BBBS-AI-01\.conda\envs\py10\Scripts\mlagents-learn.exe\__main__.py", line 6, in <module>
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\learn.py", line 264, in main
    run_cli(parse_command_line())
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\learn.py", line 260, in run_cli
    run_training(run_seed, options, num_areas)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\learn.py", line 136, in run_training
    tc.start_learning(env_manager)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents-envs\mlagents_envs\timers.py", line 305, in wrapped
    return func(*args, **kwargs)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\trainer_controller.py", line 172, in start_learning
    self._reset_env(env_manager)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents-envs\mlagents_envs\timers.py", line 305, in wrapped
    return func(*args, **kwargs)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\trainer_controller.py", line 105, in _reset_env
    env_manager.reset(config=new_config)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\env_manager.py", line 68, in reset
    self.first_step_infos = self._reset_env(config)
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\subprocess_env_manager.py", line 446, in _reset_env
    ew.previous_step = EnvironmentStep(ew.recv().payload, ew.worker_id, {}, {})
  File "C:\Users\BBBS-AI-01\d\rl\ml-agents\ml-agents\mlagents\trainers\subprocess_env_manager.py", line 101, in recv
    raise env_exception
mlagents_envs.exception.UnityTimeOutException: The Unity environment took too long to respond. Make sure that :
         The environment does not need user interaction to launch
         The Agents' Behavior Parameters > Behavior Type is set to "Default"
         The environment and the Python interface have compatible versions.
         If you're running on a headless server without graphics support, turn off display by either passing --no-graphics option or build your Unity executable as server build.
```

Rerunning with proper resources executed without any problems

# References

[1] https://github.com/mohammed1916/unity-hide-and-seek.git dev branch
---

End of Report for 10-11-2025