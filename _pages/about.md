---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

Hi, I am **Yi Gao (高熠)**, a third-year undergraduate in the [SWUFE-UD Institute of Data Science](https://dids.swufe.edu.cn/EN/Home.htm), an English-medium dual-degree program between the **University of Delaware** and **Southwestern University of Finance and Economics** (B.S. in Information Systems, GPA 87.7/100, expected June 2028).

My research focuses on **robot learning for physical interaction**—specifically **force-aware and contact-rich humanoid whole-body control**, **steerable interaction interfaces** bridging high-level agentic planning with dynamics-grounded low-level controllers, and **hardware–software co-design**. Currently, I work on post-training reward-conditioned interaction atop frozen humanoid foundation models (**ForceBFM**) and collaborate with [Pengxiang Ding](https://dingpx.github.io/) at [SymBiosis Robotics](https://symbiosis-robotics.com/research/dpc/en/) on single-stage sensorless compliance for general humanoid motion tracking (**FoRMT**, evolved from SoftSONIC). Previously, I interned at Lenovo Robotics Research Institute (Shanghai), building context-grounded quadruped robot agents.

<div class="seeking-banner">
  <strong>Research Availability:</strong> I am seeking a <strong>Summer 2027 research internship</strong> (on-site or remote) in humanoid whole-body control, contact-rich manipulation, tactile/force interaction, or hardware–software co-design, and plan to apply for <strong>Fall 2028 Robotics / CS PhD</strong> programs.
</div>

[CV (PDF)]({{ '/Yi_Gao_CV.pdf' | relative_url }}) · [Email (`gaoyi@udel.edu`)](mailto:gaoyi@udel.edu) · [GitHub](https://github.com/GaoE05)

# Research
<span class='anchor' id='research'></span>

## ForceBFM: Reward-Conditioned Interaction Atop Frozen Humanoid Foundation Models
<div class="paper-meta">
  <span class="paper-badge">First Author</span>
  <span class="paper-badge accent">Under Review, 2026</span>
  <span>Collaborative Robotics Research · Oct 2026 – Present</span>
</div>

Can post-training reward functions select and compose contrasting whole-body contact responses (*bracing, local yielding, 360° leading, crouched stepping, walk-tray, and braking*) atop a frozen behavioral foundation model without policy updates?

- **Dual-Path Unsupervised FB Adapter (+2.3% params):** Freezes pretrained **BFM-Zero** (π<sub>0</sub>) and trains a lightweight Forward–Backward (FB) interaction adapter over nominal-relative physical features without task interaction rewards. Factorizes control into **9-basis simplex motion-latent steering** (Path 1, whole-body stepping) and **zero-initialized rank-32 internal activation modulation with exact idle bypass** (Path 2, local arm compliance), projecting new or composed rewards in **0.06 ms** with zero policy updates.
- **Zero-Shot MuJoCo Benchmarks & Mechanism Diagnostics:** Across 3 seeds on Unitree G1, reward re-weighting cuts wrist spring force by **34.4%**, transfers zero-shot to unseen elbows (**+23.4%**), and achieves consistent 360° follow-vs-brace separation across **3/3 seeds** (vs. 1/3 for a matched fixed-mode baseline). Representation and overload audits further isolate linear decodability bottlenecks and quantify safety-critic generalization bounds.
- **Sensorless Proprioceptive Bridge:** Distills a 0.40 s causal CNN from proprioception and joint PD torques via DAgger without external F/T sensors, recovering **82% of oracle unseen-elbow performance** with <10% unloaded steering drift under ≤ 20 ms observation lag.

---

## FoRMT: Single-Stage Force-Responsive Compliance Learning for General Humanoid Motion Tracking
<div class="paper-meta">
  <span class="paper-badge">Co-First Author</span>
  <span class="paper-badge accent">Manuscript / Under Review, 2026</span>
  <span><a href="https://symbiosis-robotics.com/research/dpc/en/">SymBiosis Robotics</a> · Advisor: <a href="https://dingpx.github.io/">Pengxiang Ding</a> · May 2026 – Present</span>
</div>

Evolved from **SoftSONIC**, **FoRMT** endows an unmodified, completely frozen general humanoid motion tracker ([SONIC](https://nvlabs.github.io/GEAR-SONIC/)) with sensorless whole-body compliance while preserving multi-interface compatibility (teleoperation, motion references, and video-derived commands).

- **Frozen-Backbone Residual Architecture:** Keeps SONIC's pretrained encoder, FSQ, and control decoder 100% frozen, attaching a zero-initialized **64-D post-FSQ token residual** paired with a scratch proprioceptive/motor-torque wrist-force estimator and an explicit pelvis-frame compliant wrist-target predictor (no wrist F/T sensors or world localization).
- **Single-Stage Force-Conditioned World Model:** Constructs SoftMimic-inspired phase-aligned whole-body IK compliant references over **9,317 BONES-SEED motions** and optimizes the residual directly via 32-step differentiable world-model rollouts (recomputing state-dependent 6-DoF virtual-spring wrenches and predicted motor torques)—eliminating teacher–student distillation.
- **Cross-Engine & Physical Unitree G1 Validation:** In zero-shot MuJoCo tests, FoRMT yields **>3× farther** than frozen SONIC at 25 N while nearly halving pelvis drag, leads extreme-load survival (**63.9% at 80 N** vs. 33.3% two-stage), attains **55–90% kinesthetic guiding** (vs. 0–5% SONIC), reduces actuation jitter by **3.7–5.3×** vs. two-stage fine-tuning, and cuts rigid-contact impulse by **31.2%**. Deployed at **50 Hz (C++/TensorRT)** on a physical Unitree G1, achieving smooth bilateral yielding (**274 mm / 341 mm**, <1.5% energy >3 Hz, <13 mm post-release settle).
- **My Role:** Initiated the SoftSONIC formulation, built the IK compliant-data and frozen-SONIC latent-residual pipeline, ran simulation benchmarks and ablations, and implemented the 50 Hz C++/TensorRT real-G1 deployment.

# Real-Robot Demonstrations
<span class="anchor" id="demos"></span>

**50 Hz Physical Unitree G1 Compliance Trials (FoRMT / SoftSONIC).** Sensorless bilateral yielding under manual human interaction across standing, walking, and door-opening motion replays, plus zero-shot yielding on an **unseen backward-walking reference** excluded from residual-policy training.

<div class="softsonic-demos">
  <figure class="softsonic-demo">
    <figcaption><strong>Standing</strong><span class="softsonic-demo-tag trained">Trained motion</span></figcaption>
    <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/softsonic/stand-trained.jpg' | relative_url }}" aria-label="Standing with manual interaction">
      <source src="{{ '/assets/videos/softsonic/stand-trained.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video. <a href="{{ '/assets/videos/softsonic/stand-trained.mp4' | relative_url }}">Open the video</a>.
    </video>
    <a class="softsonic-demo-link" href="{{ '/assets/videos/softsonic/stand-trained.mp4' | relative_url }}">Open video</a>
  </figure>
  <figure class="softsonic-demo">
    <figcaption><strong>Walking</strong><span class="softsonic-demo-tag trained">Trained motion</span></figcaption>
    <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/softsonic/walking-trained.jpg' | relative_url }}" aria-label="Walking with manual interaction">
      <source src="{{ '/assets/videos/softsonic/walking-trained.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video. <a href="{{ '/assets/videos/softsonic/walking-trained.mp4' | relative_url }}">Open the video</a>.
    </video>
    <a class="softsonic-demo-link" href="{{ '/assets/videos/softsonic/walking-trained.mp4' | relative_url }}">Open video</a>
  </figure>
  <figure class="softsonic-demo">
    <figcaption><strong>Door-opening motion replay</strong><span class="softsonic-demo-tag trained">Trained motion</span></figcaption>
    <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/softsonic/door-motion-trained.jpg' | relative_url }}" aria-label="Door-opening motion replay with manual interaction">
      <source src="{{ '/assets/videos/softsonic/door-motion-trained.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video. <a href="{{ '/assets/videos/softsonic/door-motion-trained.mp4' | relative_url }}">Open the video</a>.
    </video>
    <a class="softsonic-demo-link" href="{{ '/assets/videos/softsonic/door-motion-trained.mp4' | relative_url }}">Open video</a>
  </figure>
  <figure class="softsonic-demo">
    <figcaption><strong>Backward walking</strong><span class="softsonic-demo-tag unseen">Unseen in residual training</span></figcaption>
    <video controls muted playsinline preload="metadata" poster="{{ '/assets/images/softsonic/backward-walking-unseen.jpg' | relative_url }}" aria-label="Backward walking with manual interaction">
      <source src="{{ '/assets/videos/softsonic/backward-walking-unseen.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video. <a href="{{ '/assets/videos/softsonic/backward-walking-unseen.mp4' | relative_url }}">Open the video</a>.
    </video>
    <a class="softsonic-demo-link" href="{{ '/assets/videos/softsonic/backward-walking-unseen.mp4' | relative_url }}">Open video</a>
  </figure>
</div>

<small>Recorded at 50 Hz onboard via C++/TensorRT using only proprioception and motor-torque telemetry (no external wrist F/T sensors) under an overhead safety harness. Additional closed-loop force-gauge videos for the finalized FoRMT checkpoint and ForceBFM hardware tests are in preparation.</small>

# Experience & Background
<span class='anchor' id='experience'></span>

## Context-Grounded Robot Agent for Industrial Patrol
**Lenovo Robotics Research Institute (Shanghai), Solution & Development Center**<br>
*Research Intern · Jul – Dec 2025*

- Built a context-grounded quadruped robot agent combining visual observations with spatio-temporal safety rules and executable action protocols for traceable anomaly inspection.
- Collected and annotated **200+ real-world video clips** on a **DEEPRobotics X30** quadruped and evaluated QwenVL and GLM-family VLM reasoning pipelines.

## Education & Selected Coursework
- **University of Delaware** & **Southwestern University of Finance and Economics** (*SWUFE-UD Institute of Data Science, 4+0 Dual-Degree Program*) · Sep 2024 – Jun 2028 (expected)
- **B.S. in Information Systems** · GPA: **87.7/100** · All-English curriculum
- **Selected Coursework:** Robot Perception (97), Machine Learning (97), Optimization Theory (94), Mathematical Foundations of AI (92), Introduction to Programming in Python (99), Numerical Models & Applications *(in progress)*

*Last updated: December 2026.*
