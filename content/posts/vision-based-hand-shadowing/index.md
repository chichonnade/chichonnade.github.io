---
title: "Vision-Based Hand Shadowing for Robotic Manipulation via Inverse Kinematics"
date: 2026-03-03
lastmod: 2026-12-08
draft: false
cover:
  image: assets/robot_shadowing_human_inrealtime.png
  alt: "Hand Shadowing Robot Teleoperation"
---
{{< mathjax >}}

{{< image_center src="assets/hand_shadowing_demo.webp" alt="Human demo next to robot replay: a hand picks items off store shelves and the robot gripper repeats the same motion" width="720" >}}

We turn first-person video of a human hand into trajectories for a low-cost robot arm, with no training data and no GPU. A single RGB-D camera on 3D-printed glasses records the operator. The pipeline detects 21 hand landmarks with MediaPipe Hands, lifts them to 3D with the depth image, moves them into the robot frame, and solves a damped-least-squares inverse kinematics (IK) problem to get joint commands for the SO-ARM101 arm (5 arm joints + 1 gripper). The trajectory is previewed in simulation, then replayed on the real robot.

On a structured pick-and-place benchmark the pipeline succeeds **86.7% ± 4.2%** of the time over three independent runs (150 episodes), against 92% for ACT and 35-50% for three vision-language-action models trained on teleoperation data. In a grocery store and a pharmacy, success drops to **9.3%** because surrounding objects hide the hand.

#### Paper: [arXiv:2603.11383](https://arxiv.org/abs/2603.11383) &nbsp;|&nbsp; Demo: [YouTube](https://youtu.be/mKtVg_gYwf8) &nbsp;|&nbsp; Code: [GitHub](https://github.com/chichonnade/Vision-Based-Hand-Shadowing) &nbsp;|&nbsp; Models & Data: [HuggingFace](https://huggingface.co/Chichonnade)

*Status: accepted for publication in IEEE Access (May 2026). The accepted version adds repeated runs with confidence intervals, an error analysis of the IK solver, a smoothing ablation, a sim-to-real check and an experiment with the WiLoR hand detector. This page follows the accepted version.*

## Introduction

