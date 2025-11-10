# 07-11-2025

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

In the repo, the following parametrers/metrics were logged:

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


# References

[1] https://github.com/mohammed1916/unity-hide-and-seek.git dev branch
---

End of Report for 10-11-2025