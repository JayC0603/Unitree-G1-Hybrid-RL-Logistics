# 🤖 Overcoming Multi-Task Distillation Bottlenecks in Humanoid Warehouse Logistics

[![Paper](https://img.shields.io/badge/Paper-PDF-red.svg)](./Overcoming_MultiTask_Bottlenecks.pdf)
[![Code Status](https://img.shields.io/badge/Code-Coming_Soon-yellow.svg)]()
[![Platform](https://img.shields.io/badge/Platform-Isaac_Sim-blue.svg)]()

> **Final Project - Reinforcement Learning Course (Grade: 9.0/10)**  
> **Team Members:** Huynh Thanh Duy, Truong Anh Kiet, Nguyen Dat Phi, Nguyen Le Ngoc Minh, Nguyen Minh Chanh, Hoang Ngoc Tran.

[![Recorded prototype demonstration](media/preview.jpg)](media/demo.mp4)
*Watch the full End-to-End interactive mission: [media/demo.mp4](media/demo.mp4)*

## 📄 Full Research Paper
For an in-depth analysis of the system architecture, mathematical formulations (CQL, Flow Matching, PPO), and comprehensive physical telemetry, please read our full technical report:
👉 **[Download / Read the Full Paper (PDF) here](./Overcoming_MultiTask_Bottlenecks.pdf)**

---

## 📌 Overview

<p align="center">
  <img src="assets/pipeline.png" width="800" alt="End-to-End Mission Pipeline">
</p>

Automating multi-floor warehouse logistics requires a humanoid robot to master both high-precision box manipulation and high-torque loaded stair locomotion. 

During our research, we demonstrated that the standard **Monolithic Multi-Task Distillation** paradigm fails critically on the 43-DoF Unitree G1. Forcing low-frequency manipulation and high-frequency whole-body stabilization into a single network causes severe **skill interference** (0% task success) and massive **actuator torque overshoot** (spiking to -74.33 Nm at the waist pitch joint, exceeding the 50 Nm hardware limit).

To resolve these bottlenecks, we propose a **Decoupled Hybrid Architecture** that relies on independent control experts orchestrated by a deterministic 43-joint dispatcher.

## 🧠 System Architecture

<p align="center">
  <img src="assets/architecture.png" width="800" alt="System Architecture">
</p>

Our solution abandons the monolithic approach in favor of three specialized modules:

### 1. Branch A: Visuomotor Manipulation Expert (Offline RL)
- **Policy:** The pickup controller is distilled into a compact policy that predicts action chunks from RGB observations. The controller executes a short prefix, then replans from the latest observation.
- **Q-Guided Success Proxy:** Guided by a **Q-Critic** (trained via CQL) that acts as a learned, vision-based success proxy. The dispatcher recognizes a successful grasp when $Q_{\phi} > Q_{threshold}$ (e.g., 85) for 1.0s continuously, entirely eliminating the need for unreliable tactile force sensors in simulation.

### 2. Branch B: Perceptive Locomotion Expert (Asymmetric PPO)
- **Stage 1 (PPO Teacher):** An Asymmetric Actor-Critic policy trained with custom reward shaping (**Foothold Penalty** to prevent heel slips and **Torso Orientation Tracking**) to handle 1.0-2.0kg payloads on a 0.08m $\times$ 0.25m stair geometry.
- **Stage 2 (DAgger Student):** Co-distilled via **DAgger** (15 iterations $\times$ 50,000 steps) into a Student network that operates purely on Dual-Depth camera streams (adopted from the RPL framework).

### 3. Central 43-Joint Dispatcher

<p align="center">
  <img src="assets/torque_spike.png" width="500" alt="Torque Spike Comparison">
</p>

- **0.5s Linear Blending Handoff:** Bridges the gap between Branch A and Branch B using target interpolation over a 0.5s window.
- **Hardware Safety:** Enforces strict PD gains ($K_p=60, K_d=5$ for legs) and conditional dynamic grasp-locking to ensure smooth transitions, bounding commanded unclipped torque safely within the $\pm 50$ Nm limit.

## 🚀 Experimental Results

<p align="center">
  <img src="assets/results_chart.png" width="600" alt="Ablation Results Chart">
</p>

Evaluated over 20 randomized seeds with payloads uniformly sampled from $U[1.0, 2.0]$ kg in Isaac Sim:

| System Variant | Pickup | Stair Ascent | Full Mission Success |
| :--- | :---: | :---: | :---: |
| 1. Monolithic Distilled | 35% | 0% | **0%** |
| 2. Direct-Switch | 90% | 0% | **0%** |
| 3. Blind PPO Baseline | 90% | 15% | **10%** |
| 4. PPO w/o Foothold | 90% | 40% | **30%** |
| **5. Ours (Full Hybrid)** | **95%** | **90%** | **85% (17/20)** |
*(See Table 3 in the [Paper](./Overcoming_MultiTask_Bottlenecks.pdf) for detailed ablation analysis)*

**Continuous Timeline Execution:** The hybrid architecture successfully achieved a fully autonomous **71.140-second continuous rollout** (Pick $\rightarrow$ Handoff $\rightarrow$ Climb 5 Stairs $\rightarrow$ Place $\rightarrow$ Retract).

## 🔍 Inputs, rewards, and handoff

### Pickup

The pickup policy receives RGB observations. During training, the critic is supervised with a kinematic reward derived from the box and hand geometry. Ground-truth 3D coordinates are training signals only and are not used by the deployed success detector.

### Success detection

At inference time, the dispatcher evaluates the pickup critic and triggers the handoff when the predicted return crosses a calibrated threshold:

```text
Q_phi(s_t, A_t) > Q_threshold
```

The threshold is held for a short stability window to avoid switching on a transient peak.

### Handoff

The dispatcher blends the last pickup joint target into the stair controller's default posture and learned correction. A clipped interpolation factor moves from the pickup command to the locomotion command over the configured blend interval. This prevents an abrupt joint-target discontinuity at the task boundary.

## Reproducibility

The report contains the environment assumptions, reward definitions, controller equations, ablation protocol, and evaluation counts. Experiments are reported as absolute success rates over 20 trials. Simulator-specific assets and training checkpoints may require separate installation because they are not included in this repository.

## 💻 Code Availability

**Status:** Research artifact and course-project release.

This repository contains the end-to-end demonstration media, technical report, figures, and project documentation. Training code and simulator assets are being organized for reproducibility. 



## 📁 Repository Contents
```text
media/
  demo.mp4                           # Recorded E2E continuous hybrid mission
  preview.jpg                        # Cover image
assets/
  architecture.png                   # System architecture diagram (Figure 3)
  results_chart.png                  # Ablation results chart (Figure 10)
  pipeline.png
  torque_spike.png
Overcoming_MultiTask_Bottlenecks.pdf # FULL RESEARCH PAPER (LaTeX generated)
README.md                            # Project documentation
```