Teaching robots to manipulate objects the way humans do is a central goal of robotics research. Two paradigms dominate: *teleoperation*, where a human controls the robot directly, and *imitation learning*, where a policy is trained from recorded demonstrations ([Zhao et al., 2023](https://arxiv.org/abs/2304.13705); [Cadena et al., 2025](https://arxiv.org/abs/2506.01844)). Teleoperation gives immediate, interpretable control but usually needs expensive hardware such as exoskeletons, leader-follower arm pairs, or VR headsets ([Cheng et al., 2025](https://arxiv.org/abs/2310.11604); [Ding et al., 2024](https://arxiv.org/abs/2407.03162)). Imitation learning needs careful data collection, GPU training, and policy evaluation.

Recent marker-free approaches such as AnyTeleop and Dex-Cap show that vision-based hand tracking can replace specialised hardware, but they typically need GPU pose estimators, several cameras, or dexterous multi-finger hands. We wanted the simplest complete version: one egocentric RGB-D camera, CPU-only hand detection, analytical IK, and a low-cost arm.

The pipeline is built for **offline** trajectory generation, not real-time control. It converts a first-person recording into a robot trajectory that can be replayed on hardware and reused as training data.

Our contributions are:

1. An end-to-end, CPU-only pipeline from egocentric RGB-D video to single-arm robot trajectories via damped-least-squares IK, with no training data.
2. A sim-to-real workflow that previews and validates each trajectory in PyBullet before it runs on the SO-ARM101.
3. A comparison of analytical IK retargeting with four learned policies (ACT, SmolVLA, \(\pi_{0.5}\), GR00T N1.5) on a structured pick-and-place benchmark, with confidence intervals over three independent runs.
4. An error analysis: IK solver accuracy, trajectory smoothness, and an ablation of the smoothing parameter.
5. An in-the-wild evaluation in a grocery store and a pharmacy.

## Related Work

### Hand Pose Estimation

[MediaPipe Hands](https://arxiv.org/abs/2006.10214) (Zhang et al., 2020) runs on-device at 30 Hz with a two-stage BlazePalm + landmark pipeline that predicts 21 keypoints, and needs no GPU. We use it for its CPU efficiency. [WiLoR](https://arxiv.org/abs/2409.12259) (Potamias et al., 2024) is more accurate, with a DarkNet localiser followed by a ViT-based 3D reconstructor, but needs GPU inference. Both output 21 keypoints compatible with the [MANO hand model](https://doi.org/10.1145/3130800.3130883). WiLoR's localiser copes better with partial occlusion than BlazePalm, so we test it as a way to reduce occlusion failures.

### Teleoperation and Marker-Free Retargeting

[Open-TeleVision](https://arxiv.org/abs/2310.11604) (Cheng et al., 2025) provides stereoscopic VR teleoperation for humanoid robots. [Bunny-VisionPro](https://arxiv.org/abs/2407.03162) (Ding et al., 2024) uses Apple Vision Pro for bimanual dexterous control with haptic feedback. AnyTeleop retargets hand poses to many robot end-effectors with GPU-accelerated optimisation, and Dex-Cap records dexterous demonstrations with a motion-capture glove. These systems target dexterous hands or need specialised hardware. Ours uses an RGB-D camera and 3D-printed parts.

### Imitation Learning

[ACT](https://arxiv.org/abs/2304.13705) (Zhao et al., 2023) introduced action chunking with transformers for fine-grained bimanual manipulation. [SmolVLA](https://arxiv.org/abs/2506.01844) (Cadena et al., 2025) is a 450M-parameter vision-language-action model trainable on a single GPU. [\(\pi_0\)](https://arxiv.org/abs/2410.24164) (Black et al., 2024) is a generalist robot foundation model that uses flow matching over a VLM backbone.

### Low-Cost Robotics and Simulation

The [SO-ARM100/101](https://github.com/TheRobotStudio/SO-ARM100) is a 6-DOF arm using STS3215 bus servos with 30 kg·cm torque. [LeRobot](https://github.com/huggingface/lerobot) is a hardware-agnostic Python framework for data collection, training, and deployment. [PyBullet](http://pybullet.org) provides rigid body dynamics with built-in inverse kinematics.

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

The sensor is an Intel RealSense D400-series stereo depth camera mounted on 3D-printed glasses made of three PLA/ABS parts (frame, two temple branches, camera mount bracket). It streams synchronised RGB and depth at 640×480 and 30 FPS over USB-C. The robot is a single SO-ARM101 follower arm with 6 revolute joints (5 arm + 1 gripper) driven by STS3215 Feetech bus servos.

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/hardware_description.png" alt="Annotated hardware: RealSense camera on an angled mount, camera stand, 6-DOF arm, and 12V battery" style="width: 48%;" />
  <img src="assets/robot.JPG" alt="Lab bench setup with SO-ARM101 robot and RealSense camera" style="width: 49%;" />
</div>

*Hardware setup. Left: the RealSense camera on its angled mount and stand, the arm, and the 12 V battery used for the in-the-wild tests. Right: the lab bench. The camera on the stand points in the same direction as the glasses-mounted camera, tilted 50° below horizontal and 0.48 m above the robot base.*

## Methods

### RGB-D Capture and Camera Model

We model the camera with the pinhole projection:

$$ \begin{bmatrix} u \\ v \end{bmatrix} = \begin{bmatrix} f_x & 0 & c_x \\ 0 & f_y & c_y \end{bmatrix} \begin{bmatrix} X/Z \\ Y/Z \\ 1 \end{bmatrix} $$

where \((f_x, f_y)\) are the focal lengths and \((c_x, c_y)\) is the principal point, both read from the camera stream at start-up.

### Hand Pose Estimation

MediaPipe Hands predicts 21 keypoints per hand on CPU: a BlazePalm detector finds the hand, then a landmark network regresses the 2D keypoints \(\{(u_i, v_i)\}_{i=0}^{20}\) for the wrist and finger joints. To reduce jitter we smooth the raw landmark array \(\mathbf{P}_t^{\text{raw}}\) with an exponential moving average (EMA):

$$ \mathbf{P}_t = \alpha \, \mathbf{P}_t^{\text{raw}} + (1 - \alpha) \, \mathbf{P}_{t-1}, \quad \alpha = 0.8 $$

### Depth-Based 3D Reconstruction

Two landmarks define the gripper: \(\mathbf{P}_1\), the thumb MCP joint, and \(\mathbf{P}_2\), the index finger MCP joint. Each 2D landmark is deprojected to a 3D point in camera space using the depth image \(D\) (in metres) and the intrinsics:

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

Given the target position and orientation, we solve for the 5 arm joint angles \(\mathbf{q} = (q_1, \ldots, q_5)\) with a damped-least-squares problem, using PyBullet's IK engine:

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

Validated actions run on the SO-ARM101 through LeRobot. Each joint angle is normalised to \(a_{\text{norm}} \in [0, 1]\) with the joint limits, then converted to LeRobot's motor units:

$$ a_{\text{motor}} = \begin{cases} (a_{\text{norm}} - 0.5) \times 200 & \text{arm joints} \\ a_{\text{norm}} \times 100 & \text{gripper} \end{cases} $$

Three gripper modes are supported: *Normal* (raw angle), *Binary* (threshold at 60°, fully open or closed), and *Offset* (adds a configurable offset for tighter grasps).

{{< image_center src="assets/robot_shadowing_human_inrealtime.png" alt="Hand shadowing: operator grasps object while robot mirrors the pose" width="700" >}}

*Hand shadowing. Left: the operator wearing the RealSense glasses performs a grasp. Right: the SO-ARM101 mirrors the hand pose through the IK pipeline.*

## Experimental Setup

### Hardware and Software

- **Camera**: Intel RealSense D400, 640×480 RGB+D at 30 FPS
- **Robot**: single SO-ARM101 follower arm (STS3215 servos, 30 kg·cm torque)
- **Glasses**: custom 3D-printed PLA mount (frame, 2× branch, mount bracket)
- **Compute**: Apple M-series or x86 laptop. MediaPipe runs on CPU and the IK solver needs no GPU.

#### SO-ARM101 Joint Angle Ranges (Radians)

| **Joint** | **Min** | **Max** | **Range (°)** |
|---|---|---|---|
| Shoulder pan | −1.920 | +1.920 | 220.0 |
| Shoulder lift | −1.745 | +1.745 | 200.0 |
| Elbow flex | −1.745 | +1.571 | 190.0 |
| Wrist flex | −1.658 | +1.658 | 190.0 |
| Wrist roll | −2.793 | +2.793 | 320.0 |
| Gripper | −0.175 | +1.745 | 110.0 |

#### Physical Robot Servo Parameters

| **Parameter** | **Value** |
|---|---|
| P coefficient | 12 |
| I coefficient | 0 |
| D coefficient | 24 |
| Arm acceleration limit | 50 / 254 |
| Gripper acceleration limit | 100 / 254 |
| Arm velocity limit | 1500 RPM |
| Gripper velocity limit | 3000 RPM |

### Task and Protocol

The benchmark task is: *"Grab the purple cube and drop it in the box."* The cube is a 5×5×5 cm foam block placed on a 3×3 tile grid (tiles #1-#9), with a 25×25 cm cardboard box to the left of the grid. We chose it because it is the simplest task that exercises the whole pipeline, from hand tracking to physical grasping, while staying within what a 5-joint arm with a two-finger gripper and about 300 mm of reach can do. A harder task would mix pipeline failures with hardware limits.

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/robotmountedcamera_pov.jpg" alt="Camera point of view of the tile grid with the purple cube" style="width: 48%;" />
  <img src="assets/robot_grabbing_cube.JPG" alt="SO-ARM101 grasping the purple cube" style="width: 48%;" />
</div>

*Pick-and-place benchmark. Left: the camera's view of the tile grid, with the cube on tile #5. Right: the SO-ARM101 grasping the cube. The grid is marked with orange tape and the box sits to the left.*

For the IK pipeline, the operator wears the glasses and performs the task naturally. The pipeline records RGB-D at 30 FPS to a `.bag` file, processes it offline into joint-angle actions, previews the trajectory in PyBullet, and then runs it on the robot.

The benchmark uses tiles #1-#5 with 10 grasps per tile, so 50 episodes per approach. Pilot trials on tiles #6-#9 showed two problems, so we left them out:

- **IK pipeline**: tiles #6-#9 are closer to the robot base. The operator has to reach down and behind, and the thumb and index finger end up partly hidden from the camera by the hand itself.
- **Learned policies**: the robot's own gripper can hide the cube in the policy's camera view at some grid positions.

### Policy Training

For the comparison we collected 50 demonstration episodes (about 40 s each, tiles #1-#5) by leader-follower teleoperation with a second SO-ARM101 as leader, recording RGB, depth and joint angles in LeRobot dataset format. Four policies were fine-tuned on Google Colab (T4 GPU, 16 GB):

- **ACT** ([Zhao et al., 2023](https://arxiv.org/abs/2304.13705)): batch size 4-6, 50k steps.
- **SmolVLA** ([Cadena et al., 2025](https://arxiv.org/abs/2506.01844)): batch size 64, 20k steps.
- **\(\pi_{0.5}\)** ([Black et al., 2024](https://arxiv.org/abs/2410.24164)): batch size 32, 3k steps, bfloat16.
- **GR00T N1.5**: batch size 32, 3k steps.

## Results and Discussion

### Pipeline Latency

The three dominant stages are MediaPipe hand detection (23 ms), the RGB/depth overlay and visualisation (110 ms), and PyBullet IK solving (80 ms): 213 ms per frame, or about 5 FPS. The pipeline does *not* run in real time. Frames are recorded at 30 FPS, processed offline at about 5 FPS, and the resulting trajectory is replayed on the robot at the target frame rate.

{{< image_center src="assets/chart_latency.png" alt="Per-stage latency breakdown chart" width="600" >}}

*Per-stage latency. The frame overlay (110 ms) and the IK solver (80 ms) dominate.*

This is a design choice. The pipeline is a tool for generating trajectories, not a controller. It can extract robot joint trajectories from any pre-recorded RGB-D video whose camera pose relative to the robot is known. Most imitation-learning frameworks need paired video and action data, which is expensive to collect by leader-follower teleoperation because it needs two synchronised arms. Here the action labels come from a human wearing a camera, and no robot is needed during recording.

### Pick-and-Place Success Rates

The IK pipeline was evaluated in three independent runs of 50 episodes each. It succeeds **86.7% ± 4.2%** of the time (130/150) with zero training. All of its failures come from the thumb and index landmarks being poorly detected at certain hand orientations, which prevents the gripper angle from being computed.

| **Approach** | **Training Steps** | **Inference Hz** | **Success Rate** |
|---|---|---|---|
| IK Retargeting (ours) | --- | ~5 (offline) | 86.7 ± 4.2% |
| ACT | 50k | ~10 | **92%** |
| SmolVLA | 20k | ~10 | 50% |
| \(\pi_{0.5}\) | 3k | ~10 | 40% |
| GR00T N1.5 | 3k | ~10 | 35% |

{{< image_center src="assets/chart_pertile.png" alt="IK retargeting per-tile success rates" width="600" >}}

*IK retargeting success per tile (out of 10 grasps, averaged over 3 runs). Tile #1, farthest from the robot and with the most natural hand pose, is a perfect 10/10 in every run. Tile #5, closest to the robot base, falls to 6.7 ± 0.6 because the hand orientation hides the thumb and index finger from the camera.*

ACT reaches 92%, above the IK pipeline's mean. One likely reason is that leader-follower demonstrations are physically successful trajectories, whereas the IK pipeline has to reconstruct the motion from vision at every frame and fails when the landmarks are poor. ACT also had the largest training budget. SmolVLA reaches 50%, \(\pi_{0.5}\) 40% after a short fine-tuning of 3k steps, and GR00T N1.5 35%.

A likely failure mode for SmolVLA, \(\pi_{0.5}\) and GR00T N1.5 is *self-occlusion*: during the approach the gripper partly hides the cube in the camera view. ACT seems more robust to this, possibly because action chunking carries the policy through short occlusions.

### Approach Comparison

| **Property** | **IK (ours)** | **Learned Policies** |
|---|---|---|
| Training data | None | 50 episodes (33 min) |
| Training time | 0 | 2-8 h on T4 GPU |
| Inference rate | ~5 Hz (offline) | ~10 Hz |
| Generalisation | Task-agnostic | Task-specific (ACT) or language-conditioned |
| Failure mode | Hand occlusion | Gripper self-occlusion |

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

### IK Solver Accuracy

We re-ran the pipeline on a recorded demonstration and compared the forward kinematics of the solved joint angles with the target pose on 125 frames.

- **Position error: 36.4 mm on average** (std 2.5 mm, max 43.3 mm), about 12% of the arm's reach. This is acceptable for a 50 mm cube.
- **Orientation error: 163.4° on average.** The arm has 5 positioning joints and the target has 6 degrees of freedom, so the solver cannot satisfy both and gives up orientation to keep position.

{{< image_center src="assets/ik_target_error.png" alt="IK solver position and orientation error distributions" width="700" >}}

### Trajectory Smoothness and EMA Ablation

We measure smoothness with the RMS jerk (third time-derivative of the joint angles) over 830 frames from 4 demonstrations. EMA smoothing with \(\alpha_{\text{IK}} = 0.5\) reduces jerk by 57-68% on every joint.

| **Joint** | **Raw (rad/s³)** | **Smoothed (rad/s³)** | **Reduction** |
|---|---|---|---|
| Shoulder pan | 10.4 | 3.3 | −68% |
| Shoulder lift | 16.9 | 6.5 | −62% |
| Elbow flex | 25.8 | 9.5 | −63% |
| Wrist flex | 35.9 | 13.6 | −62% |
| Wrist roll | 47.3 | 20.4 | −57% |
| Gripper | 66.2 | 24.2 | −63% |

Sweeping \(\alpha_{\text{IK}}\) from 0.3 to 1.0 (no smoothing) shows the trade-off. At 0.3 the trajectory is smooth (7.0 rad/s³ jerk, 3.9 mm jitter) but lags behind the hand. At 1.0 jerk rises to 33.7 rad/s³ and jitter to 5.7 mm. The value we use, 0.5, sits in between: 12.9 rad/s³ jerk, 4.5 mm position jitter and 2.3° orientation jitter.

{{< image_center src="assets/ema_ablation.png" alt="EMA smoothing ablation: jerk, position jitter and orientation jitter against the smoothing parameter" width="800" >}}

In Cartesian space, smoothing reduces the mean frame-to-frame end-effector movement from 5.75 mm to 4.52 mm (−21%) and the orientation change from 3.89° to 2.42° (−38%). Joints rarely hit their limits: the worst is wrist flex, within 0.05 rad of its upper limit in 4.7% of frames.

{{< image_center src="assets/endeffector_accuracy.png" alt="End-effector jitter distributions and workspace" width="700" >}}

### Sim-to-Real Transfer

We compared the commanded joint trajectories with the positions the physical robot reached during replay. The tracking error oscillates around zero, so the servo tuning (P = 12, I = 0, D = 24) follows the commands without bias. The high-frequency noise comes from the commands themselves, which inherit jitter from landmark detection and IK. The robot smooths through it instead of following it. The gripper shows the largest transient errors.

{{< image_center src="assets/sim_real_tracking.png" alt="Per-joint tracking error between commanded and achieved positions" width="800" >}}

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

### Failure Modes

**In the lab**

1. **Thumb/index detection failure.** At some hand orientations the thumb and index landmarks are poorly detected and the gripper angle cannot be computed. This accounts for all of the IK pipeline's lab failures.
2. **Gripper self-occlusion (learned policies).** The gripper hides the cube from the camera during the approach.
3. **Gripper jitter.** The gripper oscillates when the thumb-index angle is near the open/close threshold. The binary gripper mode fixes this.

**In the wild**

1. **Hand occlusion by scene objects.** This is the dominant failure and explains the drop from 86.7% to 9.3%.
2. **Workspace mismatch.** A human arm reaches about 60 cm, the robot about 30 cm.
3. **Depth noise.** Reflective packaging gives unreliable depth readings.

An attentive operator can reduce the first two by tilting the wrist to keep the thumb and index finger in view, and by placing the basket so that items are within the robot's reach.

## What we learned

1. **An analytical pipeline is a strong zero-training baseline.** With no data and no GPU it reaches 86.7% on the structured task. ACT needed 50 teleoperated episodes and 50k training steps to do 5 points better, and three fine-tuned vision-language-action models stayed at 35-50%.
2. **Perception is the bottleneck, not kinematics.** Once a hand is detected it becomes a valid IK target more than 95% of the time. What fails is seeing the hand: the palm hiding the fingers in the lab, shelf clutter in the store.
3. **Lab numbers do not transfer.** The same pipeline goes from 86.7% on a bench to 9.3% in a store. Without the in-the-wild test we would have overestimated it badly.
4. **A better detector helps, but does not solve occlusion.** WiLoR recovers about 8% more frames, at the price of a GPU and a non-commercial license. The larger gains will have to come from tracking through short occlusions, more camera viewpoints, or depth completion.
5. **One run is not a result.** Our first submission reported 90% from a single run of 50 episodes. Three runs give 86.7% ± 4.2%. The repeat was added during review, and the per-tile breakdown it produced (10/10 on tile #1, 6.7/10 on tile #5) explains the failures better than the headline number.
6. **A 5-joint arm forces a choice between position and orientation.** The solver keeps position within 36 mm and lets orientation go. That is enough for a 5 cm cube, and it tells us which tasks this arm cannot be asked to do.
7. **Smoothing is a trade-off you have to measure.** Two EMA filters, one on landmarks and one on joint angles, cut jerk by about 60%. More smoothing makes the robot lag behind the hand, less makes it shake.
8. **Offline is a feature.** At 213 ms per frame the pipeline cannot control a robot live, and more than half of that time is visualisation. But as an offline tool it turns any egocentric RGB-D recording into robot action labels, with no robot present at recording time. That observation is what we built on next at OMGrab: [collecting egocentric hand data at scale and training a world model on it](/posts/hand-world-model/).

## Future Work

- **Occlusion-robust hand tracking**: temporal filtering to interpolate through short occlusions, learned depth completion, or several cameras.
- **6-DoF grasp pose estimation**: replacing the geometric thumb-index angle with a learned grasp-pose predictor for varied object shapes.
- **Dual-arm extension**: simultaneous bimanual control.
- **Industrial data collection**: the only wearable hardware is a pair of camera glasses, so the pipeline suits capturing demonstrations on factory or warehouse floors, where leader-follower setups are impractical.

<br><br>
<span style="color: grey;"> Credits:</span> <br>
<span style="color: grey;">Authored by Hendrik Chiche, Antoine Jamme, Trevor Rigoberto Martinez and Gabriel Gomes. The project started as a capstone at the Fung Institute for Engineering Leadership, UC Berkeley, with the Department of Mechanical Engineering.</span>
