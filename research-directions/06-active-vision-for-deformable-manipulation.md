# 6. Active Vision for Deformable Object Manipulation

## 6.1 Research Problem

Cloth folding is a long-horizon, multi-stage, strongly self-occluding deformable manipulation task. Fabric has no fixed geometry, its state is never fully observable, and the manipulator's own end-effector occludes the region being folded at the critical moment. A fixed camera therefore cannot reliably observe the fold line, edge alignment, or crease orientation during folding.

Active vision — treating the camera viewpoint as a **learnable action** (a policy decides where and when to look) — is a candidate remedy. This is distinct from merely mounting a camera: the gimbal's motion itself is an output of the policy, chosen to resolve occlusion and to acquire task-relevant, viewpoint-dependent information.

## 6.2 Related Work

- **ActiveUMI** (arXiv:2510.01607, 2025): robot-free demonstration collection with active egocentric perception driven by human head motion; includes bimanual shirt folding. Demonstrates that viewpoint choice during data collection matters, but the deployed policy does not physically move a camera.
- **DeMaVLA** (arXiv:2605.31286): a vision-language-action foundation model for generalizable deformable manipulation, including cloth folding. Strong in controlled settings; robustness to randomized, heavily creased initial states and to hand occlusion during folding is not its focus.
- **ReconVLA** (arXiv:2508.10333, AAAI 2026): reconstruction-supervised gaze-region grounding. A form of "soft" active perception on a static camera; the attended region is implicit and dynamic across multi-step tasks.
- **TAVIS** (arXiv:2605.07943): egocentric active-vision benchmark isolating the active-vision benefit. Shows the benefit is **task-conditional**: large gains on global-search tasks, slight degradation in fully-visible scenes.
- **EyeVLA** (arXiv:2511.15279): a physical pan-tilt-zoom camera driven by camera-action tokens, but targeting perception/observation tasks rather than manipulation.
- **π0.5** (flow-matching VLA, 2025): continuous action generation via flow matching; a reference architecture for emitting camera/viewpoint actions jointly with end-effector actions.

## 6.3 Gap / Novelty

The dominant pattern in 2025–2026 active-perception VLA work is **"camera static, perception active"** (virtual viewpoint selection, virtual zoom, attention, gaze-region supervision). Systems with a physically moving camera (EyeVLA; BAP/EFM-10) either target non-manipulation tasks or use the arm itself as the camera carrier. No published work combines:

1. a **physically moving camera on a dedicated 2-DoF head gimbal**,
2. **deformable-object manipulation** (cloth folding), and
3. a **quantitative characterization of the active-vision benefit** (a benefit curve as occlusion difficulty varies).

At the task level, deformable-folding policies are evaluated in controlled scenes (fixed placement, standardized fold). The regime of *randomized creased starts + hand occlusion during folding* — where fixed cameras are expected to fail — is unaddressed.

## 6.4 Proposed Research Design

**Architecture.** Treat the gimbal pose (yaw, pitch) as a **first-class action dimension**: the policy jointly denoises manipulator actions and camera actions in a flow-matching framework (cf. π0.5), i.e., the policy outputs "where the hand moves" and "where the eye looks" simultaneously. This realizes active vision as a policy, not a fixed sensor.

**Three-arm comparison** (isolating the source of any benefit):

| Arm | Viewpoint control | Purpose |
|-----|-------------------|---------|
| Fixed camera | Static viewpoint | Baseline |
| Preset saccade | Stage-conditional rules (panorama during flatten → oblique during fold) | Upper bound of handcrafted active viewing |
| Learned gaze | Policy learns when/where to look | Whether learning active viewing exceeds handcrafted rules |

**Mechanistic hypotheses** for why an active viewpoint helps folding:

1. **Dynamic occlusion avoidance** — the gripper/hand occludes the fold line during folding; an active viewpoint can move to the side to observe alignment at the moment of folding.
2. **Viewpoint-dependent directional cues** — crease orientation and edge alignment are visible from oblique views but lost in top-down views; a fixed top-down camera discards this information dimension.
3. **Task-conditional panorama↔close-up switching** — flattening requires a global view (how far the cloth is unfolded, where the creases are); folding requires a close-up (edge alignment). A single fixed camera cannot satisfy both observation regimes, whereas a 2-DoF gimbal can — mirroring human folding behavior of looking at the whole, then at the detail.

**Key intermediate metric: observation-target hit rate.** Whether the active policy's viewport actually contains the feature most relevant to the current fold decision (crease line, edge corner). This is earlier and more diagnostic than end-to-end success, and has not been quantified in the literature.

**Benefit quantification.** Measure the success-rate delta across the three arms along an occlusion-difficulty gradient (initial cloth randomness, crease count, number of folds, hand-occlusion ratio). The output is a **benefit boundary curve**: when active viewing is worth it, and by how much — a dimension absent from existing fixed-vs-active comparisons.

## 6.5 Evaluation Design

- **Task suite**: four-stage folding pipeline (flatten → corner/edge grasp → fold → align/shape) across multiple garments and fold types.
- **Metrics**: end-to-end task success; observation-target hit rate; completion time; benefit boundary curve (fixed vs saccade vs learned) under occlusion-density gradients.
- **Ablations**: three-arm viewpoint control; with/without close-up switching rules.
- **Data collection**: dual-view capture — head-fixed baseline + active-gimbal experimental group; format LeRobot / HDF5.

## 6.6 Open Problems

- Quantitative benefit boundary of active vision under occlusion-density gradients (fixed vs active vs saccade).
- Generalization across garments, fold types, and cloth physics; sim-to-real of gimbal viewpoint control.
- Coupling between viewpoint action and manipulation action (coordination, latency, action-space scaling).
- Combining an active viewpoint with force feedback for contact-rich deformable tasks.
- Evaluation of learned-gaze policies under out-of-distribution scenes (cf. TAVIS).

## 6.7 References

- ActiveUMI — arXiv:2510.01607
- DeMaVLA — arXiv:2605.31286
- ReconVLA — arXiv:2508.10333 (AAAI 2026)
- TAVIS — arXiv:2605.07943
- EyeVLA — arXiv:2511.15279
- π0.5 — flow-matching VLA (2025)
