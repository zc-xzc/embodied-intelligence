# 3. Active Vision for Humanoid Teleoperation

## 3.1 Research Problem

Humanoid teleoperation suffers from **limited camera field of view (FOV)**. A fixed camera cannot simultaneously observe the workspace, the manipulated object, and the operator's own body (e.g., the feet or the table below the field of view), causing collisions during teleoperation.

**Active vision** — mounting the camera on a head-like gimbal driven by the operator's head motion — provides **immersive, natural viewpoint control** ("head moves, view moves"), a lightweight alternative to multi-camera rigs.

Active perception for manipulation has also become an active research topic in 2025–2026, driven by vision-language-action (VLA) models. A survey of this literature (Section 3.5) frames the design space: **who controls the viewpoint, whether the camera physically moves, and whether the benefit of active viewing is quantified.**

## 3.2 System Overview

| Component | Specification |
|-----------|---------------|
| Head tracking | PICO 4 (6DoF) |
| Active head mechanism | **2-DoF** gimbal: yaw/pan + pitch/tilt, dual-axis STS3032 servos |
| Camera | Intel RealSense D415 |
| Mapping | VR head pose → gimbal joint commands (view mapping) |

All active-vision head mechanisms are **2-DoF**. (Historical STL filenames containing "3dof" are non-standard naming only, not three-degree-of-freedom mechanisms.)

## 3.3 Technical Components

- **Head-to-gimbal mapping and calibration**: mapping operator head pose to gimbal yaw/pitch with correct reference frames.
- **Servo control & tuning**: STS3032 servo control, smooth trajectory following.
- **Latency budget**: end-to-end latency between head motion and rendered view — a key immersion factor.
- **Viewpoint selection**: how the active view contributes to whole-body awareness.

## 3.4 Applications

- **Teleoperated manipulation** with natural, operator-driven viewpoint.
- **Whole-body collision avoidance**: observe feet/table/workspace on demand.
- **Active perception**: attention-driven viewpoint for inspection or grasp.

## 3.5 Survey: Active Perception for Manipulation (2025–2026)

Two main lines have consolidated in the recent literature; both are relevant to the design of an active-vision head.

### Line A — Active reconstruction ("embodied for 3D"): how the robot captures 3D well

- **Auto3R** (arXiv:2512.04528, 2025-12): data-driven uncertainty quantification fully automates 3D scanning and reconstruction. It runs an iterative active-reconstruction loop — reconstruct (3D Gaussian Splatting) → render → quantify per-pixel appearance and geometric uncertainty → select next viewpoint or scanning path → rescan. Uncertainty is learned self-supervised from rendered color and depth images (rather than handcrafted priors), and the loop extends to continuous scanning trajectories for a camera-equipped robot arm. This line centers on *scene capture quality* (PSNR/SSIM/LPIPS), not task success.

### Line B — Active perception manipulation ("3D for embodied"): how 3D helps the robot act well

Representative systems (survey date 2026-08, arXiv-verified):

