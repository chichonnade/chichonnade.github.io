---
title: "Vision-Based Hand Shadowing for Robotic Manipulation via Inverse Kinematics"
date: 2026-03-03
lastmod: 2026-12-11
draft: false
cover:
  image: assets/robot_shadowing_human_inrealtime.png
  alt: "Hand Shadowing Robot Teleoperation"
---
{{< mathjax >}}

{{< image_center src="assets/hand_shadowing_demo.webp" alt="Human demo next to robot replay: a hand picks items off store shelves and the robot gripper repeats the same motion" width="720" >}}

We turn first-person video of a human hand into trajectories for a low-cost robot arm, with no training data and no GPU. A single RGB-D camera on 3D-printed glasses records the operator. The pipeline detects 21 hand landmarks with MediaPipe Hands, lifts them to 3D with the depth image, moves them into the robot frame, and solves a damped-least-squares inverse kinematics (IK) problem to get joint commands for the SO-ARM101 arm (5 arm joints + 1 gripper). The trajectory is previewed in simulation, then replayed on the real robot.

On a structured pick-and-place benchmark the pipeline succeeds **86.7% ± 4.2%** of the time over three independent runs (150 episodes). In a grocery store and a pharmacy, success drops to **9.3%** because surrounding objects hide the hand. This page looks at how well IK retargeting works and what limits it.

#### Paper: [arXiv:2603.11383](https://arxiv.org/abs/2603.11383) &nbsp;|&nbsp; Demo: [YouTube](https://youtu.be/mKtVg_gYwf8) &nbsp;|&nbsp; Code: [GitHub](https://github.com/chichonnade/Vision-Based-Hand-Shadowing) &nbsp;|&nbsp; Models & Data: [HuggingFace](https://huggingface.co/Chichonnade)

*Status: accepted for publication in IEEE Access (May 2026). The paper has the full evaluation, including a comparison with learned policies, an error analysis of the IK solver and a smoothing ablation.*

## Introduction

