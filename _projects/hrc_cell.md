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
  .va-hsmm-wrap { overflow-x: auto; margin: 0.5rem 0 0.2rem; }
  .va-hsmm { display: block; width: 100%; min-width: 640px; max-width: 900px; margin: 0 auto; color: var(--global-text-color); font-family: inherit; }
  .va-hsmm .mut { opacity: 0.7; }
  .va-click { cursor: zoom-in; } .va-click video { display: block; }
  .va-click figure { position: relative; isolation: isolate; margin-bottom: 1rem; }
  .va-click figure::before { content: ""; position: absolute; inset: 0; border-radius: 0.3rem; background: var(--global-divider-color);
    border: 1px solid var(--global-text-color-light); transition: transform 0.2s ease; }
  .va-click figure::before { z-index: -1; transform: translateY(8px) scaleX(0.95); }
  .va-click:hover figure::before { transform: translateY(11px) scaleX(0.95); }
  dialog.va-pop { width: min(1000px, 90vw); max-height: 85vh; padding: 0.6rem 1rem 1rem; border: 1px solid var(--global-divider-color); border-radius: 10px;
    background: var(--global-card-bg-color); color: var(--global-text-color); box-shadow: 0 12px 40px rgba(0, 0, 0, 0.45); }
  dialog.va-pop::backdrop { background: rgba(0, 0, 0, 0.55); }
  dialog.va-pop:focus, dialog.va-pop:focus-visible { outline: none; }
  dialog.va-pop img { display: block; width: 100%; height: auto; max-height: calc(85vh - 4rem); object-fit: contain; }
  .va-pop-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.4rem; font-weight: 600; }
  .va-flow { display: flex; align-items: stretch; gap: 0.6rem; }
  .va-flow > div:not(.va-to) { flex: 1; min-width: 0; padding-bottom: 1rem; } .va-flow figure { margin: 0; height: 100%; }
  .va-blk { height: 100%; padding: 0.8rem; border: 2px solid #1f77b4; border-radius: 10px; background: var(--global-card-bg-color); text-align: center; }
  .va-blk b { display: block; } .va-blk small { display: block; margin-top: 0.25rem; color: var(--global-text-color-light); }
  .va-to { align-self: center; margin-bottom: 1rem; font-size: 1.6rem; color: var(--global-text-color); }
  @media (max-width: 768px) { .va-flow { flex-direction: column; } .va-to { margin: -0.8rem 0 0; transform: rotate(90deg); } }
  dialog.va-pop { overflow: auto; }
  .va-pop-head button { border: 0; background: none; color: inherit; font-size: 1.5rem; line-height: 1; cursor: pointer; }
  .va-eq { font-size: 0.9rem; } .va-eq p { margin: 0.6rem 0 0.1rem; }
  .va-eqh { display: flex; gap: 1rem; align-items: flex-start; }
  .va-eqh > div { min-width: 0; } .va-eqh video { width: 100%; height: auto; }
  .va-eqh > .obj { flex: 1.143; } .va-eqh > .hand { flex: 1.157; }
  @media (max-width: 576px) { .va-eqh { flex-direction: column; } .va-eqh > div { width: 100%; } }
  .va-sub { text-align: center; } .va-sub h4 { margin: 0 0 0.4rem; color: #1f77b4; font-weight: 700; }
  .va-ann-wrap { overflow-x: auto; } .va-ann { display: block; width: 100%; min-width: 640px; margin: 0.2rem auto 0.4rem; color: var(--global-text-color); }
  .va-ann .mut { fill: var(--global-text-color-light); }
  .va-loop { margin-top: 1.4rem; padding: 0.5rem; border: 2px solid #d0103a; border-radius: 10px; text-align: center; color: #d0103a; font-weight: 600; }
</style>

A person and a Franka Panda assemble parts in one shared workspace. The cell watches, decides who does what next, and acts, in a closed loop.

<div class="va-step va-blue"><span class="va-num">1</span><h3>Observe the cell</h3></div>

<div class="va-eqh">
  <div class="obj va-click" data-pop="pop-obj" title="Click for the object tracking pipeline">
    {% include video.liquid path="assets/video/proj/hrc_object_tracking.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
  <div class="hand va-click" data-pop="pop-hand" title="Click for the hand pose pipeline">
    {% include video.liquid path="assets/video/proj/hrc_hand_tracking.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
</div>
<div class="caption">4 RGB-D cameras: 6D poses of 11 parts (left) and 21 hand keypoints in 3D with the tracked parts in RViz, about 42 ms per frame (right). Click a video for its pipeline.</div>

<div class="va-arrow">3D pinch point of the hand · object and base poses</div>

<div class="va-step va-blue"><span class="va-num">2</span><h3>Predict and allocate</h3></div>

<div class="va-flow">
  <div><div class="va-blk"><b>Hand velocity estimation</b><small>Kalman filter, constant-velocity model</small></div></div>
  <div class="va-to">→</div>
  <div class="va-click" data-pop="pop-hsmm" title="Click for the duration model">
    <figure><div class="va-blk"><b>Phase and task duration estimation</b><small>A hidden semi-Markov model uses the velocity estimate to learn the hand's pick-and-place motion during the run and estimates how long each task takes.</small></div></figure>
  </div>
  <div class="va-to">→</div>
  <div><div class="va-blk"><b>Next task allocation</b><small>between robot and human, from the estimated task durations</small></div></div>
</div>

<div class="va-arrow">next task for each agent</div>

<div class="va-step va-blue"><span class="va-num">3</span><h3>Act</h3></div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0 va-click" data-pop="pop-arch" title="Click for the system architecture">
    {% include video.liquid path="assets/video/proj/hrc_pick_place_run.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0 va-click" data-pop="pop-arch" title="Click for the system architecture">
    {% include video.liquid path="assets/video/proj/hrc_single_place.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
  </div>
</div>
<div class="caption">A full assembly run at 8× speed (left) and one part placed into its slot, real time (right). Click either for the system architecture.</div>

<div class="va-box mt-4">
  <div class="va-sub">
    <h4>Reactive control</h4>
    <p>Real-time hand avoidance with a barrier condition:</p>
    <div class="va-ann-wrap">
  <svg class="va-ann" viewBox="0 24 900 232" role="img" aria-label="n_i transpose J_i q-dot is at least minus xi times (d_i minus d_s) over (d_in minus d_s), with each term labelled">
    <defs><marker id="ann-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#1f77b4" /></marker></defs>
    <g font-family="'Times New Roman', Times, 'Liberation Serif', serif" font-style="italic" fill="currentColor">
      <text x="270" y="140" font-size="32">n</text><text x="287" y="150" font-size="20">i</text><text x="286" y="121" font-size="18" font-style="normal">⊤</text>
      <text x="310" y="140" font-size="32">J</text><text x="325" y="150" font-size="20">i</text>
      <text x="350" y="140" font-size="32">q</text><circle cx="361" cy="113" r="2.4" />
      <text x="405" y="140" font-size="32" font-style="normal" text-anchor="middle">≥</text>
      <text x="445" y="140" font-size="32" font-style="normal" text-anchor="middle">−</text>
      <text x="463" y="140" font-size="32">ξ</text>
      <line x1="500" y1="129" x2="622" y2="129" stroke="currentColor" stroke-width="1.6" />
      <text x="510" y="116" font-size="32">d</text><text x="527" y="123" font-size="20">i</text>
      <text x="553" y="116" font-size="32" font-style="normal" text-anchor="middle">−</text>
      <text x="570" y="116" font-size="32">d</text><text x="587" y="123" font-size="20">s</text>
      <text x="505" y="164" font-size="32">d</text><text x="522" y="171" font-size="20">in</text>
      <text x="556" y="164" font-size="32" font-style="normal" text-anchor="middle">−</text>
      <text x="575" y="164" font-size="32">d</text><text x="592" y="171" font-size="20">s</text>
    </g>
    <g stroke="#1f77b4" stroke-width="1.4" fill="none" marker-end="url(#ann-arr)">
      <path d="M130,66 C150,90 230,90 272,106" /><path d="M290,66 L316,106" /><path d="M450,66 C430,86 395,92 368,108" />
      <path d="M625,66 C600,82 560,84 530,92" /><path d="M790,66 C730,84 640,82 595,92" />
      <path d="M500,214 L474,160" /><path d="M386,214 L403,152" /><path d="M660,214 C640,196 560,192 528,178" />
    </g>
    <path d="M270,186 L270,194 L372,194 L372,186" stroke="#1f77b4" stroke-width="1.4" fill="none" />
    <path d="M321,194 L250,214" stroke="#1f77b4" stroke-width="1.4" fill="none" marker-end="url(#ann-arr)" />
    <g font-size="13" text-anchor="middle" fill="currentColor">
      <text x="130" y="42">unit vector</text><text class="mut" x="130" y="58">from the hand to link i</text>
      <text x="290" y="42">translational Jacobian</text><text class="mut" x="290" y="58">of link i</text>
      <text x="450" y="42">joint velocities</text><text class="mut" x="450" y="58">what the QP solves for</text>
      <text x="625" y="42">distance</text><text class="mut" x="625" y="58">from link i to the hand</text>
      <text x="790" y="42">stop distance</text><text class="mut" x="790" y="58">0.08 m</text>
      <text x="230" y="230">speed of link i</text><text class="mut" x="230" y="246">away from the hand</text>
      <text x="378" y="230">constraint in the QP</text>
      <text x="505" y="230">gain</text><text class="mut" x="505" y="246">0.5 m/s</text>
      <text x="670" y="230">influence distance</text><text class="mut" x="670" y="246">0.30 m, avoidance starts here</text>
    </g>
  </svg>
    </div>
  </div>
  <div class="row justify-content-center mt-2">
    <div class="col-md-8">
      {% include video.liquid path="assets/video/proj/hrc_reactive.mp4" class="img-fluid rounded z-depth-1" autoplay=true loop=true muted=true %}
    </div>
  </div>
  <div class="caption">A hand approaching the idle arm: the arm yields and stays where it yielded.</div>
</div>

<div class="va-loop">↺ every finished task updates the duration estimates → back to ①</div>

**Stack:** ROS 2 · C++ / Python · MuJoCo · behaviour trees · Kalman filter · RTMPose [(Jiang et al., 2023)](https://doi.org/10.48550/arXiv.2303.07399 "RTMPose: Real-Time Multi-Person Pose Estimation based on MMPose") · DLR M3T tracker [(Stoiber et al., 2022)](https://doi.org/10.48550/arXiv.2208.01502 "A Multi-body Tracking Framework: From Rigid Objects to Kinematic Structures")

<dialog class="va-pop" tabindex="-1" id="pop-obj"><div class="va-pop-head"><span>Object tracking pipeline</span><button type="button" aria-label="Close">×</button></div><img src="{{ '/assets/img/proj/hrc_object_pose.png' | relative_url }}" alt="Object tracking pipeline" loading="lazy"></dialog>
<dialog class="va-pop" tabindex="-1" id="pop-hand"><div class="va-pop-head"><span>Hand pose pipeline</span><button type="button" aria-label="Close">×</button></div><img src="{{ '/assets/img/proj/hrc_hand_pose.png' | relative_url }}" alt="Hand pose pipeline" loading="lazy"></dialog>
<dialog class="va-pop" tabindex="-1" id="pop-arch"><div class="va-pop-head"><span>System architecture</span><button type="button" aria-label="Close">×</button></div><img src="{{ '/assets/img/proj/hrc_architecture.png' | relative_url }}" alt="System architecture" loading="lazy"></dialog>
<dialog class="va-pop" tabindex="-1" id="pop-hsmm"><div class="va-pop-head"><span>Task duration estimation with a hidden semi-Markov model</span><button type="button" aria-label="Close">×</button></div>
  <div class="va-hsmm-wrap">
  <svg class="va-hsmm" viewBox="0 0 910 280" role="img" aria-label="HSMM state transitions: start to L; L to R (0.9) or to W0 (0.1); W0 to R; R to G; G to C (0.9) or to W1 (0.1); W1 to C; C to P; P to phase 2 when the hand leaves the base">
    <defs><marker id="hsmm-arr" viewBox="0 0 10 10" refX="10" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" /></marker></defs>
    <g stroke="currentColor" stroke-width="1.5" marker-end="url(#hsmm-arr)">
      <line x1="45" y1="100" x2="94" y2="100" /><line x1="146" y1="100" x2="234" y2="100" /><line x1="286" y1="100" x2="374" y2="100" />
      <line x1="426" y1="100" x2="514" y2="100" /><line x1="566" y1="100" x2="654" y2="100" /><line x1="706" y1="100" x2="768" y2="100" />
      <line x1="133" y1="120" x2="176" y2="188" /><line x1="203" y1="190" x2="246" y2="122" />
      <line x1="413" y1="120" x2="456" y2="188" /><line x1="483" y1="190" x2="526" y2="122" />
    </g>
    <g fill="currentColor" font-size="12" text-anchor="middle">
      <circle cx="40" cy="100" r="5" /><text x="40" y="84">start</text>
      <text x="190" y="93">0.9</text><text x="330" y="93">1</text><text x="470" y="93">0.9</text><text x="610" y="93">1</text>
      <text x="737" y="93" font-size="10">leaves base</text>
      <text x="146" y="160" text-anchor="end">0.1</text><text x="234" y="160" text-anchor="start">1</text>
      <text x="426" y="160" text-anchor="end">0.1</text><text x="514" y="160" text-anchor="start">1</text>
      <g font-weight="600"><text x="120" y="52">still</text><text x="260" y="52">reach</text><text x="400" y="52">grasp</text>
        <text x="540" y="52">carry</text><text x="680" y="52">place in base</text><text x="190" y="252">wait, hand empty</text><text x="470" y="252">wait, holding</text></g>
      <g class="mut" font-size="11"><text x="120" y="67">normal, learned</text><text x="400" y="67">normal, learned</text><text x="680" y="67">normal, learned</text>
        <text x="260" y="67">d<tspan dy="3" font-size="8">r</tspan><tspan dy="-3"> · w, learned</tspan></text><text x="540" y="67">d<tspan dy="3" font-size="8">p</tspan><tspan dy="-3"> · w, learned</tspan></text>
        <text x="190" y="267">lognormal, fixed</text><text x="470" y="267">lognormal, fixed</text></g>
    </g>
    <g font-size="15" font-weight="700" text-anchor="middle">
      <circle cx="120" cy="100" r="24" fill="#c7c7c7" /><text x="120" y="105" fill="#222">L</text>
      <circle cx="260" cy="100" r="24" fill="#9ecae1" /><text x="260" y="105" fill="#10324f">R</text>
      <circle cx="400" cy="100" r="24" fill="#2ca02c" /><text x="400" y="105" fill="#fff">G</text>
      <circle cx="540" cy="100" r="24" fill="#3182bd" /><text x="540" y="105" fill="#fff">C</text>
      <circle cx="680" cy="100" r="24" fill="#08519c" /><text x="680" y="105" fill="#fff">P</text>
      <circle cx="190" cy="210" r="24" fill="#d62728" /><text x="190" y="215" fill="#fff">W₀</text>
      <circle cx="470" cy="210" r="24" fill="#ff7f0e" /><text x="470" y="215" fill="#4a2700">W₁</text>
      <rect x="770" y="78" width="130" height="44" rx="6" fill="#555" /><text x="835" y="97" fill="#fff" font-size="13">Phase 2</text>
      <text x="835" y="113" fill="#fff" font-size="11" font-weight="400">3 s timer</text>
    </g>
  </svg>
  </div>
</dialog>
<script>
  document.querySelectorAll(".va-click").forEach((el) =>
    el.addEventListener("click", () => {
      const d = document.getElementById(el.dataset.pop);
      d.showModal();
      d.focus();
    }),
  );
  document.querySelectorAll("dialog.va-pop").forEach((d) =>
    d.addEventListener("click", (e) => {
      const r = d.getBoundingClientRect();
      const outside = e.clientX < r.left || e.clientX > r.right || e.clientY < r.top || e.clientY > r.bottom;
      if (outside || e.target.closest("button")) d.close();
    }),
  );
</script>
