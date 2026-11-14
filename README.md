# 🤖 Overcoming Multi-Task Distillation Bottlenecks in Humanoid Warehouse Logistics

[![Paper](https://img.shields.io/badge/Paper-PDF-red.svg)](./Overcoming_MultiTask_Bottlenecks.pdf)
[![Code Status](https://img.shields.io/badge/Code-Coming_Soon-yellow.svg)]()
[![Platform](https://img.shields.io/badge/Platform-Isaac_Sim-blue.svg)]()

> **Final Project - Reinforcement Learning Course (Grade: 9.0/10)**  
> **Team Members:** Huynh Thanh Duy, Truong Anh Kiet, Nguyen Dat Phi, Nguyen Le Ngoc Minh, Nguyen Minh Chanh, Hoang Ngoc Tran[cite: 23].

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

Automating multi-floor warehouse logistics requires a humanoid robot to master both high-precision box manipulation and high-torque loaded stair locomotion[cite: 23]. 

During our research, we demonstrated that the standard **Monolithic Multi-Task Distillation** paradigm fails critically on the 43-DoF Unitree G1[cite: 23]. Forcing low-frequency manipulation and high-frequency whole-body stabilization into a single network causes severe **skill interference** (0% task success) and massive **actuator torque overshoot** (spiking to -74.33 Nm at the waist pitch joint, exceeding the 50 Nm hardware limit)[cite: 23, 24].

To resolve these bottlenecks, we propose a **Decoupled Hybrid Architecture** that relies on independent control experts orchestrated by a deterministic 43-joint dispatcher[cite: 23, 24].

## 🧠 System Architecture

<p align="center">
  <img src="assets/architecture.png" width="800" alt="System Architecture">
</p>

Our solution abandons the monolithic approach in favor of three specialized modules:

### 1. Branch A: Visuomotor Manipulation Expert (Offline RL)
- **Policy:** A **32-layer DiT (Flow Matching)** policy that predicts 64-step action chunks from head-mounted RGB images[cite: 25, 26]. The controller replans after executing the first 32 steps[cite: 25, 26].
- **Q-Guided Success Proxy:** Guided by a **Q-Critic** (trained via CQL) that acts as a learned, vision-based success proxy[cite: 26, 27]. The dispatcher recognizes a successful grasp when $Q_{\phi} > Q_{threshold}$ (e.g., 85) for 1.0s continuously, entirely eliminating the need for unreliable tactile force sensors in simulation[cite: 27].

### 2. Branch B: Perceptive Locomotion Expert (Asymmetric PPO)
- **Stage 1 (PPO Teacher):** An Asymmetric Actor-Critic policy trained with custom reward shaping (**Foothold Penalty** to prevent heel slips and **Torso Orientation Tracking**)[cite: 28] to handle 1.0-2.0kg payloads on a 0.08m $\times$ 0.25m stair geometry[cite: 28].
- **Stage 2 (DAgger Student):** Co-distilled via **DAgger** (15 iterations $\times$ 50,000 steps)[cite: 28, 29] into a Student network that operates purely on Dual-Depth camera streams (adopted from the RPL framework)[cite: 23, 24].

### 3. Central 43-Joint Dispatcher

<p align="center">
  <img src="assets/torque_spike.png" width="500" alt="Torque Spike Comparison">
</p>

- **0.5s Linear Blending Handoff:** Bridges the gap between Branch A and Branch B using target interpolation over a 0.5s window[cite: 29].
- **Hardware Safety:** Enforces strict PD gains ($K_p=60, K_d=5$ for legs)[cite: 29] and conditional dynamic grasp-locking to ensure smooth transitions, bounding commanded unclipped torque safely within the $\pm 50$ Nm limit[cite: 29].

## 🚀 Experimental Results

<p align="center">
  <img src="assets/results_chart.png" width="600" alt="Ablation Results Chart">
</p>

Evaluated over 20 randomized seeds with payloads uniformly sampled from $U[1.0, 2.0]$ kg in Isaac Sim[cite: 30]:

| System Variant | Pickup | Stair Ascent | Full Mission Success |
| :--- | :---: | :---: | :---: |
| 1. Monolithic Distilled | 35% | 0% | **0%** |
| 2. Direct-Switch | 90% | 0% | **0%** |
| 3. Blind PPO Baseline | 90% | 15% | **10%** |
| 4. PPO w/o Foothold | 90% | 40% | **30%** |
| **5. Ours (Full Hybrid)** | **95%** | **90%** | **85% (17/20)** |
*(See Table 3 in the [Paper](./Overcoming_MultiTask_Bottlenecks.pdf) for detailed ablation analysis)*[cite: 31]

**Continuous Timeline Execution:** The hybrid architecture successfully achieved a fully autonomous **71.140-second continuous rollout** (Pick $\rightarrow$ Handoff $\rightarrow$ Climb 5 Stairs $\rightarrow$ Place $\rightarrow$ Retract)[cite: 23, 31].

## 💻 Code Availability (Coming Soon ⏳)

**Status:** Code cleanup in progress.

This repository currently contains the End-to-End demonstration media and our full technical report. We are actively preparing our Isaac Sim environments, Flow Matching/PPO training pipelines, and the Central Dispatcher codebase for public release. 

Stay tuned for the code drop!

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
README.md                            # Project documentation                          # Project documentation
```