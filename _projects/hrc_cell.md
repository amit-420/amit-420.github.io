---
layout: page
title: Human–Robot Collaboration Cell
description: A Franka Panda and a person share one workspace. Perception, scheduling and reactive control.
img: assets/img/proj/hrc_thumb.jpg
importance: 1
category: research
---

<style>
  .va-step { display: flex; align-items: center; gap: 0.6rem; margin: 2.2rem 0 0.8rem; }
  .va-step h3 { margin: 0; font-weight: 700; }
  .va-num { flex: none; width: 2rem; height: 2rem; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center;
            font-weight: 700; background: var(--global-text-color); color: var(--global-bg-color); }
  .va-blue h3 { color: #1f77b4; } .va-blue .va-num { background: #1f77b4; color: #fff; }
  .va-box { border: 2px solid #1f77b4; border-radius: 12px; padding: 1rem; background: rgba(31, 119, 180, 0.07); }
  .va-arrow { text-align: center; margin: 1rem 0 0; color: var(--global-text-color-light); }
  .va-arrow::before { content: "↓"; display: block; font-size: 1.6rem; line-height: 1.1; color: var(--global-text-color); }
  .va-phases { display: flex; gap: 3px; margin-bottom: 1rem; font-size: 0.8rem; }
  .va-phases .ph { padding: 0.35rem 0.5rem; border-radius: 4px; color: #fff; line-height: 1.25; }
  .va-phases .ph small { display: block; opacity: 0.9; }
  .va-phases .p0 { flex: 35; background: #9ec5e8; color: #10324f; } .va-phases .pg { flex: 12; background: #f5a65b; color: #4a2700; }
  .va-phases .p1 { flex: 38; background: #3d85c6; } .va-phases .p2 { flex: 15; background: #0b4f8c; }
  .va-eq { font-size: 0.9rem; } .va-eq p { margin: 0.6rem 0 0.1rem; }
  .va-eqh { display: flex; gap: 1rem; align-items: flex-start; }
  .va-eqh > div { min-width: 0; } .va-eqh video { width: 100%; height: auto; }
  .va-eqh > .obj { flex: 1.143; } .va-eqh > .hand { flex: 1.157; }
  @media (max-width: 576px) { .va-eqh { flex-direction: column; } .va-eqh > div { width: 100%; } }
  .va-loop { margin-top: 1.4rem; padding: 0.5rem; border: 2px solid #d0103a; border-radius: 10px; text-align: center; color: #d0103a; font-weight: 600; }
</style>

A person and a Franka Panda assemble parts in one shared workspace. The cell watches, decides who does what next, and acts, in a closed loop.

<div class="va-step"><span class="va-num">1</span><h3>Observe the cell</h3></div>

<div class="va-eqh">
  <div class="obj">
    {% include video.liquid path="assets/video/proj/hrc_object_tracking.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
  <div class="hand">
    {% include video.liquid path="assets/video/proj/hrc_hand_tracking.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
</div>
<div class="caption">4 RGB-D cameras: 6D poses of 11 parts (left) and 21 hand keypoints in 3D with the tracked parts in RViz, about 42 ms per frame (right).</div>

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/proj/hrc_object_pose.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/proj/hrc_hand_pose.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">Object tracking (left) and multi-camera hand pose (right).</div>

<div class="va-arrow">phase events: hand near object · object picked · hand leaves the base</div>

<div class="va-step va-blue"><span class="va-num">2</span><h3>Estimate decision over belief of next decision point</h3></div>

<div class="va-box">
  <div class="va-phases">
    <div class="ph p0"><b>Phase 0 · reach</b><small>ends: hand near the object</small></div>
    <div class="ph pg"><b>Grasp</b><small>ends: picked</small></div>
    <div class="ph p1"><b>Phase 1 · place</b><small>ends: hand leaves the base</small></div>
    <div class="ph p2"><b>Phase 2</b><small>fixed, not estimated</small></div>
  </div>
  <div class="row va-eq">
    <div class="col-md-6">
      <p><b>Belief state:</b> one number per phase, how much slower (+) or faster (−) this person is than average, in log scale.</p>
      $$\theta = \begin{bmatrix} \theta_{reach} \\ \theta_{grasp} \\ \theta_{place} \end{bmatrix}, \qquad t_{p,j} = m_{p,j}\, e^{\theta_p}$$
      <p><b>Process:</b> slow drift (fatigue, learning).</p>
      $$\theta_k = \theta_{k-1} + w_k, \quad w_k \sim \mathcal{N}(0, Q)$$
    </div>
    <div class="col-md-6">
      <p><b>Measurement:</b> every finished phase <i>p</i> of object <i>j</i> is one scalar Kalman update.</p>
      $$z = \ln \frac{t_p}{m_{p,j}} = e_p^{\top} \theta + v, \quad v \sim \mathcal{N}(0, r)$$
      <p><b>Next decision point:</b> the predicted end of the human's task.</p>
      $$\hat{T}_j = \sum_p m_{p,j}\, e^{\hat{\theta}_p + s_p^2 / 2}$$
    </div>
  </div>
  <div class="mt-3">
    {% include figure.liquid path="assets/img/proj/hrc_pace_kf.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="caption">Replayed on a real run (task <i>Wheel</i>): the predicted duration and its band tighten as phases finish and land on the real duration ★. Bottom: the phases of every task.</div>
  <div class="row justify-content-center mt-3">
    <div class="col-md-8">
      {% include video.liquid path="assets/video/proj/hrc_scheduler.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
    </div>
  </div>
  <div class="caption">Live object poses and the robot / human schedule from a real run.</div>
</div>

<div class="va-arrow">predicted next decision point → task per idle agent</div>

<div class="va-step"><span class="va-num">3</span><h3>Act</h3></div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/proj/hrc_pick_place_run.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/proj/hrc_single_place.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
</div>
<div class="caption">A full assembly run at 8× speed (left) and one part placed into its slot, real time (right).</div>

<div class="row mt-3">
  <div class="col-md-8 mt-3 mt-md-0">
    {% include video.liquid path="assets/video/proj/hrc_reactive.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
  <div class="col-md-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/proj/hrc_reactive_plot.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">1 kHz Cartesian control. The arm slows inside 0.3 m of a hand and stops at 0.08 m.</div>

<div class="va-loop">↺ every finished phase is a new measurement: belief updated → back to ①</div>

<h4 class="mt-5">Under the hood</h4>

{% include figure.liquid path="assets/img/proj/hrc_architecture.png" class="img-fluid rounded z-depth-1" zoomable=true %}

**Stack:** ROS 2 · C++ / Python · MuJoCo · behaviour trees · Kalman filter · RTMPose · M3T tracker
