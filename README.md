# Unitree G1 — Hybrid RL Logistics

Humanoid box handling and loaded stair traversal in Isaac Sim.

**Research prototype · Code coming soon**

[![Recorded prototype demonstration](media/preview.jpg)](media/demo.mp4)

[Watch the demonstration](media/demo.mp4)

## Overview

This project explores a humanoid logistics task: pick up a box, carry it across a workspace, climb five stairs, and release it onto a table while maintaining balance.

The current prototype combines manipulation and locomotion controllers with explicit task transitions. It supports task-level keyboard commands and synchronized overview, RGB, and depth visualization.

The research direction is to develop task-specific learned policies and ultimately a single policy covering manipulation and loaded locomotion.

## Current demonstration

The recorded prototype shows:

- Box pickup and qualification before the carrying handoff.
- Loaded movement and five-step stair traversal.
- Controller handoffs, assisted carrying, and table release.
- Hand withdrawal and final standing recovery.
- Recorded operator commands and task phases.

The demonstrated carrying stage uses wrist–box constraints. The video is simulation evidence from a prototype assembled from existing controllers, not evidence of a newly trained unified policy. Operator inputs in the recorded mission were sent by a scripted client through the public keyboard-control protocol.

The final reference segment compares the recorded robot against a scripted kinematic ghost. The ghost is a visualization aid, not a training demonstration or a dynamically validated policy output.

## Research roadmap

- [x] Integrate an end-to-end simulation prototype.
- [x] Implement task-level interactive control and sensor visualization.
- [ ] Train and evaluate a task-specific pickup policy.
- [ ] Train and evaluate a loaded stair-locomotion policy.
- [ ] Evaluate the handoff between those trained policies.
- [ ] Develop and evaluate a single policy for the full task.
- [ ] Release reproducible training and evaluation code.

Roadmap items are planned work; they are not claims of completed training or measured performance.

## Code availability

**Code coming soon.** This repository currently contains presentation material only. Source code, model weights, training configurations, and runtime environments are not included.

Implementation details and third-party attribution will accompany any future technical release. No training-success rate or generalization claim is made by this preview.

## Repository contents

```text
media/
  demo.mp4       Recorded E2E interactive mission, followed by reference visualization
  preview.jpg    Still from the recorded mission
README.md
```

The video uses simulation-time playback; its playback rate does not measure real-time simulator throughput.