| System | Source | Viewpoint control mechanism | Physically moving camera? | Key result |
|--------|--------|------------------------------|---------------------------|------------|
| ActiveVLA | arXiv:2601.08325, CVPR 2026 | Coarse-to-fine: critical-region localization (3D point cloud → orthographic projections → VLM heatmaps) + active viewpoint selection (hypothesis testing over candidate camera poses) + active 3D zoom-in (virtual optical zoom) | No — virtual viewpoints, virtual zoom | 91.8% RLBench avg; real-world 92–95% on occlusion-heavy tasks; up to +41% over prior VLA baselines |
| ReconVLA | arXiv:2508.10333, AAAI 2026 (Outstanding Paper) | Implicit grounding via reconstruction-supervised **gaze region**: a lightweight DiT reconstructs the attended image region; gaze region is dynamic across multi-step tasks | No — attention/gaze reconstruction | CALVIN 5/5 subtask chains 64.1% vs 50.2% explicit grounding, 0% chain-of-thought grounding; real-world beats OpenVLA / PD-VLA |
| ActiveUMI | arXiv:2510.01607 | Robot-free human demo collection with active egocentric perception: VR headset head motion drives viewpoint; learned policy controls its own viewpoint | No — VR-recorded head motion (HMD front camera as dynamic "top camera") | Six bimanual tasks incl. shirt folding; 70% in-distribution, 56% OOD |
| EyeVLA / "Robotic Eyeball" | arXiv:2511.15279 | Physical pan-tilt-zoom camera driven by discretized camera-action tokens in a VLM; IL (pseudo-labeled) + GRPO RL | Yes — physical PTZ (perception/observation tasks) | 96% avg task completion across 50 real scenes (five runs), from ~500 real samples |
| BAP / EFM-10 | arXiv:2602.01939, ICRA 2026 | Bimanual active perception: the **non-operating arm provides active hand-eye vision** ("arm-as-camera") while the operating arm provides force sensing; EFM-10 benchmark (4 categories, 10 tasks), BAPData 1,850 real demos | Yes — arm-mounted camera | Eye-in-hand active view boosts success on all EFM-10 tasks; active view should capture the operating end-effector during delicate operations |
| TAVIS | arXiv:2605.07943 | Benchmark for egocentric active vision + anticipatory gaze in imitation learning; paired headcam-vs-fixedcam protocol isolates active vision; GALT metric; TAVIS-Head (pan/tilt neck) + TAVIS-Hands (wrist cam) | Benchmark; both physical (sim) neck and fixed-cam conditions | Active-vision benefit is **task-conditional**: +28–45 pp on global search, slight degradation in fully-visible scenes; multi-task policies drop sharply under OOD |
| TAGA | arXiv:2606.05880 | Terrain-aware active gaze for locomotion: emergent ROI prediction + fine-grained cross-attention over height scans, learned purely via RL without gaze supervision | No — software gaze (humanoid locomotion) | 1.2 m real-world gap traversal (largest reported for perceptive humanoid locomotion) |

## 3.6 Gap / Novelty

Across both lines, the dominant pattern is **"camera static, perception active"**:

- ActiveVLA and ReconVLA realize activeness through **virtual viewpoint selection, virtual optical zoom, and reconstruction-supervised gaze** — the camera does not physically move.
- ActiveUMI records human head motion during data collection, but the deployed policy does not physically move a camera.
- EyeVLA is the only system with a **physical pan-tilt-zoom camera**, but it targets perception/observation tasks, not manipulation.
- BAP physically moves the camera but uses the **arm as the camera carrier**, not a dedicated head gimbal; TAGA and TAVIS operate in software-gaze / benchmark settings.

No published work combines the three-way intersection of:

1. a **physically moving camera on a dedicated 2-DoF head gimbal** on the robot body,
2. **deformable-object manipulation** (e.g., cloth), and
3. **quantitative characterization of the active-vision benefit**, i.e., a benefit curve (fixed vs. active vs. saccade viewpoints) under an occlusion-density gradient.

Existing works report only average success with/without active viewing (ActiveUMI, TAVIS, BAP); **none reports how the benefit of active vision varies with occlusion density** — that quantitative dimension remains open.

## 3.7 Open Problems

- **End-to-end latency optimization** (head tracking → control → video loopback).
- **Gaze/attention-based active vision**, beyond head motion (cf. ReconVLA gaze-region supervision, TAGA emergent gaze).
- **Viewpoint control in occluded / confined spaces**.
- **Integration with force feedback**: haptic + active vision combined feedback.
- **Active vision in autonomous (non-teleop) settings** as a perception modality.
- **Benefit quantification under occlusion-density gradients**: a fixed-vs-active-vs-saccade benefit curve is missing from the literature.

## 3.8 References

- Auto3R — arXiv:2512.04528
- ActiveVLA — arXiv:2601.08325 (CVPR 2026)
- ReconVLA — arXiv:2508.10333 (AAAI 2026)
- ActiveUMI — arXiv:2510.01607
- EyeVLA / Robotic Eyeball — arXiv:2511.15279
- BAP / EFM-10 — arXiv:2602.01939 (ICRA 2026)
- TAVIS — arXiv:2605.07943
- TAGA — arXiv:2606.05880
- Platform assets and hardware documentation are maintained in the `robot_platform` repository.