Teaching a robot to manipulate objects usually starts with a human demonstration. The common way to record one is teleoperation, which needs expensive hardware such as exoskeletons, leader-follower arm pairs, or VR headsets ([Cheng et al., 2025](https://arxiv.org/abs/2310.11604); [Ding et al., 2024](https://arxiv.org/abs/2407.03162)).

Recent marker-free approaches such as AnyTeleop and Dex-Cap show that vision-based hand tracking can replace specialised hardware, but they typically need GPU pose estimators, several cameras, or dexterous multi-finger hands. We wanted the simplest complete version: one egocentric RGB-D camera, CPU-only hand detection, analytical IK, and a low-cost arm.

The pipeline is built for **offline** trajectory generation, not real-time control. It converts a first-person recording into a robot trajectory that can be replayed on hardware and reused as training data.

The rest of the page covers three things:

1. How the pipeline goes from egocentric RGB-D video to joint commands, on CPU and with no training data.
2. How well the retargeted trajectories work, on a bench task and in two shops.
3. What limits it: hand detection, occlusion, a 5-joint arm and offline processing.

## Related Work

### Hand Pose Estimation

[MediaPipe Hands](https://arxiv.org/abs/2006.10214) (Zhang et al., 2020) runs on-device at 30 Hz and predicts 21 hand keypoints without a GPU, which is why we use it. [WiLoR](https://arxiv.org/abs/2409.12259) (Potamias et al., 2024) is more accurate and copes better with partial occlusion, but needs a GPU. Both output 21 keypoints compatible with the [MANO hand model](https://doi.org/10.1145/3130800.3130883), so we test WiLoR as a way to reduce occlusion failures.

### Teleoperation and Marker-Free Retargeting

[Open-TeleVision](https://arxiv.org/abs/2310.11604) (Cheng et al., 2025) provides stereoscopic VR teleoperation for humanoid robots. [Bunny-VisionPro](https://arxiv.org/abs/2407.03162) (Ding et al., 2024) uses Apple Vision Pro for bimanual dexterous control with haptic feedback. AnyTeleop retargets hand poses to many robot end-effectors with GPU-accelerated optimisation, and Dex-Cap records dexterous demonstrations with a motion-capture glove. These systems target dexterous hands or need specialised hardware. Ours uses an RGB-D camera and 3D-printed parts.

## Pipeline Overview

| **#** | **Stage** | **Input** | **Output** |
|---|---|---|---|
| 1 | Camera input | --- | RGB-D frame |
| 2 | Hand detection | RGB frame | 21 landmarks in image space |
| 3 | Depth deprojection | Landmarks + depth | Landmarks in camera space |
| 4 | Coordinate transform | Camera space | Robot space |
| 5 | IK + gripper | Robot-space target | Joint commands |
| 6 | Simulation, then robot | Joint commands | --- |

### Hardware

The sensor is an Intel RealSense D400-series stereo depth camera mounted on 3D-printed glasses made of three PLA/ABS parts (frame, two temple branches, camera mount bracket). It streams synchronised RGB and depth at 640×480 and 30 FPS over USB-C. The robot is a single [SO-ARM101](https://github.com/TheRobotStudio/SO-ARM100) follower arm with 6 revolute joints (5 arm + 1 gripper) driven by STS3215 Feetech bus servos.

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/hardware_description.png" alt="Annotated hardware: RealSense camera on an angled mount, camera stand, 6-DOF arm, and 12V battery" style="width: 48%;" />
  <img src="assets/robot.JPG" alt="Lab bench setup with SO-ARM101 robot and RealSense camera" style="width: 49%;" />
</div>

*Hardware setup. Left: the RealSense camera on its angled mount and stand, the arm, and the 12 V battery used for the in-the-wild tests. Right: the lab bench. The camera on the stand points in the same direction as the glasses-mounted camera, tilted 50° below horizontal and 0.48 m above the robot base.*

## Methods

### Hand Pose Estimation

MediaPipe Hands predicts 21 keypoints per hand on CPU: a BlazePalm detector finds the hand, then a landmark network regresses the 2D keypoints \(\{(u_i, v_i)\}_{i=0}^{20}\) for the wrist and finger joints. To reduce jitter we smooth the raw landmark array \(\mathbf{P}_t^{\text{raw}}\) with an exponential moving average (EMA):

$$ \mathbf{P}_t = \alpha \, \mathbf{P}_t^{\text{raw}} + (1 - \alpha) \, \mathbf{P}_{t-1}, \quad \alpha = 0.8 $$

### Depth-Based 3D Reconstruction

Two landmarks define the gripper: \(\mathbf{P}_1\), the thumb MCP joint, and \(\mathbf{P}_2\), the index finger MCP joint. Each 2D landmark is deprojected to a 3D point in camera space using the depth image \(D\) (in metres) and the camera intrinsics, read from the stream at start-up (focal lengths \((f_x, f_y)\) and principal point \((c_x, c_y)\)):

$$ \mathbf{P}_{\text{cam}} = D[u_i, v_i] \begin{bmatrix} (u_i - c_x) / f_x \\ (v_i - c_y) / f_y \\ 1 \end{bmatrix} $$

Depth values outside 0.1-5.0 m are marked invalid. If exactly one of \(\mathbf{P}_1\) and \(\mathbf{P}_2\) has invalid depth, it borrows the depth of the other, since the two joints are next to each other. A hand pose is rejected if fewer than half of its 21 landmarks have valid depth.

### Camera-to-Robot Coordinate Transform

Landmarks move from camera coordinates to the robot base frame by a rigid transform:

$$ \mathbf{p}_{\text{rob}} = \mathbf{R} \, \mathbf{p}_{\text{cam}} + \mathbf{t} $$

The rotation accounts for the camera tilt \(\theta = 50°\):

$$ \mathbf{R}_{\text{cam}} = \begin{bmatrix} -1 & 0 & 0 \\ 0 & \sin\theta & -\cos\theta \\ 0 & -\cos\theta & -\sin\theta \end{bmatrix} $$

with translation \(\mathbf{t}_{\text{cam}} = (0.04, -0.049, 0.48)^\top\) metres. These values come from the SolidWorks CAD assembly that models the robot and the camera mount at their physical positions. The negated x-axis mirrors the image, because the camera sees the hand from the operator's side while the robot faces the operator.

### Target Pose Computation

The end-effector target position is the midpoint of the two gripper landmarks:

$$ \mathbf{p}_{\text{target}} = \frac{1}{2} \bigl(\mathbf{P}_1 + \mathbf{P}_2\bigr) $$

The target orientation is built from three axes derived from the hand. The first is the gripper width direction:

$$ \mathbf{e}_1 = \frac{\mathbf{P}_2 - \mathbf{P}_1}{\|\mathbf{P}_2 - \mathbf{P}_1\|} $$

The pointing direction \(\mathbf{d}\) is the normalised average of the unit vectors \(\mathbf{u}_{\text{thumb}}\) and \(\mathbf{u}_{\text{index}}\) that point from each MCP joint to its fingertip. We average unit vectors so that both fingers count equally even when depth noise makes one look longer:

$$ \mathbf{d} = \frac{\mathbf{u}_{\text{thumb}} + \mathbf{u}_{\text{index}}}{\|\mathbf{u}_{\text{thumb}} + \mathbf{u}_{\text{index}}\|}, \quad \mathbf{e}_3 = \frac{\mathbf{e}_1 \times \mathbf{d}}{\|\mathbf{e}_1 \times \mathbf{d}\|}, \quad \mathbf{e}_2 = \mathbf{e}_3 \times \mathbf{e}_1 $$

The rotation matrix \([\mathbf{e}_1 \;\; \mathbf{e}_2 \;\; \mathbf{e}_3]\) is converted to a quaternion for the IK solver. When the fingertips are not available, a fallback orientation uses \(\mathbf{P}_1\), \(\mathbf{P}_2\) and the wrist instead.

### Inverse Kinematics

Given the target position and orientation, we solve for the 5 arm joint angles \(\mathbf{q} = (q_1, \ldots, q_5)\) with a damped-least-squares problem, using [PyBullet](http://pybullet.org)'s IK engine:

$$ \mathbf{q}^* = \arg\min_{\mathbf{q}} \bigl\| \text{FK}(\mathbf{q}) - (\mathbf{p}_{\text{target}}, \mathbf{q}_{\text{target}}) \bigr\|^2 + \lambda \|\mathbf{q} - \mathbf{q}_{\text{rest}}\|^2 $$

where \(\text{FK}\) is the forward kinematics, \(\mathbf{q}_{\text{rest}}\) is the current joint state, and \(\lambda\) is the per-joint damping from the URDF. The solver runs up to 100 iterations with a residual threshold of \(10^{-4}\).

With only 5 joints for positioning, the arm cannot satisfy a full 6-DOF pose. The solver finds a compromise that favours position over orientation. A second EMA filter smooths the joint angles:

$$ \hat{\mathbf{q}}_t = \alpha_{\text{IK}} \, \mathbf{q}^*_t + (1 - \alpha_{\text{IK}}) \, \hat{\mathbf{q}}_{t-1}, \quad \alpha_{\text{IK}} = 0.5 $$

A safety check rejects any target with \(z < 0.05\) m to avoid hitting the table.

### Gripper Control

The gripper angle is the angle between the vectors from the gripper centre to the thumb tip and to the index fingertip:

$$ \phi_{\text{target}} = \arccos\!\left( \frac{(\mathbf{p}_{\text{thumb}} - \mathbf{p}_{\text{target}}) \cdot (\mathbf{p}_{\text{index}} - \mathbf{p}_{\text{target}})} {\|\mathbf{p}_{\text{thumb}} - \mathbf{p}_{\text{target}}\| \; \|\mathbf{p}_{\text{index}} - \mathbf{p}_{\text{target}}\|} \right) $$

clamped to \([0, \pi/2]\) and then to the gripper joint limits \([0.087, 1.658]\) rad, after an offset of \(-0.175\) rad for a tighter grip.

A fallback hierarchy keeps the gripper under control when landmarks are missing:

1. Thumb tip and index fingertip (primary).
2. The corresponding knuckle landmarks.
3. The last valid gripper angle.
4. A mid-open default.

### Simulation Preview

Every trajectory is previewed in PyBullet before it runs on the robot. The simulation loads the SO-ARM101 URDF and runs at 240 Hz. Its position-control parameters were tuned by hand to match the speed and response of the physical arm.

{{< image_center src="assets/simulation.JPG" alt="PyBullet simulation preview with RGB, depth, and robot panels" width="600" >}}

*PyBullet preview. Top-left: RGB frame from the egocentric camera. Top-right: depth map. Bottom: the robot arm tracking the hand-derived IK targets (green/red spheres).*

The preview lets the operator check that the joint trajectory reproduces the hand motion before anything moves. It also exports the actions as `.npy` files that can train imitation-learning policies.

### Physical Deployment

Validated actions run on the SO-ARM101 through [LeRobot](https://github.com/huggingface/lerobot), after each joint angle is rescaled from its joint limits to LeRobot's motor units.

Three gripper modes are supported: *Normal* (raw angle), *Binary* (threshold at 60°, fully open or closed), and *Offset* (adds a configurable offset for tighter grasps).

{{< image_center src="assets/robot_shadowing_human_inrealtime.png" alt="Hand shadowing: operator grasps object while robot mirrors the pose" width="700" >}}

*Hand shadowing. Left: the operator wearing the RealSense glasses performs a grasp. Right: the SO-ARM101 mirrors the hand pose through the IK pipeline.*

## Benchmark Task

The benchmark task is: *"Grab the purple cube and drop it in the box."* The cube is a 5×5×5 cm foam block placed on a 3×3 tile grid (tiles #1-#9), with a 25×25 cm cardboard box to the left of the grid. We chose it because it is the simplest task that exercises the whole pipeline, from hand tracking to physical grasping, while staying within what a 5-joint arm with a two-finger gripper and about 300 mm of reach can do. A harder task would mix pipeline failures with hardware limits.

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/robotmountedcamera_pov.jpg" alt="Camera point of view of the tile grid with the purple cube" style="width: 48%;" />
  <img src="assets/robot_grabbing_cube.JPG" alt="SO-ARM101 grasping the purple cube" style="width: 48%;" />
</div>

*Pick-and-place benchmark. Left: the camera's view of the tile grid, with the cube on tile #5. Right: the SO-ARM101 grasping the cube. The grid is marked with orange tape and the box sits to the left.*

The operator wears the glasses and performs the task naturally. The pipeline records RGB-D at 30 FPS to a `.bag` file, processes it offline into joint-angle actions, previews the trajectory in PyBullet, and then runs it on the robot.

The benchmark uses tiles #1-#5 with 10 grasps per tile, so 50 episodes per run. We left out tiles #6-#9 after pilot trials. They are closer to the robot base, so the operator has to reach down and behind, and the thumb and index finger end up partly hidden from the camera by the hand itself.

## Results and Discussion

### On the Bench

Over three independent runs of 50 episodes, the pipeline succeeds **86.7% ± 4.2%** of the time (130/150) with zero training. Every failure has the same cause: at certain hand orientations the thumb and index landmarks are poorly detected, and the gripper angle cannot be computed.

### In-the-Wild Evaluation

To test the pipeline outside the lab we ran the same task in a grocery store and a pharmacy. The robot and laptop sat on a shopping basket, which gives a repeatable height. Because the SO-ARM101's reach (about 300 mm) is roughly half that of a human arm, the basket was placed so that shelf items were within the robot's reach. That way failures reflect the pipeline and not the hardware.

<div style="display: flex; gap: 2%; justify-content: center;">
  <img src="assets/inthewild_humanhandhandcapture.JPG" alt="In-the-wild: operator reaching for shelf items" style="width: 48%;" />
  <img src="assets/inthewild_robotIK.JPG" alt="In-the-wild: robot mirrors motion via IK" style="width: 48%;" />
</div>

*In-the-wild test in a grocery store. Left: the operator reaches for shelf items while wearing the camera glasses. Right: the robot mirrors the motion; the PyBullet preview is visible on the laptop.*

Out of 75 grasp attempts across both locations, 7 succeeded: **9.3%**. The main failure is *hand occlusion by surrounding objects*. On a cluttered shelf the hand is often hidden by neighbouring products, shelf edges and price tags, and MediaPipe loses the thumb and index landmarks. Even in the lab, 17.1% of frames yield no hand detection.

{{< image_center src="assets/mosaic_in_the_wild.jpg" alt="Mosaic of successful in-the-wild grasps" width="700" >}}

*The 7 successful in-the-wild grasps. Each pair shows the human hand capture (left) and the robot's retargeted motion (right).*

### Hand Detection and WiLoR

Over 503 frames of a pick-and-place recording, MediaPipe found the right hand in 77.3% of frames, labelled it as a left hand in 5.6%, and found nothing in 17.1%. A hand-swap correction halves the mislabelled frames to 2.8% but cannot recover frames with no detection.

When the palm is partly hidden, MediaPipe's palm detector fails and the pipeline gets nothing for that frame. To see whether a stronger detector recovers these frames, we plugged in WiLoR and ran both on the same 347-frame recording:

| **Metric** | **MediaPipe** | **WiLoR** |
|---|---|---|
| Hand detected | 218 (62.8%) | 235 (67.7%) |
| Valid IK target | 208 (59.9%) | 225 (64.8%) |
| No detection | 129 (37.2%) | 112 (32.3%) |

WiLoR detects the hand in about 8% more frames than MediaPipe, and in 12 frames it finds a hand that MediaPipe missed completely. Both detectors turn a detected hand into a valid IK target more than 95% of the time. So the IK target computation is not the bottleneck. Hand detection is.

The cost is compute: WiLoR is about two orders of magnitude larger and needs a GPU. That is fine for an offline pipeline at 5 FPS but would dominate a real-time one. WiLoR is also released under a non-commercial license.

### Sim-to-Real Transfer

We compared the commanded joint trajectories with the positions the physical robot reached during replay. The tracking error oscillates around zero, so the servo tuning (P = 12, I = 0, D = 24) follows the commands without bias. The high-frequency noise comes from the commands themselves, which inherit jitter from landmark detection and IK. The robot smooths through it instead of following it. The gripper shows the largest transient errors.

{{< image_center src="assets/sim_real_tracking.png" alt="Per-joint tracking error between commanded and achieved positions" width="800" >}}

### Pipeline Latency

The three dominant stages are MediaPipe hand detection (23 ms), the RGB/depth overlay and visualisation (110 ms), and PyBullet IK solving (80 ms): 213 ms per frame, or about 5 FPS. The pipeline does *not* run in real time. Frames are recorded at 30 FPS, processed offline at about 5 FPS, and the resulting trajectory is replayed on the robot at the target frame rate.

{{< image_center src="assets/chart_latency.png" alt="Per-stage latency breakdown chart" width="600" >}}

*Per-stage latency. The frame overlay (110 ms) and the IK solver (80 ms) dominate.*

This is a design choice. The pipeline is a tool for generating trajectories, not a controller. It can extract robot joint trajectories from any pre-recorded RGB-D video whose camera pose relative to the robot is known. Most imitation-learning frameworks need paired video and action data, which is expensive to collect by leader-follower teleoperation because it needs two synchronised arms. Here the action labels come from a human wearing a camera, and no robot is needed during recording.

### Limitations

**In the lab**

1. **Thumb/index detection failure.** At some hand orientations the thumb and index landmarks are poorly detected and the gripper angle cannot be computed. This accounts for all of the lab failures.
2. **Gripper jitter.** The gripper oscillates when the thumb-index angle is near the open/close threshold. The binary gripper mode fixes this.
3. **Position over orientation.** The arm has 5 positioning joints and the target pose has 6 degrees of freedom. The solver keeps the position and lets the orientation go. That is enough for a 5 cm cube, but not for tasks where the angle of the gripper matters.

**In the wild**

1. **Hand occlusion by scene objects.** This is the dominant failure and explains the drop from 86.7% to 9.3%.
2. **Workspace mismatch.** A human arm reaches about 60 cm, the robot about 30 cm.
3. **Depth noise.** Reflective packaging gives unreliable depth readings.

An attentive operator can reduce the first two by tilting the wrist to keep the thumb and index finger in view, and by placing the basket so that items are within the robot's reach.

## What we learned

1. **An analytical pipeline is a strong zero-training baseline.** With no data and no GPU it reaches 86.7% on the structured task.
2. **Perception is the bottleneck, not kinematics.** Once a hand is detected it becomes a valid IK target more than 95% of the time. What fails is seeing the hand: the palm hiding the fingers in the lab, shelf clutter in the store.
3. **Lab numbers do not transfer.** The same pipeline goes from 86.7% on a bench to 9.3% in a store. Without the in-the-wild test we would have overestimated it badly.
4. **A better detector helps, but does not solve occlusion.** WiLoR recovers about 8% more frames, at the price of a GPU and a non-commercial license. The larger gains will have to come from tracking through short occlusions, more camera viewpoints, or depth completion.
5. **Offline is a feature.** At 213 ms per frame the pipeline cannot control a robot live, and more than half of that time is visualisation. But as an offline tool it turns any egocentric RGB-D recording into robot action labels, with no robot present at recording time. That observation is what we built on next at OMGrab: [collecting egocentric hand data at scale and training a world model on it](/posts/hand-world-model/).

<br><br>
<span style="color: grey;"> Credits:</span> <br>
<span style="color: grey;">Authored by Hendrik Chiche, Antoine Jamme, Trevor Rigoberto Martinez and Gabriel Gomes. The project started as a capstone at the Fung Institute for Engineering Leadership, UC Berkeley, with the Department of Mechanical Engineering.</span>
